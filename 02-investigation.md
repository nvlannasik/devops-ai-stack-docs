# How an Investigation Works

> **Audience:** engineers; the first two sections are readable by anyone. Parent: *DevOps AI Agent Stack — Overview*.

## The pipeline

From the moment Alertmanager calls the webhook to the moment a fix is proposed, every alert goes through the same nine steps:

![How an investigation works](diagrams/investigation/investigation.png)

*Diagram made with archify. Interactive version: `diagrams/investigation/investigation.html`; vector: `diagrams/investigation/investigation.svg`.*

In short:
1. **Group** — one webhook is one Alertmanager group, and one group is ONE investigation.
2. **Dedup** — the fingerprint is claimed for 12h (atomically in Redis across pods).
3. **Correlate** — a neighbour of an open incident joins that incident's thread.
4. **Context** — the change timeline (24h) and incident memory recall.
5. **Loop** — LLM ⇄ MCP tools, with parallel calls and per-symptom playbooks.
6. **Gates** — deterministic checks on the answer before it leaves.
7. **Post** — the RCA card in Slack; Low confidence pages on-call.
8. **Store** — the incident row in Postgres and the full trace in `agent_events`.
9. **Propose** — at most one fix; see *Remediation and Safety Guardrails*.

## 1–3. Entry, grouping, dedup and correlation

- **Asynchronous webhook.** `/alert` returns `200` immediately and the investigation runs in the background, so Alertmanager never times out and retries.
- **One group, one thread.** Alertmanager is configured with `group_by: [alertname, namespace, cluster]`. Ten crash-looping pods of one alert become one thread, one investigation and one approval card. The group's text lists the distinct services and pods it covers.
- **Deduplication.** The same alert group is processed once per 12 hours. A *resolved* webhook releases the claim, so the next real firing gets a fresh investigation.
- **Still firing, incident still open.** An alert group that is still firing after the 12-hour claim, while its incident is still open (and opened within 72 hours), gets one **⏳ Still firing** line in its thread instead of a new investigation. Before this, a group firing through a two-day outage was investigated again every ~13 hours.
- **A flapping alert reopens its old thread.** When an alert fires again within 60 minutes of resolving, with the same labels, the agent posts **🔁 Fired again** in the old thread and marks the incident open again, instead of a new thread and a new investigation.
- **A group that fires again while its investigation is still running joins it.** A group can resolve and fire again before its RCA is stored — the control plane's static pods did, 18 times in 20 hours of one day. The agent posts one **🔁 Fired again while this investigation is still running** line, naming the pods firing now, into the running thread instead of starting a second investigation. A resolve that arrived meanwhile no longer closes the incident while Alertmanager still has the group firing.
- **Cross-alert correlation.** Suppose a new alert group's service is the same as, or one call-graph edge away from, an unresolved incident in the same namespace that started within the last 30 minutes. The call graph comes from `http_client_requests_total{service,peer}`. In that case the alert is posted as **🔗 Related alert** into the existing thread instead of opening a new one. It is stored as a child of that incident and gets no card of its own. Any failure here falls back to the normal path.
- **Same-subject correlation**, checked first, whatever the alert names: every *Certificate* alert within 30 minutes of an open certificate incident is one cert-manager storm; another alert on the same **node** joins that node's open incident for up to 6 hours; and a **pod** alert joins an open node incident when the pod runs on that node (one pod listing finds out). In-flight investigations count as open. A merge asks its parent at most one follow-up question per 30 minutes; the others are a single line.
- **Recurrences.** When the same alert on the same subject (the node; else the services; else the pod's workload, so replaced pods count as one) resolved within the last 24 hours, the new investigation starts from that root cause — quoted as a hypothesis to check — with 3 iterations instead of the usual 10 (two rounds of tool calls, then the answer), and says so with a **♻️ Recurrence** line. The incident records which one it recurred from.
- **An investigation a restart cut short is picked up again.** A shutdown waits 40 seconds for running work. An alert investigation still running then is kept for 30 minutes, and the next pod runs it again in the same thread (**🔄 Picking this investigation up again**) — unless the alert resolved meanwhile (**✅ Resolved while I was restarting**). After 30 minutes the thread keeps its notice to mention the agent.
- **Mentions** are accepted from `SLACK_ALLOWED_USERS`, plus the on-call and approver users; anyone else gets an ephemeral refusal. An empty allowlist lets anyone in a channel the bot is in, with a warning at boot.

## 4. Context before the first LLM call

- **Change timeline.** What changed in the namespace during the last 24 hours: workload rollouts (with the pod-template diff), HelmRelease upgrades, ConfigMap changes and GitOps commits. It goes to the model as data and onto the RCA card as **🕑 Recent changes**. A source that could not be read is shown as *unknown*, never as "no changes".
- **Incident memory recall**, in three trust tiers that are never merged:
  1. **Human-confirmed** causes from `@agent learn` — injected first, as a strong prior to check.
  2. **The agent's own past RCAs** for the same alert and namespace — "verify before reuse".
  3. **Possibly related** incidents whose recorded root cause shares wording with this alert (Postgres full-text search) — a lead, never an explanation.

  Past **remediations with their verdicts** are recalled too. A fix that did not work comes back as a negative prior.

## 5. The investigation loop

- The LLM is offered the MCP server's **read-only** tools (write tools are filtered out). It requests tool calls; the agent runs independent calls **in parallel** and appends the results.
- **Budgets.**
  - At most 10 LLM iterations and a 300-second wall clock per investigation.
  - Plain mentions get 2 tool rounds; a cluster tour gets 4; alerts and explicit "investigate" requests are uncapped within those limits.
  - **Every ceiling ends in an answer, never an apology**: when a budget runs out, the model gets one tool-free turn to answer from the evidence it already gathered.
- **Context assembly.** Each request is rebuilt from scratch:
  - tool results are compacted;
  - history is trimmed without splitting tool-call pairs;
  - everything is fitted to the smallest context window among the configured backends.
- **Playbooks (skills).** 25 Markdown playbooks, for example `oomkilled`, `crashloopbackoff`, `imagepullbackoff`, `high-error-rate`, `gitops-drift`, `log-alert` and `control-plane`.
  - They are selected by matching the alert text *and* the evidence gathered so far, so a generic alert name still gets the right playbook once the events say `ImagePullBackOff`.
  - They ride in the user message, so the system prompt stays byte-identical and the prompt cache holds.
- **Conversation guards** (mentions):
  - the first tool round fixes the namespace scope;
  - logs for more than two pods at once turn into a clarifying question;
  - repeated identical calls are served from a per-investigation memo.
- **Sub-agent delegation** (`SUBAGENT_ENABLED`). When an alert group names two or more services, the lead investigation may delegate one hypothesis per service (up to 3) to sub-investigations that run in parallel. Each reports SUPPORTED, CONTRADICTED or UNPROVEN back to the lead.
- **Prompt-injection framing.** Any tool result containing instruction-like text — for example an imperative naming one of the agent's own tools — is logged and framed as data. It is not dropped: it stays quotable as evidence.

### Node incidents

A node alert (MemoryPressure, DiskPressure, NotReady, evictions) follows the `node-pressure` playbook:
- **Which trigger fired.** The kubelet raises MemoryPressure when the host is within its eviction threshold **or** when pods come within it of the node's *allocatable* memory — the second fires with hundreds of MiB still free on the host. `k8s_node_pods` reports both: the host's memory and the pods' working set against allocatable.
- **What runs outside pods.** When the node's usage is well above its pods' working set, the gap is the OS, kubelet, containerd — and on these control planes etcd, a systemd service. `node_host_snapshot` names those processes and their memory; the RCA must name them with their numbers. `node_host_history` answers what grew: the services and processes whose memory moved over the last day or week, with start, end and change computed by the agent.
- **Control planes.** The controller-manager and scheduler leaders and the API VIP (Leases) make one master heavier than its peers, and the load moves when they do. `control_plane_balance` puts them side by side — who holds which role, each API server's watches and memory, each master's available memory — and computes what stands out. A control-plane node is never cordoned, drained or restarted as the fix; the fix is capacity.

Control-plane components restarting together (kube-vip, kube-controller-manager, kube-scheduler) follow the `control-plane` playbook. They exit on purpose when they cannot renew their leader lease in time, so the investigation reads one exit reason from the logs (`leaderelection lost`, `failed to renew lease`), the restarts per component and master in one query, each master's disk write latency and IO pressure (etcd syncs every write), and then etcd's journal on the slow master. The restarts land on whichever master holds the leases, so the master with the most restarts is often not the slow one.
- **Host logs.** `node_journal` reads the newest lines of one systemd unit's journal (kubelet, containerd, etcd) through the host agent — for example the kubelet's eviction-manager lines. It needs devops-vm-agent version 5 on that host.

## 6. Gates on the answer

Prompt rules alone do not hold on every model, so the important rules are enforced in code:

| Gate | What it catches | What happens |
|---|---|---|
| No evidence | An alert answered with zero tool calls, or a reply that presents tool output it never fetched | One more round to go and look |
| Log gap | A playbook demanded logs and none were read | One more round. The earlier answer is kept if the retry fetched nothing. |
| Image gap | The answer names the image that failed to pull but no working one | One more round to find the tag that works |
| RCA completeness | An RCA missing required sections | One rewrite round. The earlier answer is kept if the rewrite is worse. |
| Confidence cap | High confidence while admitting the logs could not be read | Capped to Medium |
| Template echo, fabricated note | Placeholders left unfilled; a fake `[system note]` claiming an action ran | Removed |
| Runbook | A mutating `kubectl`/`helm`/`flux` command in the RCA's runbook section | Removed. Only read-only commands may appear — `kubectl`/`helm`/`flux` reads, and since 2026-11-30 reads on the host (`journalctl`, `systemctl status`, `df`, `free`, `iostat`, `crictl ps`, `etcdctl endpoint status`, with or without `sudo`). A `\|` inside quotes (a grep pattern) is part of the command, and steps joined on one line are judged, and shown, one per line. |
| Scope decline | An alert answered with "this is out of scope" | One more round to investigate it. If it declines again, the reply says the investigation failed instead — an alert is never called out of scope. |
| Grounding | A resource name that no tool result ever returned | A separate warning message is posted in the thread |
| Unsafe advice | Advice that must never be followed here: cordon or drain a control-plane node, resize the API server or etcd, restart etcd, move or delete control-plane pods | One rewrite round. A line still advising it is marked :no_entry: where it stands, and the RCA leaves with a ":no_entry: Not to be done" note giving the reason. |

Every gate decision is recorded and visible per run on the dashboard's `/harness` page.

## 7. The RCA card

The RCA is posted as Slack Block Kit:
- severity header;
- 📍 Root Cause;
- 📊 Evidence (each fact with the tool that produced it);
- 🚫 Ruled Out;
- 🔧 Recommended Actions;
- ⚠️ Impact;
- 🧭 Runbook (read-only commands);
- 🕑 Recent changes;
- a confidence line;
- a footer with the duration, the number of LLM calls and tool calls, and the backend and model that answered.

If any part of the card is rejected by Slack, the agent retries without the tables and then falls back to plain text. A complete RCA is never lost to a formatting error.

## 8. Recording and replay

Every run — LLM turns, tool calls and gate decisions — is written to `agent_events`. Recorded production runs can be **replayed** offline through the current code as regression tests, and a **benchmark** of fault scenarios (built on the sample apps) measures any change before it ships.

## Other modes

Not every request is an alert. A mention can also start one of these, each with its own budget and output format:

| Mode | Trigger | Difference |
|---|---|---|
| Follow-up | A mention in a thread that already has an RCA | Conversational answer, no RCA format |
| Cluster tour | "explain this cluster", "jelasin namespace X" | Inventory tables built from the cluster itself (never from the model), the request flow, and where each workload is defined in Git. No remediation card. |
| Postmortem | `@agent postmortem`, or automatic on resolve for an assessed severity in `POSTMORTEM_AUTO_SEVERITIES` (default `critical`) | One LLM call writes the narrative. The timeline and numbers are rendered from Postgres. |
