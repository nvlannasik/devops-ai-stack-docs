# Confluence pages — DevOps AI Agent Stack

Seven pages, meant as one parent page and six children, in this order:

| File | Confluence page title | Parent |
|---|---|---|
| `00-overview.md` | DevOps AI Agent Stack — Overview | (space root) |
| `01-architecture.md` | Architecture | Overview |
| `02-investigation.md` | How an Investigation Works | Overview |
| `03-remediation-and-safety.md` | Remediation and Safety Guardrails | Overview |
| `04-deployment-and-configuration.md` | Deployment and Configuration | Overview |
| `05-operations.md` | Operations Guide | Overview |
| `06-slack-user-guide.md` | Slack User Guide | Overview |

## Importing

**Confluence Cloud:**
1. Create the page.
2. Paste the file's content into the editor. Markdown is converted on paste: headings, tables, lists and code blocks.
3. Remove the first `# Title` line if the page title already says it.

**Alternatively**, insert a *Markdown* macro (`/markdown`) and paste the file into it. This keeps the source as-is.

Each page's top line names its audience.

## Diagrams

Five diagrams, made with [archify](https://github.com/tt-a1i/archify) (v3.2.0), live under `diagrams/<name>/`.

| Diagram | Used on | Files |
|---|---|---|
| Common issue-handling flow | Overview | `issue-flow.png` · `.svg` · `.html` |
| Architecture | Overview, Architecture | `architecture.png` · `.svg` · `.html` |
| Reaching a private LLM | Overview | `private-llm.png` · `.svg` · `.html` |
| How an investigation works | How an Investigation Works | `investigation.png` · `.svg` · `.html` |
| Guarded remediation | Remediation and Safety Guardrails | `remediation.png` · `.svg` · `.html` |

**Demo screenshots and videos.** The Overview's *See it in action* section has a 🖼️ placeholder for each screenshot, named `images/demo-01-…png` to `demo-05-…png`, and a 🎬 *add link* cell for each video. Replace each placeholder line with the image, and each cell with the video link or an embedded video.

**Getting them into Confluence.** The pages reference the PNGs with relative paths, which Confluence does not follow. On each page:
1. Upload the PNG as an attachment, or drag it into the editor.
2. Put it where the `![…](diagrams/…png)` line was.

The `.svg` is the vector version, light theme. The `.html` is the interactive original: zoom, focus and dark mode. Link to it from Confluence if you host it somewhere.

**Changing a diagram.** Edit its `candidate.json`, then re-render and re-check it. Run from this folder, with the archify skill installed in the workspace:

```bash
ARCHIFY_CHROME_NO_SANDBOX=1 ARCHIFY_CHROME=<chrome-or-chromium> \
  node ../.claude/skills/archify/bin/archify.mjs finalize <architecture|workflow> \
  diagrams/<name>/candidate.json diagrams/<name>/<name>.html --quality showcase --json
```

Then export PNG and light SVG from the HTML's **Export** menu. The receipts that `finalize` writes are git-ignored.

Facts are as of 2026-10-22: agent `f423d11`, mcp-server `9989bcb`, chart `0.7.0`. Added 2026-10-27: OpenTelemetry tracing (chart `0.8.0`, agent `ab5cff5`, mcp-server `e2e3220`, llm-worker `3fc6681`) — `05-operations.md` and `04-deployment-and-configuration.md`. Revised 2026-10-30: every section now has a description. Also added: the gate chain in check order, secret redaction in MCP tool results (mcp-server `f3aaa54`), the SQS bridge contract and `TRANSPORT=sqs`, and migrations up to `016`. Added 2026-11-02: multi-cluster 2a — the cluster registry, routing and the read-only stg bridge (agent `fb8b013`, gitops `311377a`), migration `017` — `01`, `04`, `05`. Revised 2026-11-03: the cluster question, switch guard and one-language replies, metrics and logs held to the thread's cluster (2b), delegates on their lead's cluster, the dashboard's `/cluster` on the local cluster (agent `b2da8f5`), and the MCP SDK 1.32 / zod 4 upgrade (mcp-server `8930ff8`) — `05`, `06`. Revised 2026-11-03 (later): multi-cluster part 3 + 2c — fixes and GitOps pull requests on stg against its own overlay, state keyed per cluster, the Cluster page per cluster (agent `a775a91`, gitops `cb2c313`) — `01`, `05`, `06`. Revised 2026-11-04: stg reached over HTTP on the LAN instead of the SQS bridge, `MCP_HTTP_CLUSTERS` (agent `99f3f0b`, gitops `ce0bc09`) — `01`, `04`, `05`. Added 2026-11-04: cordon, uncordon and drain through the approval card (mcp-server `bb53982`, agent `7653610`, chart `0.8.1`) — `03`, `06`. Added 2026-11-04: restarting a systemd service on a VM through `devops-vm-agent` (agent `bce6222`, gitops `2933e65`) — `03`, `06`. Revised 2026-11-05: doc sweep — 66 tools (11 write) and 12 whitelisted actions, multi-cluster and VMs in the overview, VM settings and `vm-agent/install.sh` (agent `925aeeb`), node tools outside the namespace allowlist — `00`, `01`, `03`, `04`, `05`. Revised 2026-11-12: an OOMKilled container's memory limit is sized from the limit that killed it and a smaller raise is refused; a restart argued from a probe that every pod is passing is refused (agent `5aeb338`, mcp-server `d1176c6`) — `03`. Revised 2026-11-20: node level and host agents — `k8s_node_pods` and `node_host_snapshot`, `devops-vm-agent` on every node (versions 3–4: host snapshot, cluster and node, LAN endpoint, the `homelab-k8s` playbook), migrations `019`–`020`, the node gate and the control-plane correction, the scope-decline gate, flapping alerts reopening their thread, the Hosts pages and the redesigned Topology page (agent `e44dfc9`, mcp-server `c24c351`, homelab-k8s `1e63176`, gitops `f9965c9`) — `00`–`06`. Added 2026-11-21: host history and `node_host_history` (a point every 5 minutes for 7 days, migration `021`), the daily health digest and `@devops-agent digest` (migration `022`, `DIGEST_*`), and the probe rule extended to pod deletes (agent `886f0f4`, `7dfbaac`, gitops `398e021`) — `01`–`06`. Added 2026-11-24: still-firing alerts stay in their thread, silent hosts announced with etcd's quorum, Flux readiness in the digest and the pre-merge checks, same-subject correlation, recurrences, control-plane balance, journal reads (vm-agent 5), Prometheus rules for nodes and API servers down and for Flux objects not Ready, migrations `023`–`025` (agent `114db6e`, `83b16ea`, `a2f2f7d`, `53facd3`, mcp-server `fcc0e85`, gitops `95e8b7e`, homelab-k8s `11e4b81`) — `01`–`06`. Revised 2026-11-24 (later): the host page's 7-day history, the `/digests` archive (migration `026`) and the tuning hint under each noisy alert (agent `d0bade2`, `e541129`, `294ee58`) — `05`. Revised 2026-11-24 (afternoon): readable failure messages instead of stack traces, the heavy route going on to the light backends when it is out of credit, backends allowed in both routes (agent `2449325`, `c68b127`, chart `0.8.2`) — `01`. Revised 2026-11-30: a group firing again while its investigation runs joins it, investigations cut by a restart are picked up again, the `control-plane` playbook, unsafe advice marked on its own line, and a quoted `|` in a Runbook grep (agent `1a40d1c`, `5047247`, mcp-server `a06b3ad`) — `02`, `05`, `06`. Migration `027`: stored columns on `agent_events` for `/harness` (agent `7a56a45`) — `04`. Host reads in the Runbook and a recurrence capped at 3 iterations (agent `79a021e`, `0049eb3`) — `02`.
