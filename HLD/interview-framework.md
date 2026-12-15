# HLD Interview Framework (45-60 min)

Use this structure for every HLD question. The tutor uses the rubric at the bottom to grade mocks.

## The 7 steps and time budget (45 min version)

| # | Step | Time | What you produce | Common mistake |
|---|------|------|------------------|----------------|
| 1 | Clarify requirements | 5 min | FR list (3-5 core), NFRs with numbers, out-of-scope list | Jumping to boxes before knowing what you're building |
| 2 | Estimate | 3-5 min | QPS (avg/peak), read:write, storage, bandwidth, cache size | Spending 15 min on arithmetic; or skipping it entirely |
| 3 | API | 3-5 min | 3-6 endpoints with key params & responses | Forgetting pagination / idempotency |
| 4 | Data model | 3-5 min | Entities, keys, choice of store with *reason* | Picking NoSQL "because scale" without access patterns |
| 5 | High-level design | 8-10 min | Diagram: clients → LB → services → cache/DB/queue/blob/CDN; walk one read + one write | Drawing every box you know |
| 6 | Deep dives | 10-15 min | 2-3 hardest parts (the "interesting problem" of this system) | Deep-diving the easy part (e.g., LB algorithms for a chat app) |
| 7 | Wrap-up | 3-5 min | Bottlenecks, failure modes, monitoring, cost, what you'd do next | Ending abruptly; not admitting weaknesses |

### Step 1 prompts you should ask
- Who are the users? How many (DAU/MAU)? Which platforms?
- Which 3 features matter most for this interview?
- Read-heavy or write-heavy? Latency target? Consistency needs (can a like count lag)?
- Global or one region? Any compliance (payments, PII)?
- What can I leave out?

### Step 6: "the interesting problem" for common systems
| System | The real deep dive |
|--------|--------------------|
| URL shortener | ID generation without collisions; read scaling/caching; analytics |
| Instagram/Twitter feed | Fan-out on write vs read; celebrity accounts; ranking |
| WhatsApp | Delivery to offline devices; ordering; ticks (sent/delivered/read); group fan-out |
| YouTube | Upload + transcoding pipeline; adaptive bitrate streaming; CDN |
| Uber/Swiggy | Geo indexing of moving drivers; matching/dispatch; location update rate |
| BookMyShow | Seat hold with expiry; no double booking; payment timeout |
| Razorpay | Exactly-once money movement; idempotency; reconciliation; ledger |
| Google Docs | Concurrent edits: OT vs CRDT; presence; offline |
| Rate limiter | Algorithm choice; distributed atomic counters; fail-open/closed |
| Dropbox | Chunking, delta sync, dedupe, conflict handling |
| Notification system | Multi-channel fan-out, user preferences, retries, rate limits, priority |
| LLM chat / RAG | Streaming, GPU cost, caching, retrieval quality, rate limit by tokens |

### Communication habits that score points
- Say the trade-off out loud: *"I'll choose X over Y because…, and the cost is…"* (interviewers in 2026 stress justifying every choice).
- Check in: *"Does this direction work, or should I go deeper on Z?"*
- Start simple, then evolve: *"For v1 one DB is fine; at 50k writes/s it breaks, so…"*
- Name failure modes before being asked.
- Mention operations and cost: monitoring, alerts, rollout, rough $.

## Grading rubric (tutor uses this; 1-4 each)

| Dimension | 1 | 2 | 3 | 4 |
|-----------|---|---|---|---|
| Requirements & scope | none / jumped in | partial, no numbers | clear FR/NFR with numbers | + prioritised, smart assumptions |
| Estimation | absent | wrong order of magnitude | right magnitude | + used numbers to drive decisions |
| High-level design | missing pieces | works but unjustified | coherent, justified | elegant, evolves from simple |
| Deep dive | none | shallow | correct on the hard part | multiple options compared with trade-offs |
| Trade-offs & failure | none | mentioned when asked | proactive | quantified, includes cost/ops |
| Communication | hard to follow | ok | structured, checks in | drives like a senior engineer |

**Pass bar:** every dimension ≥ 3. Log scores in progress-HLD.md mock table.

## Level expectations
- **SDE-1:** solid basics, correct components, sensible API/schema.
- **SDE-2:** above + correct deep dive on 1-2 hard parts, estimation drives design.
- **Senior/Staff:** drives the session, multiple alternatives, failure modes, operations, cost, org/migration concerns.


## Additional rubric for AI cases / machine coding
Use all existing dimensions and these three additional dimensions (1–4). Pass requires every dimension >=3. Record the extra scores in the existing mock notes and calculate AI mock average over all dimensions. A score of 1 = absent/unsafe, 2 = partial, 3 = correct and justified, 4 = quantified/tested with alternatives and failure recovery.

| Dimension | What 3–4 requires |
|---|---|
| Quality & evaluation | Defined task success, grounding/accuracy as relevant, versioned evals and regression checks; acknowledges uncertainty |
| Latency & cost | Token/time budgets, cancellation, throughput estimates or tests, fallback and resource limits |
| Safety & security | Tenant isolation, validation, authorization outside the model, prompt injection defense in depth, approval for consequential actions, audit and privacy |
