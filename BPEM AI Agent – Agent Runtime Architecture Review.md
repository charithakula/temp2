# BPEM AI Agent – Agent Runtime Architecture Review

Nov 1, 2026 · @Charith

## Executive summary

Recommendation: move the diagnosis and resolution agents out of Foundry hosted agents into a dedicated agent-runtime container (004) on Azure Container Apps. Keep Foundry for models, tracing and evaluations.

- **Why change:** in a bring-your-own VNet, every concurrent hosted-agent session runs in its own micro-VM and takes an IP from the delegated subnet. Capacity is then capped by subnet size and the regional session quota, not by load.
- **What we gain:** IPs scale with replicas, not sessions. API (002) and agents (004) scale and deploy independently. The asynchronous BPEM flow with human sign-off fits a queue-driven worker.
- **What stays:** containers 001–003, APIM MCP servers, the APIM AI layer in front of Azure OpenAI, SAP IS-U / NMS / MDMS integration, AI Search, PostgreSQL and Redis.
- **Hand-off:** 002 passes cases to 004 through Service Bus for durability and burst smoothing; HTTPS stays for interactive calls. If Service Bus is not approved, a PostgreSQL job table is the fallback.
- **Framework:** if LangGraph is not approved by SCE, use Microsoft Agent Framework 1.0, which provides graph workflows, checkpointing and human-in-the-loop.
- **Validate first:** the IP ceiling depends on observed peak concurrent sessions and on whether suspended sessions keep their IP. Confirm both with production metrics and Microsoft before the business case is final.
- **Risk control:** a phased, side-by-side migration with a traffic switch and a rollback to the current Foundry path.

## Decisions requested

Five decisions are needed from the review; owners and dates to be assigned in the meeting.

| # | Decision | Recommendation |
| --- | --- | --- |
| 1 | Move the diagnosis and resolution agents from Foundry hosted agents to container 004 | Approve, with the side-by-side migration below |
| 2 | Orchestration framework in 004 | Microsoft Agent Framework 1.0 if LangGraph is not approved; otherwise keep LangGraph |
| 3 | Hand-off between 002 and 004 | Service Bus; PostgreSQL job table if Service Bus is not approved |
| 4 | Container Apps subnet size | /24 or larger, fixed at environment creation |
| 5 | Human sign-off after beta | Confirm whether it stays for all 250 categories or only for SAP write-backs |

## Current production architecture

Production today runs three containers on Azure Container Apps plus two Foundry hosted agents, and handles 250 BPEM case categories.

| Component | Role | Hosting |
| --- | --- | --- |
| 001 – Next.js | Front end for case review and human sign-off | Azure Container Apps |
| 002 – FastAPI | Backend API, orchestration entry point | Azure Container Apps |
| 003 – Business MCP server | Deterministic SAP business functions | Azure Container Apps |
| Diagnosis agent | Analyses the BPEM case and gathers evidence | Foundry hosted agent |
| Resolution agent | Proposes the fix for human sign-off | Foundry hosted agent |
| APIM (business) | MCP servers and REST APIs in front of SAP IS-U and NMS | Azure API Management |
| APIM (non-business) | Direct-API MCPs | Azure API Management |
| SAP CPI | MDMS data to APIM | SAP Integration Suite |
| Azure OpenAI (via APIM AI layer), AI Search | LLM for narration and case summaries only; retrieval | OpenAI exposed through APIM as the AI layer; AI Search on Azure |
| PostgreSQL, Redis | State, history, cache | Azure |

Guardrail: a human signs off every resolution during the beta phase. Business logic sits in deterministic MCP functions; the LLM only writes narration and summaries.

## What a BPEM case is, with examples

A case is an SAP IS-U BPEM clarification case: the exception record IS-U raises when a business process cannot finish on its own. Each case carries one of our 250 case categories, a status, a priority and its linked objects (business partner, contract account, installation, device).

### Example case types

These are typical IS-U case types; map them to our actual category codes before presenting.

| Case type | What triggered it | What diagnosis checks (via MCP) | Typical resolution |
| --- | --- | --- | --- |
| Implausible meter reading | Read outside the expected tolerance | Consumption history, MDMS interval data, recent device exchange | Accept the read, estimate, or order a re-read |
| Billing outsorted | Invoice failed a validation, such as an amount over threshold | Consumption trend, rate or price changes, prior bills | Release the bill, or reverse and rebill |
| Billing document not created | Billing blocked for an installation | Missing reads, installation facts, contract status | Estimate the read or fix the master data, then bill |
| Move-in / move-out conflict | Overlapping or missing contract dates | Contract history, move dates, occupancy | Correct the dates and re-trigger billing |
| Device mismatch with NMS / AMI | SAP device record differs from the field system | Device data in SAP vs NMS, exchange orders | Align device data in SAP |
| Missing AMI interval data | MDMS data not received for the billing period | MDMS delivery status through CPI, gaps by date | Request re-send or estimate the gap |

### Worked example: implausible meter reading

1. **Pick up:** case of category “implausible read” is taken from the BPEM worklist, by a clerk in 001 or by a trigger.
2. **Diagnosis agent:** pulls the reading, the last 12 months of consumption from IS-U and interval data from MDMS. A deterministic MCP flags that a meter exchange happened two days before the read.
3. **Resolution agent:** proposes “accept the reading; consumption is consistent with the new meter”. The LLM writes the narration and summary for the clerk.
4. **Human sign-off:** the clerk reviews the evidence and approves in 001; 002 records the approval.
5. **Write-back:** a deterministic MCP accepts the read in SAP and completes the BPEM case.

While this case is in steps 2 and 3, it holds two hosted-agent sessions today (diagnosis and resolution), so it uses two IPs.

### When the IP limit bites: concurrency examples

What counts is cases being processed at the same moment, not cases per day. Concurrent cases ≈ cases per minute × minutes each case holds a session. Figures below are illustrative and assume 2 sessions per case, 1 IP per session and a /24 subnet with 251 usable IPs.

| Pattern | Volume and timing | Concurrent cases | IPs needed | Fits a /24? |
| --- | --- | --- | --- | --- |
| Clerks work cases one at a time | 2,000 a day over 8 hours, 2 min each | about 8 | about 17 | Yes |
| Steady automated processing | 10,000 a day over 8 hours, 1 min each | about 21 | about 42 | Yes |
| Morning batch release | 3,000 cases released within 30 min, 2 min each | about 200 | about 400 | No |
| Sessions held during sign-off | 500 a day, each waiting about 2 hours for approval | about 125 | about 250 | At the limit |

The last two rows are the real risk: a batch release or a session left open while a clerk approves can exhaust the subnet even at modest daily volume. Our actual volumes, release pattern and session behaviour during sign-off still need to be confirmed. In particular, if Foundry releases a suspended session's IP between turns, the sign-off row overstates the risk; verify this with Microsoft before it goes into the business case.

## Why the current architecture fails

The current design fails because its capacity is set by a fixed network allocation that we cannot change at runtime, while the load that consumes it is set by the business. Once the two cross, failure is immediate and outside our control.

&#91;embedded content: failure chain · current hosted-agent design\]

### Failure modes

| Trigger | What breaks | Who sees it | Can we recover without Microsoft? |
| --- | --- | --- | --- |
| Batch release of cases (e.g. 3,000 in 30 minutes) | Delegated subnet exhausted; new sessions refused | Clerks see cases stuck or errors in 001 | No: subnet cannot be resized; must wait for sessions to end |
| Sessions held open during sign-off | IPs tied up by idle cases; steady drain until the subnet is full | Slow build-up, then sudden failures at low volume | Only by forcing sessions closed, which loses in-flight context |
| Foundry platform upgrade | Old and new infrastructure run side by side; IP use spikes at Microsoft's timing | Unexplained capacity drop with no change on our side | No: upgrade timing is Microsoft-managed |
| Another project added to the same Foundry account | Shares the subnet; our headroom shrinks | Capacity falls without any change to our deployment | Only by governance over the account |
| Regional session quota reached | Sessions refused even with free IPs | Same symptom as IP exhaustion, different cause | No: quota increase is a support request |
| Growth: more categories or higher adoption | Concurrency rises toward the ceiling | Success turns into instability | No: the ceiling moves only through network redesign or support tickets |

### The four structural reasons

1. **The scaling unit is wrong for the workload.** Each session gets a micro-VM with its own IP. That is built for agents that run untrusted code; ours call deterministic MCPs and use the LLM only for narration, so we pay the full cost of isolation and gain nothing from it.
2. **The limit is fixed at deployment time.** Subnet size cannot be changed in place. Raising it means a network redesign and a new private range from SCE, which is a project in itself.
3. **The headroom is shared and variable.** Data proxies, other projects in the account and platform upgrades draw from the same pool, so the free capacity we measure today is not the capacity we will have tomorrow.
4. **Every remedy depends on Microsoft.** The 1:10 IP-to-session mapping, the session quota and upgrade timing are all support requests or Microsoft decisions, so we cannot commit to an SLA we do not control.

In the recommended design, IPs scale with replicas, the queue absorbs spikes, and the first limit becomes SAP/APIM throughput, which we already manage and can tune.

## Problem: each hosted-agent session takes an IP

In the bring-your-own VNet setup, each hosted agent session runs in a Micro VM with a dedicated network interface and its own IP in the delegated subnet. Concurrency is therefore limited by subnet size.

- **Two agents per case:** each BPEM case can hold a diagnosis session and a resolution session, so peak load across 250 categories multiplies IP demand.
- **Shared subnet:** subnet configuration is per Foundry account. All projects, hosted agents, prompt agents and data proxies share the same delegated subnet.
- **Upgrade spikes:** platform upgrades run old and new infrastructure in parallel, temporarily increasing IP use. Microsoft controls the timing.
- **Quota ceiling:** a larger subnet adds IP headroom but does not raise the per-subscription regional session quota.
- **Workaround needs support:** raising the mapping to 10 sessions per IP (1:10) requires a support request and depends on regional capacity.
- **Sizing:** minimum delegated subnet is /27 (32 addresses, 27 usable after Azure's 5 reserved); Microsoft recommends /24.

Impact: when IPs run out, the platform cannot scale and new sessions fail or queue. That cap is set by network design, not by our code.

### Why this is a red flag

IP demand grows in a straight line with concurrent cases, so the current design has a hard ceiling set by the network.

&#91;embedded content: illustrative model · assumptions in subtitle; replace with observed peak sessions\]

- **Outage, not slowdown:** when IPs run out, the platform cannot scale and new sessions fail or queue in front of users.
- **Fixed once deployed:** subnet size cannot be changed in place; growing it needs a network redesign and new private ranges from SCE.
- **Less headroom than it looks:** data proxies and other projects share the subnet, and upgrades temporarily double usage at Microsoft's timing.
- **A second ceiling:** more IPs do not lift the regional session quota.
- **Workaround not guaranteed:** the 1:10 mapping needs a support request and depends on regional capacity.
- **Paying for unused isolation:** per-session VMs protect agents that run untrusted code; ours call deterministic MCPs.
- **Fails with success:** more case categories and higher adoption move us closer to the limit, the opposite of how production should scale.

## Options considered

Option C, which splits 002 and 004, is the best production fit. Option B is acceptable only as an interim step.

| Aspect | A: Foundry hosted + 002 (current) | B: Agents inside 002 | C: 002 + 004 split (recommended) |
| --- | --- | --- | --- |
| Containers | 001, 002, 003 + 2 hosted agents | 001, 002, 003 | 001, 002, 003, 004 |
| IP usage | Highest: one per concurrent session | Lowest | Low: a few extra replicas |
| Scaling | Per session, capped by subnet and quota | API and agents scale together | Independent: HTTP for 002, queue depth for 004 |
| API responsiveness | Good | Long LLM calls can block the API | Best |
| Fault isolation | Strong: VM per session | Weak: agent issues hit the API | Good: agent failures stay in 004 |
| Async and sign-off flow | Request-driven | Fragile background tasks | Native with Service Bus |
| Deployments | Agent versions in Foundry | Prompt change redeploys the API | Agents deploy on their own |
| Security | Foundry-managed agent identity | One identity for API and agents | Separate identities; 004 internal-only |
| Cost | Pay per active session | Cheapest | Slightly more: replicas + Service Bus |
| Ops effort | Lowest | Low | Medium |
| Change from production | None | Small | Moderate |
| Enterprise production fit | Good when sandboxing is needed | Interim only | Best |

## Scenario flows and bottlenecks

Every design has a bottleneck. Only option C moves it off the network, onto Azure OpenAI quota and SAP capacity, which can be raised and are shared by every option anyway.

&#91;embedded content: scenario flows · A, A with pooling, B, C\]

### How session pooling would work (A+)

Instead of a new hosted-agent session per case, 002 keeps a fixed pool of N sessions and leases a free one for each agent step. Case state lives in PostgreSQL, not in the session, so any session can pick up any case. When a step finishes, the session goes back to the pool.

- **What it fixes:** IP use is capped at N, so the subnet no longer fills up unpredictably.
- **What it does not fix:** concurrency is still capped at N. Cases beyond N wait in line, so latency grows with load instead of IPs.
- **Throughput ceiling:** cases per minute ≈ N ÷ average minutes per agent step. Example: 100 sessions with 30-second steps give about 200 steps a minute; at two steps per case, about 100 cases a minute.
- **Extra build effort:** we would write and run a pool manager (leasing, health checks, timeouts, stuck-session recovery). That is most of the work option C needs, while still carrying the hosted-agent limits.
- **State hygiene:** sessions keep file state between uses, so each lease must clear what the previous case left behind.
- **To confirm with Microsoft:** whether the hosted-agent API supports reusing one session across unrelated cases, and how suspension between turns affects a pooled session.

### Bottleneck by scenario

| Scenario | First bottleneck | What happens at the limit | How to raise it |
| --- | --- | --- | --- |
| A · Current | Subnet IPs and regional session quota | New sessions fail or queue; outage risk | Bigger subnet (redesign), 1:10 mapping and quota requests to Microsoft |
| A+ · Pooling | Pool size N | Cases wait; response time grows | Larger N (still bounded by IPs and quota) |
| B · Agents in 002 | API replicas held by long LLM calls | UI and API slow down for everyone | More 002 replicas, which also scale the agents unnecessarily |
| C · 002 + 004 | SAP/APIM backend throughput, then APIM AI-layer token limits | Queue depth grows; UI stays responsive | Tune SAP/APIM limits; raise AI-layer token quota or add OpenAI backends behind APIM; scale 004 |

The last row's limits apply to every option; in A, A+ and B they are hidden behind the earlier bottleneck. Because the LLM only narrates and summarises, tokens per case are small, so SAP and APIM backend capacity is the more likely first limit in C.

## Foundry hosted agents vs Container Apps

Hosted agents are a strong product, GA since June 2026, but their main strength is per-session VM isolation. Our agents call deterministic MCPs, use the LLM only for narration and summaries, and run no untrusted code, so that isolation adds IP cost without adding value.

| Aspect | Foundry hosted agents | Own Container App (004) |
| --- | --- | --- |
| Maturity | GA, June 2026 | Mature, GA platform |
| IP model | One IP per concurrent session (micro-VM) | Consumption profile: about 1 IP per 10 replicas; each replica serves many sessions |
| Capacity ceiling | Subnet IPs + regional session quota | Subnet only: /24 gives 242 usable IPs, about 1,210 replicas |
| Cost model | Suspended between turns; pay for active execution | Pay per replica; cheaper at steady high volume |
| Isolation | Hypervisor-level, one VM per session | Shared process; fine for deterministic MCP calls |
| Identity | Automatic Entra agent identity | Managed identity per container app |
| Tracing | Built-in OpenTelemetry | OpenTelemetry to App Insights / Foundry, wired by us |
| State | Managed per session | Checkpoints in our PostgreSQL |
| Crash recovery | Platform restarts with original input; code must avoid duplicate actions | Service Bus retries + dead-letter; same idempotency needed |
| Async case processing | Request-driven | Native with a queue |
| Ops effort | Lower | Higher: scaling rules, revisions, health checks |
| Portability | Tied to the Foundry runtime | Portable containers |

**When hosted agents would be the better choice:** agents that run generated code, need per-session file systems, or a team with little operations capacity.

## Recommended target architecture

Four containers: 002 handles users and approvals, and 004 runs the agents behind a queue with no public ingress.

&#91;embedded content: target architecture · 4 containers, queue-driven agents\]

A case flows from the UI through APIM to 002, which queues it. 004 runs diagnosis and then resolution, saves checkpoints, and waits for human sign-off in 002 before any SAP write.

| 002 – FastAPI (API layer) | 004 – Agent runtime (worker) |
| --- | --- |
| Entra ID auth and RBAC for users | Pulls cases from Service Bus |
| Case intake from the UI or SAP BPEM triggers | Workflow orchestration (LangGraph or MAF) |
| Validates cases and enqueues them on Service Bus | Diagnosis agent reads SAP IS-U, NMS and MDMS through MCP |
| Case status and history APIs (PostgreSQL) | Resolution agent proposes the fix |
| Human sign-off endpoints (approve / reject) | Pauses until approval arrives |
| Resumes the workflow with an approval event | On approval, runs the SAP write through 003 with idempotency keys |
| Audit trail of approvals | Writes results and traces to PostgreSQL; caches in Redis |
| Pushes updates to 001 (SignalR / WebSocket) | Calls Azure OpenAI through the APIM AI layer for narration and summaries; AI Search over private endpoint |
| Public ingress through APIM only | Internal only, no public ingress |

### Design decision: how 002 hands cases to 004

Use Service Bus for case processing and plain HTTPS for interactive calls. HTTPS alone works at low volume, but it leaves retries, timeouts and burst handling to 002.

| Aspect | HTTPS (002 → 004) | Service Bus (002 → queue → 004) |
| --- | --- | --- |
| Simplicity | Simplest; no extra service | One more service to approve and run |
| Latency | Lowest; immediate response | Small queue delay |
| 004 restarts mid-case | In-flight request lost unless 002 retries | Message stays queued and is reprocessed |
| Throttling from SAP/APIM or the AI layer | 002 must handle retries and backoff | Queue absorbs spikes; 004 pulls at a safe rate |
| Retries and poison cases | Hand-built | Built-in retries and dead-letter queue |
| Long-running steps | Bound by the ingress request timeout | No request timeout |
| Scaling 004 | On concurrent HTTP requests | On queue depth (KEDA), matching real backlog |
| Coupling | 002 waits on 004 and must know it is up | 002 only drops a message; 004 can be briefly down |
| Batch release of BPEM cases | Floods 004 and SAP at once | Smoothed out |

**Where each is used:** HTTPS for a user asking for a narration or summary on screen now; Service Bus for cases arriving from SAP, batch releases, and resuming after sign-off.

**Fallback if Service Bus is not approved:** a job table in PostgreSQL. 002 inserts the case, 004 claims it with a row lock, processes it and marks it done; a sweeper requeues jobs whose lease expired. It gives the same durability with no new service, at the cost of maintaining a small queue of our own.

## Framework: LangGraph or Microsoft Agent Framework

If SCE requires Microsoft libraries, use Microsoft Agent Framework (MAF) 1.0. It reached 1.0 for .NET and Python on April 3, 2026, with stable APIs and long-term support. The architecture does not change, only the library inside 004.

| Need | LangGraph | Microsoft Agent Framework 1.0 |
| --- | --- | --- |
| Graph orchestration | StateGraph | Graph-based workflows of agents and functions |
| Diagnosis to resolution flow | Nodes and edges | Workflow executors with conditional routing |
| Human sign-off | interrupt() | Request/response pattern for human-in-the-loop |
| Pause and resume | PostgreSQL checkpointer | Workflow checkpointing and hydration |
| MCP tools (003 + APIM MCPs) | MCP adapters | Native MCP support |
| Azure OpenAI / Foundry | langchain-openai | Native Foundry and Azure OpenAI clients |
| Tracing | LangSmith or OpenTelemetry | Built-in OpenTelemetry-compatible telemetry |
| Support | Community / LangChain Inc. | Microsoft, backward-compatible from 1.0 |
| Languages | Python | Python and .NET |

**Changes in 004 if we adopt MAF:**

- Replace LangGraph with `pip install agent-framework`.
- Rebuild diagnosis and resolution as MAF agents inside one workflow.
- Persist checkpoints durably. Confirm which checkpoint stores MAF supports; if PostgreSQL is not supported natively, add a small custom store or use Cosmos DB.
- Keep Service Bus, idempotency keys and the 002 approval endpoints unchanged.
- Path kept open: MAF agents can also run as Foundry hosted agents later if SCE wants that.

## Networking and IP sizing

Use a /24 or larger subnet for the Container Apps environment. Its size cannot be changed after the environment is created.

How Container Apps uses IPs:

- 14 addresses are reserved (12 for Container Apps infrastructure plus Azure's 5 per subnet, as Microsoft counts them).
- Consumption profile: IPs are shared, about 1 IP per 10 replicas.
- Dedicated profile: 1 IP per node.
- Revisions overlap during deployments, so plan headroom.

| Subnet | Available IPs | Max nodes (Dedicated) | Max replicas (Consumption) |
| --- | --- | --- | --- |
| /23 | 498 | 249 | 2,490 |
| /24 | 242 | 121 | 1,210 |
| /25 | 114 | 57 | 570 |
| /26 | 50 | 25 | 250 |
| /27 | 18 | 9 | 90 |

Figures are from Microsoft's Container Apps VNet guidance and assume single-revision mode.

The two /24 figures in this document differ on purpose: the Foundry delegated subnet loses only Azure's 5 reserved addresses (251 usable), while a Container Apps subnet loses 14 (242 available).

Splitting out 004 adds only a few IPs, typically 2–6 depending on min/max replicas, plus one private endpoint IP for Service Bus in the private-endpoint subnet. If hosted agents are fully retired, the Foundry delegated agent subnet can be decommissioned.

## Enterprise readiness checklist

- [ ] **Network:** internal Container Apps environment on a /24+ subnet; private endpoints for Azure OpenAI, AI Search, PostgreSQL, Redis, Service Bus and Key Vault
- [ ] **Ingress:** public traffic only through APIM to 002; 004 has no public ingress
- [ ] **Identity:** a separate managed identity per container; no keys in code; Key Vault for any remaining secrets
- [ ] **AI gateway:** already in place: Azure OpenAI is exposed through the APIM AI layer; confirm token-limit, load-balancing and usage-logging policies cover 004's identity
- [ ] **Reliability:** Service Bus with a dead-letter queue; idempotency keys on every SAP write; workflow checkpoints for resume
- [ ] **Human-in-the-loop:** workflow pauses before any SAP write; the approver and timestamp are recorded in 002
- [ ] **Safety:** Content Safety and prompt shields on inputs; allow-listed MCP tools per agent
- [ ] **Observability:** OpenTelemetry from 002, 003 and 004 to App Insights and Foundry; case ID used as the trace correlation ID
- [ ] **Quality:** Foundry evaluations in CI/CD on a golden set covering the case categories
- [ ] **Scaling:** KEDA queue-depth rule for 004, HTTP rule for 002; min replicas at least 1 in production
- [ ] **Security posture:** Defender for Containers, ACR image scanning, Azure Policy
- [ ] **DR:** backup and restore tested for PostgreSQL; documented recovery for in-flight cases

### Customer data in the LLM path

Narration and summaries are built from IS-U case data, which carries customer PII: names, addresses, account numbers and consumption. The LLM path has to be designed for that, whichever runtime hosts the agents.

- [ ] Mask or tokenise direct identifiers in 004 before a prompt leaves it; send only the fields the narration needs
- [ ] APIM AI-layer logging keeps token counts and metadata, not prompt or completion bodies that contain PII
- [ ] Confirm the Azure OpenAI deployment region meets SCE's data-residency requirement and that prompts are not used for model training
- [ ] Store narration output with the case in PostgreSQL under the same retention rules as the case record
- [ ] Review content-filter and abuse-monitoring settings on the deployment with SCE security
- [ ] Make the agent's evidence and reasoning visible to the approving clerk, so sign-off is informed rather than a rubber stamp

## Migration plan from the production Foundry setup

Migrate side by side: the current hosted-agent path stays live until 004 proves equal or better results, and rollback is a configuration switch.

1. **Stabilise today:** check the delegated subnet size and current peak session use; request the 1:10 IP-to-session mapping if headroom is tight.
2. **Abstract the agent call in 002:** put an interface in front of agent execution so 002 can route a case to Foundry hosted agents or to 004 through a feature flag.
3. **Build 004:** package the existing diagnosis and resolution code (LangGraph, or MAF if SCE requires) in a container; add Service Bus, checkpoints in PostgreSQL and managed identity.
4. **Shadow run:** send a copy of cases to 004 without acting on its results; compare diagnosis and resolution output with production using Foundry evaluations.
5. **Canary:** route a few low-risk case categories to 004 with human sign-off still on; watch error rate, latency and approval rate.
6. **Ramp up:** add case categories in waves until all 250 run on 004.
7. **Decommission:** retire the hosted agents; release the delegated agent subnet once no project uses it.

**Rollback:** flip the feature flag in 002 back to the Foundry path. In-flight cases finish on whichever path they started on.

## Risks and open questions

| Risk | Impact | Mitigation |
| --- | --- | --- |
| More operations work than hosted agents | Team owns scaling, revisions, health checks | IaC templates, KEDA rules, runbooks |
| Behaviour drift during migration | Different results from the same case | Shadow run plus evaluations before any cutover |
| Duplicate SAP writes on retry | Data integrity in IS-U | Idempotency keys; write only after approval |
| MAF checkpoint store fit | Extra build work if PostgreSQL isn't supported | Confirm early; custom store or Cosmos DB |
| Loss of built-in Foundry tracing UX | Slower debugging | OpenTelemetry export to Foundry and App Insights |

**Open questions:**

- [ ] Current delegated subnet size and observed peak concurrent sessions?
- [ ] Do suspended hosted-agent sessions release their IP between turns, or hold it until the session ends? This decides how severe the sign-off scenario really is.
- [ ] Daily case volume, peak hour, and whether cases are released in batches or picked one at a time?
- [ ] Has SCE formally restricted LangGraph, or only expressed a preference for Microsoft libraries?
- [ ] Is Service Bus already approved in the SCE landing zone?
- [ ] Target SLOs for the agent path: time to a proposed resolution, availability, maximum queue wait?
- [ ] Target date for production cutover, and is the human sign-off guardrail staying after beta?

## References

- [Deep dive into Foundry Agent Service networking](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agents-networking-deep-dive)
- [Foundry Agent Service FAQ](https://learn.microsoft.com/en-us/azure/foundry/agents/faq)
- [GA: Hosted agents in Foundry Agent Service](https://mc.merill.net/message/AZ563596)
- [Azure Container Apps custom virtual networks](https://learn.microsoft.com/en-my/azUre/container-apps/custom-virtual-networks)
- [Multiple-agent workflow automation (Azure Architecture Center)](https://learn.microsoft.com/azure/architecture/ai-ml/idea/multiple-agent-workflow-automation)
- [Microsoft Agent Framework Version 1.0](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/agent-framework/overview/agent-framework-overview)
