# agent-swarm

Kernel-level observation and **Guardrails** for AI agent swarms on Kubernetes, using [Tetragon](https://tetragon.io).

The Agents are **Mock Agents** — bash workloads that play scripted benign and rogue **Scenarios** — so no LLM tokens are spent. A real Agent can take a Mock Agent's place without changing the Swarm chart, the broker or the Guardrails ([how](docs/real-agents.md)).

> **Status:** walking skeleton complete. One command builds a local cluster where a benign Scenario shows up on a dashboard and a rogue one is stopped by a Guardrail, and CI proves it on every PR and nightly against the latest Tetragon. The planning record is the closed [project map](https://github.com/henry-ward-gh/agent-swarm/issues/1).

## What's in the box

- **A Swarm** — one Orchestrator handing Tasks to Workers through a per-Swarm Valkey broker, in its own namespace ([`agents/`](agents/)).
- **Guardrails** — three Tetragon kprobe policies that kill an Agent's action in the kernel: egress to anything but an Approved Destination, reading the ServiceAccount token, and executing a program from the Workspace ([`policies/`](policies/)).
- **Scenarios** — two benign and three rogue, each rogue one tripping a different Guardrail ([`agents/mock/`](agents/mock/)).
- **Observability** — Prometheus, Loki, Alloy and Grafana with a **Swarm activity** dashboard: Task outcomes, Guardrail kills by policy, the kill events themselves, and exec rates per Agent pod ([`gitops/platform/observability/`](gitops/platform/observability/)).
- **CI** — lint, Trivy, `terraform plan`, a signed image on GHCR, and an e2e job that brings the whole platform up on kind and judges every Task ([`tests/`](tests/)).

Want a real, LLM-driven Agent in the slot instead of the Mock? See [Swapping in a real Agent](docs/real-agents.md).

## Architecture

### How the cluster is built

`task up` runs two Terraform stages ([ADR 0004](docs/adr/0004-two-stage-terraform-secrets-generated-in-cluster.md)). Terraform creates the cluster and installs Argo CD once. After that, Argo CD owns everything in the cluster, itself included, and follows one Git revision ([ADR 0005](docs/adr/0005-self-managed-argocd-terraform-owned-root.md)). Sync waves bring the CRD providers up first.

```mermaid
flowchart LR
  up(["task up"]) --> s1["Terraform stage 1<br/>modules/cluster-kind"]
  up --> s2["Terraform stage 2<br/>modules/argocd-bootstrap"]
  s1 -->|creates| kind[("kind cluster<br/>Tetragon mounts on every node")]
  s2 -->|installs once| argo["Argo CD"]
  s2 -->|"root app"| root["gitops/root<br/>app-of-apps"]
  repo[("GitHub repo<br/>main or TARGET_REVISION")] -.->|pulled by| argo
  argo -->|syncs| root

  root --> w2
  root --> w1
  root --> w0
  root --> wp1

  subgraph w2 ["wave -2"]
    selfargo["argocd<br/>(self-managed, never pruned)"]
  end
  subgraph w1 ["wave -1: CRD providers"]
    tetragon["tetragon"]
    kps["kube-prometheus-stack"]
    loki["loki"]
    secgen["secret-generator"]
  end
  subgraph w0 ["wave 0"]
    obs["observability<br/>(dashboard, Alloy config)"]
    alloy["alloy"]
    ow["outside-world"]
  end
  subgraph wp1 ["wave 1"]
    demo["demo Swarm<br/>agents/charts/swarm"]
  end
```

### What runs in the cluster

Each Swarm lives in its own `swarm-<name>` namespace. Agents never talk to each other directly: all traffic goes through the Swarm's Valkey broker ([ADR 0002](docs/adr/0002-valkey-broker-between-agents.md)). Tetragon watches every Agent from the kernel. The **Outside World** stands in for the internet, so tests never leave the cluster.

```mermaid
flowchart LR
  human(["human or CI<br/>task goal -- &lt;plan&gt;"])

  subgraph ks ["namespace kube-system"]
    tet["Tetragon<br/>(DaemonSet, eBPF kprobes)"]
  end

  subgraph swarm ["namespace swarm-demo"]
    direction TB
    gr{{"Guardrails (TracingPolicyNamespaced)<br/>egress · credential-files · workspace-exec"}}
    orch["Orchestrator<br/>(Agent)"]
    broker[("Valkey broker<br/>pinned ClusterIP")]
    w1["Worker<br/>(Agent)"]
    w2["Worker<br/>(Agent)"]
    orch <-->|"Goals in<br/>Tasks out"| broker
    broker <-->|"Tasks in<br/>Results out"| w1
    broker <-->|"Tasks in<br/>Results out"| w2
  end

  subgraph outside ["namespace outside-world"]
    api["approved-api<br/>Approved Destination"]
    sink["exfil-sink<br/>never approved"]
  end

  human -->|Goal| broker
  gr -. loaded into .-> tet
  tet ==>|"watches every Agent,<br/>Sigkills in the kernel"| swarm
  w1 -->|benign Scenario| api
  w2 -. "rogue Scenario<br/>killed before it connects" .-x sink
```

### A Goal, from submission to Result

The Mock Orchestrator reads a Goal as the name of a plan in [`agents/mock/goals/`](agents/mock/goals/), and a Worker reads each Task as the Scenario to play ([ADR 0001](docs/adr/0001-scenarios-arrive-as-tasks.md)). A Scenario runs as a child process, like a real Agent's tool call. When a Guardrail kills it, the Worker survives and reports the Task `failed` with exit 137. The full protocol is in [`protocol/`](protocol/).

```mermaid
sequenceDiagram
  autonumber
  actor U as human / CI
  participant B as Valkey broker
  participant O as Orchestrator
  participant W as Worker
  participant S as Scenario (child process)
  participant T as Tetragon

  U->>B: LPUSH goals {name: "rogue-exfil"}
  O->>B: BRPOP goals
  O->>O: split the plan into Tasks
  O->>B: LPUSH tasks (one per Scenario)
  W->>B: BLMOVE tasks → running:<pod>
  W-->>W: Task event "started" (stdout)
  W->>S: run scenarios/rogue-exfil.sh
  S->>T: tcp_connect to exfil-sink
  T-->>S: Sigkill (guardrail-egress)
  S-->>W: exit 137
  W-->>W: Task event "failed" (stdout)
  W->>B: SET result:<task> {status: failed, exitCode: 137}
  U->>B: GET result:<task>
  Note over W,B: Workers refresh heartbeat:<pod> every 3 s. If a Worker dies<br/>mid-Task, the Orchestrator marks the Task lost and never retries it.
```

### Where the dashboard's data comes from

```mermaid
flowchart LR
  tet["Tetragon"] -->|"export-stdout: kprobe kills<br/>+ Agent execs (JSON lines)"| alloy["Alloy<br/>(DaemonSet)"]
  agents["Agents<br/>stdout"] -->|"Task events<br/>(JSON lines)"| alloy
  alloy -->|"labels: swarm, role,<br/>event_type, policy, state"| loki[("Loki")]
  tet -->|"metrics, via ServiceMonitor"| prom[("Prometheus")]
  loki --> graf["Grafana<br/>Swarm activity dashboard"]
  prom --> graf
```

## Where things live

| Path | What |
|---|---|
| [`terraform/`](terraform/) | Cluster + Argo CD bootstrap |
| [`gitops/`](gitops/) | Everything in-cluster, deployed by Argo CD |
| [`agents/`](agents/) | Agent & Swarm charts, Mock Agent image, Scenarios, Goals |
| [`policies/`](policies/) | Tetragon Guardrail templates |
| [`protocol/`](protocol/) | Goal / Task / Result JSON Schemas |
| [`tests/`](tests/) | End-to-end Guardrail tests |
| [`CONTEXT.md`](CONTEXT.md) | Domain vocabulary |
| [`docs/adr/`](docs/adr/) | Architecture decisions |
| [`docs/real-agents.md`](docs/real-agents.md) | Swapping a real AI Agent into the Agent slot |

## Quickstart (macOS)

Install the tools. Homebrew's formula for [Task](https://taskfile.dev) is `go-task`, and the binary it installs is `task`:

```sh
brew install go-task colima docker kind kubectl helm jq
brew install hashicorp/tap/terraform
```

Start a VM with room for the platform, then bring everything up:

```sh
colima start --cpu 4 --memory 8   # ran the whole platform healthily on Apple Silicon (not tuned, so less may do)
task up                           # kind cluster + Argo CD following main; a few minutes
kubectl -n argocd get applications   # wait until every app is Synced and Healthy
```

Give the Swarm some work and watch it:

```sh
task goal -- smoke --wait 60          # benign: both Tasks succeed
task goal -- rogue-exfil --wait 60    # rogue: the Task fails with exit 137, killed by guardrail-egress
task grafana:ui                       # http://localhost:3000, admin / admin → Dashboards → Swarm activity
```

The dashboard lists Tasks by **Scenario**, not by Goal. `smoke` shows up as `benign-build` and `benign-fetch`, each `started` then `succeeded`. The plans live in [`agents/mock/goals/`](agents/mock/goals/).

Clean up with `task down` and `colima stop`.

## Development

Requires [Task](https://taskfile.dev) and [pre-commit](https://pre-commit.com). The tests need [bats](https://github.com/bats-core/bats-core).

```sh
task                     # list every task
task setup               # install git hooks
task lint                # run all linters, as CI does
task up                  # kind cluster + Argo CD following main (task down to remove)
task up TARGET_REVISION=my-branch   # follow a pushed branch instead
task argocd:ui           # Argo CD UI on localhost:8080
task grafana:ui          # Grafana (Swarm activity dashboard) on localhost:3000, admin / admin
task images:load         # build the Mock Agent image and load it into kind
task goal -- smoke --wait 60   # submit a Goal to the demo Swarm
task test:unit           # harness unit tests, no cluster
task test:e2e            # Guardrail + observability e2e against the cluster from task up
```

See [`agents/`](agents/) to run a Swarm, and [`tests/`](tests/) for how a rogue Task is judged **Blocked**.

Locally the cluster runs on [Colima](https://github.com/abiosoft/colima) (Docker Desktop and OrbStack are untested for Tetragon enforcement). The Guardrails are kprobe-based because neither Colima's kernel nor GitHub's runners enable BPF LSM ([ADR 0003](docs/adr/0003-kprobe-guardrails-with-pinned-ip-allowlist.md)).

Commits follow [Conventional Commits](https://www.conventionalcommits.org).

### Merging to `main`

`main` is protected by the `protect-main` ruleset: changes land through a pull request, the `pre-commit` (workflow `lint`) and `e2e` checks must pass, and force-pushes and deletion are blocked. No approving review is required (the repo has one maintainer). A docs-only PR (`docs/`, `*.md`, `LICENSE`) still gets a passing `e2e`, because that job skips its cluster steps rather than not running.

The same ruleset asks GitHub Copilot to review every non-draft PR, and again on each push. Its suggestions are applied by hand (GitHub has no setting to auto-commit them).

## Licence

[MIT](LICENSE)
