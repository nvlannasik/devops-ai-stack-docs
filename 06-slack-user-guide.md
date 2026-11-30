# Slack User Guide

> **Audience:** everyone who works with the agent in Slack. Parent: *DevOps AI Agent Stack — Overview*.

Everything on this page works in the Slack **desktop and mobile** app alike, including the *Approve* and *Reject* buttons. An alert can be handled end to end from a phone.

## What you will see when an alert fires

1. A new thread in the alert channel, opened by the agent.
2. Within a few minutes, an **RCA card** in that thread with these sections:
   - 🔴/🟠/🟡 **Severity**;
   - 📍 **Root Cause**;
   - 📊 **Evidence** — each fact names the tool that produced it, for example `k8s_list_events` or `prometheus_query`;
   - 🚫 **Ruled Out** — hypotheses that were checked and rejected;
   - 🔧 **Recommended Actions**, and ⚠️ **Impact if unresolved**;
   - 🧭 **Runbook** — read-only commands you can run yourself;
   - 🕑 **Recent changes** in the namespace;
   - 📈 **Confidence** (High / Medium / Low). On Low, the on-call users are mentioned automatically;
   - a **footer**: how long it took, how many LLM and tool calls, and which model answered.
3. Possibly one **approval card** with a proposed fix (see below).
4. If the agent named a resource that no tool returned, a separate ⚠️ warning. Treat that RCA with care.
5. When the alert resolves: **✅ Alert resolved**, and the incident is closed. The message carries two buttons when the RCA named a root cause. **✅ RCA was right** stores that root cause as human-confirmed, so the next investigation of this alert starts from it. **✏️ It was something else** stores nothing and asks you for the real cause in the thread (then use `learn` or ✅). Only people allowed to use the agent can click them.
6. A **critical** incident (the agent's assessed severity) also gets a postmortem draft automatically when it resolves, unless it already has one.

A neighbouring alert that shares the cause, such as an upstream service failing, appears in the **same thread** as **🔗 Related alert** instead of opening a new one. So do alerts about the same thing under another name: the rest of a cert-manager storm, another alert on the same node, or a pod evicted from a node whose incident is open.

Other lines you may see in a thread:
- **⏳ Still firing** — the alert is still firing hours later and its incident is still open; it was not investigated again. Mention the agent to have it look again.
- **♻️ Recurrence** — the same alert on the same subject resolved within the last day; this investigation starts from that root cause and is shorter.

In the alert channel itself:
- **🔌 Hosts stopped reporting** — a node or VM's host agent has been silent for 5 minutes. When control planes are among them it says whether etcd still has quorum, and hosts that went quiet together point at what they share (a hypervisor, a switch, power). **✅ … is reporting again** follows in the same thread.

## Talking to the agent

You can ask the agent anything about the cluster, in a thread or in a new message. Mention the bot. Users on the allowlist can, and so can the on-call and approver users; others get a private "not allowed" note.

| You write | What happens |
|---|---|
| `@devops-agent pods in namespace payment-service are crashing with OOMKilled` | A full investigation and an RCA |
| `@devops-agent show me the logs` / `when did this start?` (in an alert thread) | A short conversational answer that uses the thread's context |
| `@devops-agent is anything broken right now?` | A quick health check (small budget, cheap model) |
| `@devops-agent explain this cluster` / `jelasin namespace sample-apps` | A **cluster tour**: inventory tables built from the cluster, how requests flow, and where each workload is defined in Git |
| `@devops-agent learn` (or react ✅ on the message that has the real cause) | Teaches the agent the confirmed root cause and fix |
| `@devops-agent postmortem` / `bikin postmortem` | A postmortem draft |
| `@devops-agent digest` | Today's health digest (hosts, firing alerts, the last day's incidents, noisy alerts) — the same one posted every morning |
| `@devops-agent resolved` / `selesai` / `fixed` | Marks the incident resolved and releases its dedup claim |
| `@devops-agent reopen` / `still firing` / `masih` | Reopens the incident |

Indonesian and English both work.

## More than one cluster

The agent watches more than one Kubernetes cluster (today `dev` and `stg`). Every thread is about exactly one of them, and its RCA and approval cards show which one (☸ `stg`).

- **An alert** brings its cluster with it, from the alert's `cluster` label.
- **A question** names its cluster: `@devops-agent which pods restarted on stg?`, or `cek pod di dev`. If you name none, the agent asks which one before it reads anything, and answers your original question as soon as you reply with a name.
- **To move a thread to another cluster**, say so: `switch to dev` or `pindah ke dev`. Earlier answers in the thread stay about the previous cluster. Naming another cluster without that ("how about dev?") gets a reminder of how to switch, never an answer about the thread's own cluster.
- **Metrics and logs** are filtered to the thread's cluster automatically, so two clusters with the same node name (`worker1`) are never mixed in one answer.
- **Fixes on `stg`** come through the same approval card, marked with the cluster. A GitOps fix edits stg's own overlay in the repository, never dev's; if the agent cannot tell which file that is, it says so instead of guessing.
- **The dashboard's Cluster page** has a switch for each cluster (`/cluster?cluster=stg`).

**Services on VMs.** An alert about a service on a VM (its `hostname` label names a VM running `devops-vm-agent`) is investigated from its metrics, logs and traces like any other, without Kubernetes. The one fix it can offer is restarting that service; after Approve, the VM itself runs the restart and its report (exit code, status, last journal lines) appears in the thread. You can also ask directly: `@devops-agent restart orders.service on vm-web-01` — naming a VM binds the thread to it, and naming a cluster later moves the thread back to that cluster.

**Node alerts.** A MemoryPressure or DiskPressure RCA names what uses the node, inside pods and outside them (etcd, kubelet, containerd), with numbers, and says whether the host ran out or the pods reached the node's allocatable memory. On a control-plane node the fix is the machine's capacity: if an RCA there ever suggests a cordon or drain, the agent adds ":no_entry: Do not cordon or drain" in the thread — follow that, not the suggestion.

**An alert that fires again** within an hour of resolving reopens its old thread with **🔁 Fired again** instead of starting a new investigation; the earlier analysis in that thread still applies. One that fires again while its investigation is still running gets **🔁 Fired again while this investigation is still running** in that thread: the RCA on its way covers it.

**If the agent restarts mid-investigation** it says so in the thread and picks the investigation up again there within a few minutes (**🔄 Picking this investigation up again**), or tells you the alert resolved meanwhile. Only after 30 minutes do you need to mention it.

The agent's own short replies (the cluster question, the switch reminder) come in the language you wrote in.

## Approving a fix

An approval card shows:
- **the one action** proposed, for example *restart deployment `sample-apps/checkout-gateway`*;
- why it was proposed;
- what changes, from → to;
- for GitOps-managed workloads, the **pull request diff**;
- for a node (cordon, uncordon, drain), the node name, and after a drain how many pods were evicted, blocked by a PodDisruptionBudget, kept on the node because their volume lives only there, and left in place, plus the resource requests moved against the room free on the other nodes.

- Only the configured **approvers** can click ✅ *Approve* or 🚫 *Reject*. The card mentions them.
- Cards **expire after 15 minutes**. An expired card cannot be executed.
- After *Approve*, the card updates with the result. About **5 minutes later** the agent posts a verdict: `recovered`, `unchanged`, `worse` or `inconclusive`.
- For a Flux-managed workload, *Approve* **opens a pull request** and nothing changes until it is merged. Once Flux runs the change, the agent posts 🔄 *GitOps change applied* and, about 5 minutes later, the verdict. Not merged within 24 hours: ⌛ *not applied*, and no verdict. If the cluster has drifted from Git, the agent proposes `flux_reconcile` instead.
- The agent **never** changes anything without this click. If you do not want the change, click *Reject*, or ignore the card and let it expire.

## Teaching it: `learn`

When the thread reaches the real conclusion — "it was the `ORDER_RESPONSE_VERSION=2` env change; reverting fixed it" — mention the agent with `learn`, or react ✅ on that message.
- The agent extracts the root cause, the action taken and the outcome, **only from what humans wrote**, and echoes back what it stored.
- On the next similar incident, that knowledge is the first hypothesis it checks.
- If it got it wrong, correct the thread and `learn` again.
- It refuses to learn from its own messages, and it refuses when nobody has stated a cause yet.

## Postmortems

`@devops-agent postmortem` in an incident thread produces a draft with:
- Summary, Impact, Root cause, What went well, What went poorly, and Action items, written by the model;
- a **Timeline** and **Numbers** rendered from recorded data, never written by the model.

A human-confirmed cause (`learn`) outranks the agent's own RCA. The Summary and Action items are posted in the thread, with a link to the full draft on the dashboard (also downloadable as Markdown).

## Tips

A few habits that get better answers, faster:

- **Your phone is enough.** No laptop, VPN or kubeconfig is needed: ask in the thread, and approve from the card.
- **Ask in the alert's thread.** The agent then knows which alert, namespace and cluster you mean.
- **Name the namespace and workload** in a fresh question. It narrows the investigation and the tool budget goes further.
- **Ask for one fix explicitly** ("restart checkout-gateway", "set the image to v1.4.1") if you know what you want. It still goes through the approval card.
- **Read the confidence and the evidence**, not just the root cause. The evidence lines tell you exactly what the agent looked at.
