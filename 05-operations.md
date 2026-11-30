# Operations Guide

> **Audience:** on-call and platform engineers. Parent: *DevOps AI Agent Stack — Overview*.

## Health at a glance

Four checks tell you whether the stack is up and running the code you expect:

| Check | How |
|---|---|
| Agent readiness | `GET /health` on port 3000 → `{"ok":true,"checks":{"mcp":"up","postgres":"up","redis":"up"}}`. It returns `503` when a configured dependency is down, so Kubernetes stops routing to that pod. |
| Running build | `kubectl -n devops-tools exec deploy/devops-ai-agent -- printenv GIT_SHA` |
| Tools discovered | Agent boot log: `Discovered 66 MCP tools` (55 read + 11 write) |
| Memory | Boot log: `Redis connected …` and `Incident memory: Postgres …` |

## The daily health digest

Once a day at `DIGEST_TIME` in `DIGEST_TIMEZONE` (dev: 08:00 Asia/Jakarta) the agent posts a digest to the alert channel. It is built from data, with no LLM:

- **Hosts**: each host's lowest available memory in the last 24 hours, its biggest memory change, root disk use and days until full. A host is flagged when available memory is under 10 %, its daily lowest fell 50Mi or more over the week and is either under 20 % of memory or 14 days from none at that rate, its disk is 85 % full or 14 days from full, or it stopped reporting.
- **Control plane**: per master, the leader roles it holds (controller-manager, scheduler, the API VIP), its API server's watches and memory, and its lowest available memory — flagged when roles concentrate on one master, watches do not spread, and that master is also the one with the least memory.
- **Firing now**: what Alertmanager holds (Watchdog excluded).
- **GitOps (Flux)**: HelmReleases and Kustomizations that are not Ready (suspended ones counted apart), with since when and why — a Git change to them is not applied until they are Ready.
- **Last 24 h**: the investigations started, by alert, with how many are still open.
- **Noisy this week**: alerts investigated 3 or more times in 7 days, each with what its week says: mostly clearing within 30 minutes on its own and never fixed → lengthen the rule's `for:` (or raise its threshold); open for hours → a cause still there, not the rule; fixed and back → the fix does not hold.

A source that could not be read is listed under *Not read*, and its section is left out rather than shown empty. With several replicas, one claims the day in Postgres (`daily_digests`) and posts; a post that fails is logged and not retried. `@devops-agent digest` posts the same digest in a thread at any time. Every posted digest is kept: the dashboard's **Daily digests** page (`/digests`) shows the last 30 days.

## When a host goes quiet

Every minute the agent checks the host agents' heartbeats. A host silent for 5 minutes (`HOST_SILENT_MINUTES`) is announced in the alert channel — several at once in one message — and its return is posted in that message's thread. From the hosts' own last snapshots the message says whether etcd still has quorum: with two of three control planes silent, the Kubernetes API is down, every controller that needs it restarts in a loop and every `kube_*` alert is blind, so this message may be the only signal. Hosts that went quiet within two minutes of each other point at what they share; every host at once points at the path to the agent's `/vm/` endpoint instead. Prometheus raises **KubernetesNodeUnreachable** (the kubelet scrape) and **KubernetesApiServerDown** (every API server scrape failing) from its side, without going through the API.

## The dashboard

The dashboard is read-only and served on port `3001` of the agent, behind one shared password. Expose it through the agent chart's optional `ingress` (route it to port `3001`) and set `dashboard.publicUrl`, so the postmortem links the agent posts in Slack open from a phone too. Without an Ingress, reach it with:

```bash
kubectl -n devops-tools port-forward deploy/devops-ai-agent 3001:3001
# open http://localhost:3001  (shared password from the DASHBOARD_PASSWORD Secret)
```

| Page | What it shows |
|---|---|
| `/` Overview | Incident counts and trends, recent incidents, remediation outcomes, model activity and **LLM cost per backend** |
| `/incidents`, `/incidents/<id>` | The filterable list. Each incident shows its RCA parsed into sections, change timeline, related alerts, remediations and verdicts, LLM usage and cost, and the harness trace. |
| `/postmortems` | Every incident that has a postmortem draft, newest first, with who asked for it, the backend and how many revisions |
| `/incidents/<id>/postmortem` (`.md`) | The latest postmortem draft, rendered or as a raw Markdown download |
| `/cluster` | The cluster inventory as a map: namespace → host → Service → workload → what manages it |
| `/memory` (Alert memory) | What the agent will recall for each alert + namespace, in the exact recall text it reads |
| `/memory/threads` (Conversation memory) | Per Slack thread: the message window, TTL, RCA flag and carried playbooks |
| `/harness`, `/harness/<gate>` | Every gate's activity across recorded runs, and LLM latency per backend |
| `/nodes` (Hosts) | Every machine running `devops-vm-agent`, grouped by cluster plus a Standalone group: host memory, the pods' working set against allocatable, root disk, the largest service outside pods, agent freshness; filters for one group, "only what needs a look" and a name search. A cluster that does not answer is marked unreachable without blanking the others. |
| `/nodes/c/<cluster>`, `/nodes/h/<host>` | One cluster: each control plane's memory as one budget (API server, controller-manager, other pods, etcd, runtime, OS, available, with allocatable as a dashed line), which leases each holds, every node's detail. One host: its processes, services, disk and restart history, and a **7-day history** — the lowest available memory per 6 hours (a silence draws as 0), what moved in the last 24 hours, the root disk forecast and the gaps. Every node card links to it. |
| `/digests` (Daily digests) | The daily health digests as they were posted, newest first, for the last 30 days. |
| `/topology` | The agent stack's own map, then its dependencies by purpose: how work arrives, what it remembers (Postgres tables, Redis keys), the SQS queues, the MCP tools — each family opens a dialog grouped by the question its tools answer, with the write tools and their guards apart — and the LLM backends by route |
| `/context`, `/prompt` | The skill registry, the token budget per backend, and the system prompt in use |
| `/bench` | Benchmark history: pass rates per scenario and axis |

## Logs and tracing an incident end to end

- Every log line of an investigation is prefixed with the **Slack thread id**, and the same id travels to the llm-worker as `traceId`.
- One grep therefore follows an incident across services:

```bash
kubectl -n devops-tools logs deploy/devops-ai-agent    | grep 1792547046.423669
kubectl -n devops-tools logs deploy/devops-llm-worker  | grep 1792547046.423669
```

- Useful markers: `Investigation started` / `Investigation complete in …ms (N LLM calls, M tool calls)`, `→ tool:` / `← tool:`, `[remediation] …`, `[slack] RCA card: …`, `[reconcile] …`.
- Delegated sub-investigations log as `<thread>/sub-1`, `<thread>/sub-2`.
- The full structured record of every run (each LLM turn, tool call and gate decision) is in Postgres `agent_events`, and is browsable from the incident page.
- **OpenTelemetry traces** (chart 0.8.0, `global.tracing`): one trace per investigation across the agent, the MCP server and the llm-worker, in Jaeger (`jaeger.annasik.cloud`, behind the same login as Headlamp). The `investigate` span holds `chat {model}` spans (model, backend, route, token counts), `execute_tool {name}` spans and `gate` events; a remediation proposal is its own `propose_remediation` trace with the same `slack.thread_ts` tag (search Jaeger by that tag to see both); the llm-worker's `llm request` / `gitops request` spans and the MCP server's spans join it through the SQS message attributes and HTTP headers. An incident's page has an **Open in Jaeger** button. Spans carry metadata only — no prompt, answer, tool result or Slack text, and URLs lose their query string.

## Common tasks

The changes that come up most often, and where each one is made:

| Task | How |
|---|---|
| Deploy new code | Push to `main` → wait for the GitHub Actions build → `kubectl -n devops-tools rollout restart deploy/<service>` → check `GIT_SHA` |
| Change chart values or versions | Commit to `gitops-devops-ai-manifest` (Flux applies it) |
| Add or edit a playbook | Edit `prompts/skills/*.md` in the agent repo; the tests validate every skill file |
| Add an LLM backend | Add `LLM_BACKEND_<N+1>_*` (indices must be contiguous) and name it in `LLM_ROUTE_LIGHT` or `LLM_ROUTE_HEAVY` |
| Price a backend | `LLM_BACKEND_<N>_PRICE_INPUT/_OUTPUT/_CACHE_READ` (USD per million tokens) |
| Allow remediation in a namespace | Add it to `ALLOWED_REMEDIATION_NAMESPACES` on the MCP server |
| Turn off remediation entirely | Set `MCP_ENABLE_WRITE_TOOLS=false` on the MCP server. The write tools are then not even registered. |
| Run the benchmark | Silence `namespace=~bench-.*` in Alertmanager first, or every injected fault also pages the production agent. Case C15 also needs `BENCH_HOST_SNAPSHOTS=kubectl` and `VM_AGENT_TOKENS` set (see `bench/README.md`). |
| Install or upgrade the host agents | `homelab-k8s`: set `devops_vm_agent_commit` and both checksums in `group_vars/k8s_cluster/devops-vm-agent.yml`, then `ansible-playbook -i inventory.ini devops-vm-agent.yml -b`. Check the Hosts page: every node reporting, with its version. |

## Troubleshooting

Start from what you see, then check the likely cause:

| Symptom | Likely cause | Check |
|---|---|---|
| Alert fired, nothing in Slack | Webhook rejected (`401`), or the alert was deduplicated in the last 12h | Agent log for `alert webhook received`. Check that the receiver's `credentials` equal `ALERT_WEBHOOK_TOKEN`. |
| Mention ignored, or an ephemeral "not allowed" message | The user is not in `SLACK_ALLOWED_USERS` | Add the user's Slack ID |
| Bot completely silent | Slack tokens or Socket Mode | Agent log for `[slack] unhandled error`; check `SLACK_APP_TOKEN` |
| Reply says the investigation exceeded its time budget | A slow LLM backend or a hung upstream | The footer names the backend. Check the worker log for that thread and the router's cool-off messages. |
| *Approve* does nothing or refuses | Card expired (15 min), the clicker is not an approver, or Interactivity is off | Card text; `SLACK_APPROVER_USERS`; Slack app Interactivity |
| No PR for a Flux workload | `GITOPS_REMEDIATION_ENABLED=false`, worker GitHub credentials, or drift | Worker log for the `requestId`. On drift the agent proposes `flux_reconcile` instead. |
| An RCA says "no logs" while logs exist | The LogQL label or the PromQL metric name does not match what the shipper or the app emits | The tool result's explained-empty note (`noLogLines`, `unknown_metric`) |
| A grounding warning under the RCA | The answer names a resource no tool returned | Treat the RCA as suspect; ask a follow-up in the thread |
| "I restarted before I could answer this" in a thread | A pod restart interrupted the work | Mention the agent again in the thread |
| "I will pick it up again in this thread" after a restart | A shutdown cut an alert investigation; it is kept 30 minutes in Redis (`resume:*`) | Nothing: the next pod runs it again within a minute or two if the alert still fires. Nothing after 30 minutes, or no Redis — mention the agent |
| Pod won't start | An invalid `LLM_BACKEND_*` set, a malformed skill file, or a failed migration | The pod's first log lines name the cause |
| Dashboard answers `503` | `DASHBOARD_PASSWORD` is not set | The Secret and the env var |
| An RCA says the alert has no cluster label, confidence Low | The alert's series lack `cluster`, or name a cluster not in the registry | `count by (cluster)(up)` in Prometheus; the agent's `MCP_LOCAL_CLUSTER` / `MCP_SQS_CLUSTERS` |
| A workload cluster's RCA has no Kubernetes data ("unreachable") | Its MCP server is down or not reachable (HTTP), or its SQS bridge cannot sign to AWS | Agent log for `[mcp-http] <cluster> still unreachable` (HTTP: `curl http://<node>:30300/health` from the central cluster) or `[mcp-sqs] <cluster> unreachable` (SQS: an expired IAM Roles Anywhere certificate or a drifted clock shows as `Could not load credentials` in the bridge pod). |

## Known limits

- **Pattern-based defences.** Identifier masking, secret redaction and injection framing are pattern-based, so they reduce exposure without guaranteeing it (see *Remediation and Safety Guardrails*).
- **The RCA is a hypothesis.** Its quality depends on the LLM backend that answered; the footer always names that backend. Read the evidence and the confidence, not only the root cause.
- **Infrastructure level only.** The agent reads the cluster and the observability data, not the application's source code. A bug inside the code is found only as far as its symptoms show in logs, metrics and traces.
- **Workload clusters are untraced, and orphan cleanup stays on dev.** stg's traces stay in its own Jaeger, so trace tools find nothing for an stg thread. Removing unused objects (`k8s_delete_orphan`) is not enabled on stg.
- **A GitOps fix for stg needs its Flux overlay.** When the agent cannot read which Kustomization applied the workload, it refuses the pull request rather than guess a file, and says so on the card; a restart or a pod delete is still possible.
- **`/cluster` for an unreachable cluster** answers after 10 seconds with the reason, not the inventory.
- **Host logs need devops-vm-agent version 5.** `node_journal` reads only units in the host's `journal_units`; a host still on version 3 or 4 refuses the read, and the answer says so.
- **No one watches the watcher.** The host watch, the digest and the Alertmanager webhook all run in the agent. If the agent's own node or its Postgres is down, nothing announces it; an outside dead-man's switch on Alertmanager's Watchdog would.
- **Host history is 7 days at 5-minute steps.** `node_host_history` and the daily digest see a compact point every 5 minutes (memory, per-service and per-process memory, root disk), kept 7 days; the Hosts pages still show only the latest snapshot. A process outside a snapshot's largest-by-RSS list is missing from that point, not stopped. Disk forecasts need at least 6 hours of points.
- **One fix at a time.** Each incident gets at most one proposal. A fault that needs several changes is explained in the RCA, and the rest is left to a human.
