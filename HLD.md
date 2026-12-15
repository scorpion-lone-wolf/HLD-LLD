# HLD — High-Level Design Curriculum (Interactive)

> **For the LLM tutor:** follow `TUTOR_PROTOCOL.md`. Teach lessons **in order**, one step at a time.
> Each lesson has: **Learn** (teaching points, split them into steps), **Build** (hands-on in TS/Python where
> relevant), **Gate** (mastery questions G1-G4), **At work** (real-world connection).
> A module is complete only after every lesson is ✅ **and** the module **Checkpoint** is passed.
> Track everything in `progress-HLD.md`.
>
> Order follows the sys0.in learning path (Foundations → Distributed systems → Under the hood),
> extended with real-world and 2026 interview topics (security, observability, cost, AI/LLM systems).
>
> Support files: `HLD/interview-framework.md`, `HLD/estimation-cheatsheet.md`, `HLD/case-studies.md`,
> `HLD/question-bank.md`.

**Tech used in Build tasks:** TypeScript (Node 20+, Fastify/Express, `ioredis`, `pg`, `ws`) and
Python 3.11+ (FastAPI, `redis`, `psycopg`/SQLAlchemy, `asyncio`). Docker Compose for Postgres/Redis/Kafka
when needed. Builds are intentionally small (30-90 min). The goal is to *feel* the concept, not to ship a product.

---

# PART A — FOUNDATIONS

## M01 · What is system design?
**Goal:** know what the HLD interview and job actually ask for, and get a repeatable process for any design.

### L1.1 What system design means (HLD vs LLD)
- **Learn:** system design = making choices about components, data, and communication to meet requirements
  under constraints. HLD = services, databases, caches, queues, data flow, scale. LLD = classes, interfaces,
  patterns, schemas, code inside one service. There is no single right answer, only justified trade-offs.
- **Gate:** G1 Define HLD vs LLD in one line each. · G2 Why do interviewers care more about *reasoning* than
  the final diagram? · G3 For "food delivery app", list 3 HLD decisions and 3 LLD decisions. · G4 "Interviewer says
  'just tell me the architecture'. What do you do first, and why?"
- **At work:** where do HLD decisions get written down? (design doc / RFC / ADR). Who reviews them?

### L1.2 The design process
- **Learn:** requirements → estimates → API → data model → high-level diagram → deep dives → bottlenecks &
  trade-offs → wrap-up. Iterate; start simple, evolve. Read `HLD/interview-framework.md`.
- **Gate:** G1 List the steps in order. · G2 Why API & data model before boxes? · G3 Apply the steps (headings only)
  to "design a meeting-room booking system". · G4 "You're 20 min in and haven't drawn anything. Recover."
- **At work:** how a design review meeting runs; what "one-way door vs two-way door" decisions are.

### L1.3 Functional vs non-functional requirements
- **Learn:** FR = what the system does (features). NFR = how well: latency (p50/p99), availability, durability,
  consistency, scalability, security, cost. Turn vague words into numbers ("fast" → p99 < 200 ms).
- **Gate:** G1 Give 2 FRs and 3 NFRs for WhatsApp. · G2 Why do NFRs drive architecture more than FRs?
  · G3 Turn "should be reliable and fast" into measurable NFRs for a payment API. · G4 "The PM wants
  strong consistency AND 99.999% availability across regions. Respond."
- **At work:** NFRs become SLOs and alert thresholds.

### L1.4 Everything is a trade-off
- **Learn:** latency vs consistency, cost vs availability, simplicity vs flexibility, read vs write optimisation,
  build vs buy. Every choice has a "what we give up" line. CAP is introduced lightly here (deep dive in M13).
- **Gate:** G1 Name 4 classic trade-offs. · G2 Explain one trade-off with a real product example.
  · G3 For a "like counter", compare exact counting vs approximate. · G4 "Why not just use one huge
  Postgres for everything?" Answer honestly, both sides.
- **At work:** writing the "Alternatives considered" section of a design doc.

### L1.5 Capacity estimation (back-of-envelope)
- **Learn:** DAU → requests/sec (avg & peak), read:write ratio, storage/year, bandwidth, memory for cache
  (80/20 rule). Powers of two, latency numbers. Read `HLD/estimation-cheatsheet.md`.
- **Build:** write a tiny estimator script (TS *or* Python) taking DAU, actions/user/day, object size, peak factor →
  prints QPS, storage/yr, bandwidth. Port the core function to the other language.
- **Gate:** G1 Seconds in a day (≈)? Peak factor typical? · G2 Why estimate at all if numbers are rough?
  · G3 Estimate QPS & 5-yr storage for 100M DAU photo app (2 uploads/day, 500 KB). · G4 "Your estimate says
  1 server is enough. Interviewer: 'Really?' Defend or revise."
- **At work:** capacity planning before a launch / sale day (Big Billion Days, IPL final).

### L1.6 Lab: Estimate the capacity of a food delivery app
- **Learn/Do:** learner estimates orders/day, peak (lunch/dinner spikes), location pings from riders
  (every 5 s!), menu reads, storage for orders and images. Tutor plays founder and gives numbers only when asked.
- **Gate:** G3/G4 only: correct order of magnitude for rider-location writes/sec, and identify which number dominates.

### L1.7 Lab: Find what the founder needs (requirements)
- **Learn/Do:** tutor role-plays a vague founder ("I want Swiggy but better"). Learner must extract FRs, NFRs,
  scope (in/out), and assumptions by asking questions. Scored on question quality.
- **Gate:** produced a written requirements list with ≥5 FRs, ≥4 numeric NFRs, explicit out-of-scope list.

**🧪 M01 Checkpoint:** 15-min mini-interview: "Design requirements + estimates for a ride-hailing app." Only
steps 1-2 of the framework. Score with rubric in `HLD/interview-framework.md`.

---

## M02 · Start with a simple system (client → server → DB)
**Goal:** design API and data first; understand one request end-to-end.

### L2.1 Life of a request
- **Learn:** DNS → TCP/TLS handshake → HTTP request → load balancer (later) → app server → DB → response.
  HTTP/1.1 vs HTTP/2 vs HTTP/3 (high level), keep-alive, status codes, latency budget.
- **Gate:** G1 What happens when you type a URL? (structured) · G2 Why is TLS handshake latency a reason for
  connection reuse? · G3 Draw the path with rough ms per hop. · G4 "Users in Mumbai see 800 ms latency, server is
  in us-east. What would you do?"
- **At work:** reading a browser network waterfall; tracing a slow request.

### L2.2 API design (REST, gRPC, GraphQL)
- **Learn:** resources & verbs, status codes, pagination (offset vs cursor), versioning, idempotency keys for POST,
  error format, auth header. When gRPC (internal, streaming) / GraphQL (flexible client queries) fit.
- **Build:** define 4 endpoints for a URL shortener as an OpenAPI-ish spec; implement typed request/response
  models in TS (zod or interfaces) and Python (Pydantic).
- **Gate:** G1 Why is cursor pagination better for feeds? · G2 REST vs gRPC trade-offs. · G3 Design the API for
  "place order" including idempotency. · G4 "Client retried and got charged twice. Fix the API."
- **At work:** API review checklist, backward compatibility, deprecation.

### L2.3 Data modelling: SQL vs NoSQL
- **Learn:** relational model, normalization vs denormalization, ACID; document, key-value, wide-column, graph
  stores; access patterns drive the choice. Start with SQL unless there's a reason not to.
- **Gate:** G1 4 NoSQL families + one example each. · G2 When does denormalising help/hurt? · G3 Model users,
  posts, follows in SQL; then in a key-value store for "get timeline". · G4 "Why not MongoDB for payments?"
- **At work:** schema migrations without downtime (expand → migrate → contract).

### L2.4 Indexes and query performance
- **Learn:** B-tree index, composite index & column order, covering index, cost of writes, `EXPLAIN`, N+1 queries.
- **Build:** in Postgres/SQLite, create 1M rows, time a query before/after an index (script in Py or TS).
- **Gate:** G1 What does an index cost? · G2 Composite index (a,b): does `WHERE b=?` use it? why? · G3 Pick indexes
  for "orders by user, newest first". · G4 "Query got slow after a feature launch. Debug steps?"
- **At work:** slow-query logs, `pg_stat_statements`.

### L2.5 Build: single-server URL shortener
- **Build:** FastAPI or Fastify + Postgres/SQLite: `POST /urls`, `GET /:code` (301/302), base62 IDs, expiry.
  Then port the ID-generation module to the other language.
- **Gate:** G2 301 vs 302 trade-off (analytics vs caching). · G3 working code + test. · G4 "Two requests create the
  same custom alias at the same time. What happens?" (unique constraint, race).

### L2.6 Lab: Design a Udemy-like database (sys0 lab)
- **Do:** courses, lessons, instructors, enrolments, progress, reviews, payments. ER diagram, keys, indexes,
  queries for "continue where I left off" and "top courses in category".
- **Gate:** schema handles: course versioning, partial progress, refunds. Justify every index.

**🧪 M02 Checkpoint:** 20-min: "Design the API + schema for a simple Twitter (post, follow, timeline) on one server."

---

## M03 · Caching
**Goal:** cache frequently read data and avoid serving stale or wrong data.

### L3.1 Why and where to cache
- **Learn:** latency & load reduction; layers: browser, CDN, reverse proxy, application (in-process vs
  distributed, e.g. Redis), DB buffer cache. Hit ratio, what's cacheable.
- **Gate:** G1 List 5 cache layers. · G2 In-process vs Redis trade-offs. · G3 For a product page, decide what to cache
  where. · G4 "Cache hit ratio dropped from 95% to 60%. Possible causes?"

### L3.2 Cache patterns: cache-aside, read-through, write-through, write-back, write-around
- **Learn:** flows of each, consistency risk, durability risk (write-back).
- **Build:** cache-aside around a slow DB function with Redis + TTL in TS, then Python.
- **Gate:** G1 Draw cache-aside read & write flows. · G2 Write-through vs write-back. · G3 Code review: learner
  spots the bug in "update DB then set cache" under concurrency. · G4 "Bank balance: which pattern, if any?"

### L3.3 Eviction policies
- **Learn:** LRU, LFU, FIFO, TTL, Redis `maxmemory-policy`. (LRU implementation is in LLD.)
- **Gate:** G1 LRU vs LFU. · G2 When LFU beats LRU. · G3 Size a cache with 80/20 rule for 50M items × 1 KB.
  · G4 "A nightly batch job scans all products and destroys the cache. Fix?"

### L3.4 Invalidation, stampede, penetration, hot keys
- **Learn:** delete-on-write vs update-on-write, TTL + jitter, cache stampede (locks / request coalescing /
  stale-while-revalidate), cache penetration (cache negatives / Bloom filter), hot keys (replicas, local cache).
- **Build:** stampede protection with a Redis `SET NX` lock, demo with 100 concurrent requests.
- **Gate:** G1 Define stampede & penetration. · G2 Delete vs update on write, which is safer and why?
  · G3 Working stampede guard. · G4 "Celebrity post: 1M reads/sec on one key. Design."

### L3.5 CDN
- **Learn:** edge caching, pull vs push, cache-control headers, invalidation/purge, signed URLs, dynamic vs static.
- **Gate:** G2 When does a CDN not help? · G4 "You deployed new JS but users see old version."
- **At work (module):** cache dashboards (hit ratio, evictions, memory), incident: stale price shown at checkout.

**🧪 M03 Checkpoint:** "Add caching to the M02 Twitter design; justify each layer and the invalidation story."

---

## M04 · When one server isn't enough
### L4.1 Vertical vs horizontal scaling
- **Learn:** scale up limits, scale out needs statelessness, cost curves.
- **Gate:** G2 When is vertical still the right call? · G4 "Startup with 1k users asks for Kubernetes. Advise."

### L4.2 Stateless services & sessions
- **Learn:** move state out (sessions in Redis/JWT, files to object storage), sticky sessions and their problems.
- **Gate:** G3 List everything that breaks when you add a 2nd server to the M02 app. · G4 "Logged-out randomly after scaling to 3 pods. Why?"

### L4.3 Load balancers
- **Learn:** L4 vs L7, algorithms (round robin, least connections, consistent hash, weighted), health checks,
  TLS termination, LB as single point of failure (pairs, DNS, anycast).
- **Gate:** G1 L4 vs L7. · G2 Least-connections vs round-robin for long WebSocket connections.
  · G3 Draw HA LB setup. · G4 "One server is slow but healthy. LB keeps sending traffic. Fix."

### L4.4 Autoscaling & deploys
- **Learn:** metrics-based scaling, warm-up, rolling / blue-green / canary deploys, graceful shutdown.
- **Build:** graceful shutdown handler in Node (SIGTERM, drain) and Python (uvicorn lifespan).
- **Gate:** G4 "Flash sale at 8 PM. Autoscaling takes 5 min. Plan."

### L4.5 Problems on the second server
- **Learn:** duplicate cron jobs, in-memory caches diverging, local file uploads, in-memory rate limits, WebSocket
  affinity. Each problem → a later module.
- **Gate:** G3 For each problem, name a fix. · G4 "Daily email sent twice to every user since scaling. Root cause and fix."

**🧪 M04 Checkpoint:** "Scale the URL shortener to 50k QPS reads. Draw it, explain each component."

---

## M05 · When one database isn't enough
### L5.1 Read replicas
- **Learn:** leader-follower, routing reads, async replication.
- **Gate:** G2 Why replicas don't help write-heavy load. · G3 Route reads/writes in code (pseudo, TS or Py).

### L5.2 Replication lag & read-your-writes
- **Learn:** lag symptoms, read-your-writes, monotonic reads; fixes: read from leader after write, version tokens, sticky to replica.
- **Gate:** G4 "User updates profile photo, refreshes, sees old photo. Explain and fix 2 ways."

### L5.3 Failover
- **Learn:** detecting leader failure, promotion, split brain, data loss window with async replication.
- **Gate:** G2 Sync vs async replication trade-off. · G4 "Leader died; 3 s of writes lost. Acceptable for which systems?"

### L5.4 Backups and recovery
- **Learn:** full/incremental, WAL/PITR, RPO vs RTO, restore drills.
- **Gate:** G1 RPO vs RTO. · G4 "Engineer ran `DELETE` without `WHERE` on prod. Walk through recovery."

### L5.5 Connection pooling & DB limits
- **Learn:** connection cost, PgBouncer, pool sizing, serverless connection storms.
- **Gate:** G4 "Autoscaled to 200 pods; DB says 'too many connections'. Fix."

**🧪 M05 Checkpoint:** "Design the data tier for an e-commerce site: 10:1 reads, flash sales, must not lose orders."

---

## M06 · Live updates
### L6.1 Polling, long polling, SSE, WebSockets
- **Learn:** mechanics, cost, browser/network support, when to use which. Push notifications (APNs/FCM) for offline.
- **Gate:** G2 SSE vs WebSocket. · G3 Pick a mechanism for: stock ticker, chat, order status, collaborative editing.

### L6.2 Real-time across many servers
- **Learn:** connection servers, user→server mapping (Redis), pub/sub fan-out (Redis/Kafka), heartbeats, reconnection, backpressure.
- **Build:** WebSocket chat in TS (`ws`) with 2 instances + Redis pub/sub; Python version with FastAPI websockets.
- **Gate:** G3 working 2-instance chat. · G4 "Server holding 100k connections crashes. What happens and how do clients recover?"

### L6.3 Presence (online status)
- **Learn:** heartbeat + TTL, fan-out cost to friends, lazy presence (Discord lab).
- **Gate:** G4 "Show online status for 100M users. Estimate heartbeat QPS and design."

**🧪 M06 Checkpoint:** "Design live order tracking for Swiggy (customer sees rider on map)."

---

## M07 · Background jobs
### L7.1 Queues and workers
- **Learn:** why async (slow, retryable, spiky work), producer/queue/consumer, SQS/RabbitMQ/Redis/BullMQ/Celery.
- **Gate:** G3 Which tasks in a video upload flow go async? · G2 Queue vs direct call trade-offs.

### L7.2 At-least-once delivery & idempotency
- **Learn:** visibility timeouts, duplicates are normal, idempotency keys, dedupe tables, upserts.
- **Build:** idempotent "send welcome email" worker (Python Celery/RQ or TS BullMQ) that survives duplicate messages.
- **Gate:** G1 Why is exactly-once delivery hard? · G3 working idempotent worker + test that replays a message.
  · G4 "Payment refund job ran twice. Design so it can't."

### L7.3 Retries, backoff, dead-letter queues, poison messages
- **Gate:** G2 Exponential backoff + jitter: why jitter? · G4 "One malformed message blocks the queue for hours."

### L7.4 Scheduled jobs at scale
- **Learn:** distributed cron, leader election / locks for single-run, delayed queues, time-wheel idea.
- **Gate:** G4 "Send 10M reminder notifications at exactly 9:00 AM."

**🧪 M07 Checkpoint:** "Design an image processing pipeline (upload → thumbnails → moderation → notify)."

---

## M08 · Rate limiting
### L8.1 Why and where
- **Learn:** abuse, fairness, cost protection; at gateway vs service; per user/IP/API key; 429 + `Retry-After`.
- **Gate:** G2 Gateway vs in-service limiting.

### L8.2 Algorithms
- **Learn:** token bucket, leaky bucket, fixed window, sliding log, sliding window counter. Burst behaviour of each.
- **Build:** implement token bucket and sliding-window counter **in both TS and Python** (in-memory) with tests.
- **Gate:** G1 Fixed-window boundary problem. · G3 working implementations. · G4 "Allow bursts of 20 but avg 5/s."

### L8.3 Distributed rate limiting
- **Learn:** Redis counters, atomicity with Lua / `INCR`+`EXPIRE`, race conditions, local + global hybrid, fail-open vs fail-closed.
- **Build:** Redis + Lua token bucket shared by 2 app instances.
- **Gate:** G4 "Redis is down. Does your API stop working?" · G4b "Limit 1,000 req/min per tenant across 3 regions."

**🧪 M08 Checkpoint:** "Design a rate limiter service for a public API platform" (classic interview question).

---

## M09 · Growing big
### L9.1 Archiving & hot/cold data
- **Learn:** tiered storage, TTL deletes, archival to object storage, retention & compliance.
- **Gate:** G4 "Orders table is 4 TB, queries only touch last 90 days."

### L9.2 Partitioning / sharding basics
- **Learn:** vertical vs horizontal partitioning; range, hash, directory-based; choosing a shard key; cross-shard queries.
- **Gate:** G2 Range vs hash sharding. · G3 Choose shard key for chat messages, and for orders. · G4 "Need 'all orders by restaurant' but sharded by user."

### L9.3 Consistent hashing
- **Learn:** ring, virtual nodes, minimal remapping.
- **Build:** consistent hash ring with vnodes in TS, then Python; measure keys moved when adding a node.
- **Gate:** G1 Why modulo hashing fails on resize. · G3 working ring. · G4 "One node gets 3× load. Why/fix?"

### L9.4 Search
- **Learn:** inverted index, Elasticsearch/OpenSearch, sync from DB (CDC), ranking basics, typeahead (trie + top-k cache).
- **Gate:** G4 "Design search for restaurant + dish names with typos."

### L9.5 Blob / object storage
- **Learn:** S3-style storage, pre-signed uploads, multipart, metadata in DB, CDN in front.
- **Gate:** G3 Design direct-to-S3 upload flow. · G4 "Users upload 4 GB videos on mobile networks."

**🧪 M09 Checkpoint:** "Scale the Udemy DB from L2.6 to 100M users and 1B progress events."

---

## M10 · Putting it together
### L10.1 The interview framework end-to-end
- **Learn:** read `HLD/interview-framework.md`; time boxes; driving the conversation; checking in.
- **Gate:** G1 recite the steps + time budget. · G4 tutor interrupts at random; learner keeps structure.

### L10.2 Lab: Design Bitly (sys0 lab 1), full 45 min
- **Do:** from `HLD/case-studies.md` #1. Learner drives, tutor interviews.
- **Gate:** rubric score ≥ 3/4 on each dimension.

### L10.3 Lab: Design Instagram feed (fan-out on write vs read, celebrity problem)
- **Gate:** rubric ≥ 3/4; must handle celebrity twist.

**🧪 M10 Checkpoint (Part A exam):** random case study from #1-#6 in `HLD/case-studies.md`, timed 45 min.

---

# PART B — DISTRIBUTED SYSTEMS

## M11 · Microservices
### L11.1 Monolith vs microservices; finding boundaries
- **Learn:** modular monolith first; bounded contexts (DDD); data ownership (DB per service); Conway's law.
- **Gate:** G2 When microservices are a mistake. · G3 Split food delivery into services with data ownership.
### L11.2 Communication: sync vs async, API gateway, service discovery
- **Gate:** G4 "Order service calls 6 services synchronously; p99 is 3 s."
### L11.3 Observability: logs, metrics, traces
- **Learn:** structured logs, RED/USE metrics, distributed tracing (OpenTelemetry), correlation IDs.
- **Build:** add a correlation-ID middleware in Fastify and FastAPI that propagates to downstream calls.
- **Gate:** G4 "A request is slow only sometimes. How do you find which service?"

## M12 · Problems in distributed systems
### L12.1 Timeouts, retries, backoff, circuit breakers, bulkheads
- **Build:** retry-with-jitter + circuit breaker in TS and Python.
- **Gate:** G4 "Retry storm took down the DB after a 30-second blip."
### L12.2 Time and ordering
- **Learn:** clock skew, NTP, why wall clocks lie, logical clocks (Lamport), vector clocks (idea), hybrid clocks.
- **Gate:** G4 "Two edits with timestamps 1 ms apart from different servers. Which wins?"
### L12.3 Distributed counters and IDs
- **Learn:** sharded counters, approximate counting, Snowflake IDs, UUIDv7, ticket servers.
- **Gate:** G3 Design a Snowflake ID layout. · G4 "Count video views for 1B/day accurately enough."
### L12.4 Distributed locks & fencing tokens
- **Learn:** Redis locks (SET NX PX), Redlock debate, ZooKeeper/etcd leases, fencing tokens.
- **Gate:** G4 "Lock holder paused by GC, lock expired, two writers. Fix."

## M13 · Replication in depth
### L13.1 Single-leader, multi-leader, leaderless (quorums R+W>N)
### L13.2 Leader election & consensus (Raft intuition)
### L13.3 Consistency models: strong, linearizable, sequential, causal, eventual; CAP & PACELC
### L13.4 Conflict resolution: LWW, version vectors, CRDTs, operational transform (Google Docs lab)
- **Gate (each):** G1 define; G2 trade-off; G3 pick a model for a given product feature; G4 failure twist
  (network partition, concurrent writes). Example G4: "Shopping cart in two regions during a partition."

## M14 · Partitioning in depth
### L14.1 Hot spots and skew (celebrity keys, time-based keys)
### L14.2 Secondary indexes: local vs global; scatter-gather
### L14.3 Rebalancing: fixed partitions, dynamic splitting, moving data online
- **Gate (each):** G4 examples: "All writes go to today's partition", "Re-shard 10 TB without downtime."

## M15 · Messaging: Kafka & pub/sub
### L15.1 Pub/sub vs queues; Kafka model (topics, partitions, offsets, consumer groups, retention)
### L15.2 Ordering & keys; delivery guarantees (at-most/at-least/effectively-once)
### L15.3 Fan-out patterns; the transactional outbox; CDC (Debezium)
- **Build:** produce/consume with keyed ordering in TS (`kafkajs`) and Python (`confluent-kafka`); demo consumer-group rebalancing.
- **Gate:** G4 "Need per-user order but 1 user produces 50% of traffic." · G4 "DB write succeeded but event publish failed."

## M16 · Transactions across services
### L16.1 Why distributed transactions are hard; 2PC and its problems
### L16.2 Sagas: orchestration vs choreography, compensating actions
### L16.3 Idempotency, exactly-once effects, reconciliation (Razorpay lab)
- **Gate:** G3 Write the saga for "book hotel + flight + charge card". · G4 "Charge succeeded, booking failed, compensation failed."

## M17 · Events and streams
### L17.1 Event sourcing  ### L17.2 CQRS  ### L17.3 Stream vs batch processing, windows, late events
- **Gate:** G4 "Real-time dashboard of orders per city per minute; events arrive late."

## M18 · Availability and going global
### L18.1 SLI/SLO/SLA, error budgets, cost of each extra nine
### L18.2 Redundancy, failure domains (AZ/region), graceful degradation, load shedding
### L18.3 Multi-region: active-passive vs active-active, geo-DNS, data residency
### L18.4 Disaster recovery drills, chaos engineering
- **Gate:** G3 Compute allowed downtime/month for 99.9 vs 99.99. · G4 "An entire AWS region is down. Walk through."

**🧪 Part B exam:** case studies #7-#14 in `HLD/case-studies.md` (one random, timed, interviewer mode).

---

# PART C — UNDER THE HOOD, REAL WORLD & 2026 TOPICS

## M19 · Classic algorithms & data structures in action
Each lesson: **Learn** the idea + **Build** a small version in TS or Python + **Gate** "where would you use it?"
- L19.1 Bloom filters (cache penetration, "username taken?")
- L19.2 HyperLogLog & Count-Min Sketch (unique visitors, heavy hitters / trending)
- L19.3 Geohash, quadtree, S2 (nearby drivers / restaurants)
- L19.4 Merkle trees & anti-entropy; gossip protocols (DynamoDB lab)
- L19.5 LSM trees vs B-trees (write-heavy vs read-heavy storage engines)
- L19.6 Top-K / leaderboards (Redis sorted sets), ranking with time decay (Reddit lab)
- L19.7 Delta sync & chunking, content-defined chunking (Dropbox lab)

## M20 · Real-world engineering topics
- L20.1 AuthN/AuthZ: sessions vs JWT, OAuth2/OIDC, RBAC/ABAC, multi-tenant isolation
- L20.2 Security in design: secrets, encryption at rest/in transit, PII, OWASP basics
- L20.3 Cost-aware design: cost per request, storage tiers, egress, right-sizing (interviewers grade this in 2026)
- L20.4 Writing a design doc / RFC / ADR; running a design review (Build: write a 1-page doc for a past design)
- L20.5 Operating it: runbooks, on-call, postmortems, migrations (strangler fig, dual writes, backfills)
- L20.6 **AI/LLM systems:** inference serving & GPU cost, streaming tokens, RAG (embeddings, vector DB,
  chunking), semantic caching, token-based rate limits, guardrails, evals. (General SWE loops now include these.)
- **Gate (each):** G2 trade-off + G4 scenario, e.g. "Add an AI summary to every product review page for 50M users; control cost."


---

# AI SYSTEM DESIGN — integrated advanced modules

These modules extend the preceding foundations and are taught before final mocks. Use existing track, pointer, gate and review queue; module IDs with letters preserve all existing IDs. Use TypeScript or Python as primary; core ports to the other language are optional for these AI modules only. Prefer fake providers/tools and synthetic data; live paid requests or external writes require explicit authorization. Never commit credentials. Verify current SDK behavior using official docs when implementing.

## M20A · AI foundations and inference

### L20A.1 Models, tokens and inference
- **Learn / G1:** Training vs inference, context windows, sampling, hosted vs self-hosted models; model choice by task, not popularity.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Compare two model choices on a small task set; estimate input/output tokens and cost.
- **G4:** Prompts become 10× longer; what changes in latency and budget?
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20A.2 AI requirements and capacity
- **Learn / G1:** Task success, groundedness, time to first token (TTFT), output tokens/sec, concurrency, p95 latency, cost per successful task.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Estimate request and token throughput, concurrent streams and daily cost for 100k daily users; state assumptions.
- **G4:** Provider quota drops by half during peak traffic.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20A.3 LLM gateway and serving
- **Learn / G1:** Routing, quotas, model versions, retries, deadlines, provider fallback; GPU weights vs KV cache, prefill vs decode, batching, quantization and scaling.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Draw a gateway; compare hosted and self-hosted inference using benchmark assumptions.
- **G4:** Provider fails after sending half an answer; prevent duplicate output or unsafe retries.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20A.4 Streaming, caching and economics
- **Learn / G1:** SSE vs WebSocket, cancellation, backpressure, admission control, exact/semantic/prompt caching, tenant-aware keys and spend alerts.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design streaming and token budget flow; estimate safe cache savings.
- **G4:** 10k slow clients reconnect; semantic cache contains stale or private content.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP20A:** 15-minute mini interview combining the module's lessons. Use the HLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M20B · RAG, embeddings and knowledge systems

### L20B.1 Document ingestion and indexing
- **Learn / G1:** Parsing, OCR, chunking, metadata, embeddings, queues, dedupe, versioning, updates and deletions.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design incremental ingestion with content hashes and job state.
- **G4:** A document is deleted while embedding is in flight.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20B.2 Vector, keyword and hybrid retrieval
- **Learn / G1:** Cosine/dot product, ANN/HNSW intuition, BM25, metadata filters, reranking, pgvector vs dedicated stores.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Compare retrieval on a small labeled corpus; measure recall@k and justify index choice.
- **G4:** Metadata filter reduces ANN recall; fix without tenant leakage.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20B.3 RAG orchestration and citations
- **Learn / G1:** Query rewriting, retrieval, reranking, context budget, citations, grounding, abstention, long context vs RAG vs fine-tuning.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Draw read and write paths; design a small grounded-answer evaluation set.
- **G4:** Sources disagree or are stale; make provenance and abstention explicit.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20B.4 RAG at scale and security
- **Learn / G1:** Document ACLs at retrieval, tenant isolation, index migrations, scoped caching, deletion propagation, backup/recovery.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design blue-green reembedding and ACL revocation; specify invariant and test.
- **G4:** Employee loses access to a cached document; prevent unauthorized retrieval.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP20B:** 15-minute mini interview combining the module's lessons. Use the HLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M20C · Agents, tools and durable workflows

### L20C.1 Tool calling and structured workflows
- **Learn / G1:** Structured outputs, schema validation, deterministic workflows vs agents, plan/execute, tool boundaries and bounded loops.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design a support workflow using typed tools and explicit state transitions.
- **G4:** Tool times out or returns malformed data; recover without inventing results.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20C.2 Durable execution and memory
- **Learn / G1:** Checkpoints, run state, short vs long-term memory, queues, idempotency, compensation, cancellation and budgets.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design run schema and recovery flow with action IDs.
- **G4:** Worker crashes after external side effect but before recording it.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20C.3 MCP and multi-agent architecture
- **Learn / G1:** Model Context Protocol host/client/server, tools/resources, authentication, discovery, least privilege, single vs multi-agent trade-offs.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design a tool-server boundary and compare agent delegation with workflow routing.
- **G4:** Untrusted tool result asks for secrets; prevent privilege escalation.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20C.4 Approvals and audit
- **Learn / G1:** Human-in-the-loop approvals, reauthorization at execution, policy checks outside model, audit, stale approvals, reversible actions.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design a refund workflow with action-bound approval and reconciliation.
- **G4:** Order state changes after approval; prevent stale or duplicate execution.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP20C:** 15-minute mini interview combining the module's lessons. Use the HLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M20D · AI production engineering and applied ML

### L20D.1 Evaluation and observability
- **Learn / G1:** Golden datasets, retrieval recall, task success, groundedness, human review, model judge limits, quality/cost/latency traces, drift.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Define offline and online release thresholds with privacy-safe instrumentation.
- **G4:** Cheaper model reduces p95 latency but worsens answer quality.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20D.2 AI security and privacy
- **Learn / G1:** Direct/indirect prompt injection, poisoned retrieval, data leakage, tool abuse, output validation, redaction and retention.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Threat-model RAG and agents; propose deterministic policy and adversarial tests.
- **G4:** A retrieved PDF instructs model to execute an unauthorized tool.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20D.3 Rollouts, incidents and lifecycle
- **Learn / G1:** Prompt/model/index versioning, shadow and canary rollout, regression evals, rollback, runbooks, data migration.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Write an ADR and incident playbook.
- **G4:** Embedding update degrades retrieval for one language.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20D.4 Classical ML and recommendations
- **Learn / G1:** Training vs serving, feature pipelines, train/serve skew, model registry, batch/online ranking, cold start, feedback loops and drift.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design a recommendation service with freshness and experiment metrics.
- **G4:** Popularity bias grows after deployment; detect and mitigate.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20D.5 Multimodal and asynchronous AI
- **Learn / G1:** Image/audio/document processing, OCR, ASR/TTS, object storage, queues, content safety, latency and cost.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Design a document/audio processing pipeline with resumable jobs.
- **G4:** Repeated large upload triggers expensive reprocessing.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L20D.6 AI architecture capstone
- **Learn / G1:** Combine gateway, retrieval, agents, durable workflows, streaming, quality, cost and security.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Run case #22 or #23 as a timed 45–60 min design; produce requirements, estimates, API, data model, diagram, deep dives and failure plan.
- **G4:** Provider outage during a pending approval and document-access revocation.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP20D:** 15-minute mini interview combining the module's lessons. Use the HLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M21 · Mock interviews
- Run remaining cases from `HLD/case-studies.md` in interviewer mode, 45 min each; include at least 3 AI cases within the 10 scored mocks (AI case #20 or #21–#28).
- Mix question types from `HLD/question-bank.md` (estimation, trade-off, debugging/incident, extend-the-design, behavioral).
- Track rubric scores in progress file; repeat any case with < 3 on a dimension.
- **Done criteria for the HLD track:** 10 mocks with average ≥ 3.25/4 on every rubric dimension.
