# HLD Case Studies (Interview Mocks)

> **Tutor:** run these in interviewer mode (see `interview-framework.md`). Don't reveal the "Must cover" or
> "Twists" sections up front. Use them to probe. Score with the rubric and log in `progress-HLD.md`.
> #1-#6 = Part A level · #7-#14 = Part B level · #15-#20 = hard / senior.
> Systems marked (sys0) correspond to sys0.in labs.

---

### #1 URL Shortener: Bitly (sys0) · Easy
- **Scope:** shorten, redirect, custom alias, expiry, click analytics. 100M new URLs/month, 100:1 read:write.
- **Must cover:** ID generation (base62 counter ranges / Snowflake / hash+collision check; why random hashes collide);
  301 vs 302; cache hot links; DB choice (KV fits); analytics via async events, not on redirect path.
- **Twists:** "IDs must not be guessable" · "One link goes viral: 500k QPS" · "Delete abusive links globally in 1 min".
- **Red flags:** generating IDs with a DB auto-increment on one node without discussing scale/guessability.

### #2 Notification System · Medium
- **Scope:** email/SMS/push/in-app, user preferences, templates, scheduling. 1B notifications/day.
- **Must cover:** queue per channel, priority (OTP vs marketing), third-party provider failures + retries, dedupe/idempotency,
  rate limit per user, preferences/opt-out, tracking delivery.
- **Twists:** "OTP must arrive in 5 s even during a 50M marketing blast" · "SMS provider is down".

### #3 Rate Limiter Service · Medium
- **Scope:** per-user/API-key limits, multiple rules, 1M QPS across a fleet.
- **Must cover:** algorithm choice & bursts, Redis + atomic ops/Lua, local caching of rules, fail-open vs fail-closed, headers.
- **Twists:** "Multi-region with one global limit" · "Redis latency spikes to 50 ms".

### #4 Instagram / Twitter Feed (sys0) · Medium
- **Scope:** post, follow, home timeline, likes. 500M DAU.
- **Must cover:** fan-out on write vs read, **celebrity problem → hybrid**, timeline cache in Redis, media on S3+CDN, pagination by cursor, ranking basics.
- **Twists:** "User with 100M followers posts" · "Feed must be ranked, not chronological" · "Unfollow should hide posts immediately".

### #5 Typeahead / Search Autocomplete · Medium
- **Must cover:** trie or prefix → top-k precomputed, offline aggregation of query logs, cache at edge, update frequency, personalization (optional).
- **Twists:** "Trending term must appear within 5 minutes" · "Filter offensive suggestions".

### #6 Reddit Ranked Feed (sys0) · Medium
- **Must cover:** vote ingestion at scale (sharded counters / async aggregation), ranking with time decay, precomputed hot lists per subreddit, preventing vote manipulation.
- **Twists:** "A post gets 1M votes in 10 min" · "Show user's own vote instantly".

### #7 WhatsApp (sys0) · Medium
- **Scope:** 1:1 + group chat, ticks, offline delivery, media. 2B users.
- **Must cover:** connection servers + session registry, message store per conversation, ordering (per-chat sequence numbers),
  ack flow for ticks, offline queue + push notification, group fan-out, E2E encryption implications (server can't read).
- **Twists:** "User has 4 devices" · "Group of 1,000 members" · "Messages must be ordered even when phone was offline".

### #8 YouTube (sys0) · Medium
- **Must cover:** resumable upload to blob storage, transcoding DAG via queue workers, multiple renditions, HLS/DASH adaptive bitrate, CDN, metadata DB, view counts (approximate), recommendations (high level).
- **Twists:** "Live streaming" · "Video goes viral in one country" · "Cost of storing all renditions".

### #9 Spotify (sys0) · Medium
- **Must cover:** audio chunking & CDN, prefetch next track, offline downloads + DRM, catalog metadata, playlists, play counts for royalties (accuracy matters!).
- **Twists:** "Poor 2G network" · "Royalty counts must be exact".

### #10 Discord Online Presence (sys0) · Medium
- **Must cover:** heartbeats with TTL, presence fan-out only to interested viewers, lazy loading for large servers, estimating heartbeat QPS.
- **Twists:** "Server with 1M members" · "Mobile app backgrounded".

### #11 Dropbox / File Sync (sys0) · Medium
- **Must cover:** chunking + hashing, dedupe, upload only changed chunks, metadata service, sync notifications (long poll/WebSocket), conflict copies, versioning.
- **Twists:** "Two devices edit same file offline" · "10 GB file, flaky network".

### #12 BookMyShow (sys0) · Medium
- **Must cover:** seat map, temporary hold with TTL (Redis or DB row lock with expiry), no double booking (unique constraint / optimistic locking), payment timeout & release, surge for blockbuster openings (virtual waiting room).
- **Twists:** "Payment succeeds after hold expired" · "1M users hit at 10:00 for a cricket final".

### #13 Gmail (sys0) · Medium
- **Must cover:** SMTP ingress, spam filtering pipeline, durable storage per mailbox, search index, attachments in blob storage, labels/threads data model.
- **Twists:** "Never lose an email" · "Search 15 years of mail in < 1 s".

### #14 Distributed Job Scheduler · Medium
- **Must cover:** job store, time-bucketed polling vs delay queues, leader/partitioned schedulers, at-least-once + idempotent execution, retries, visibility.
- **Twists:** "1M jobs scheduled for exactly midnight" · "Worker dies mid-job".

### #15 Swiggy Delivery Dispatch (sys0) · Hard
- **Must cover:** rider location ingestion (~60k writes/s), geo index (geohash/H3/quadtree), matching (batching, scoring by ETA/load), order state machine, surge, failure (rider rejects).
- **Twists:** "Rain in Bangalore: 3× orders, half the riders" · "Batch two orders to one rider".

### #16 Google Maps ETA (sys0) · Hard
- **Must cover:** road graph partitioning, shortest path (Dijkstra/A*/contraction hierarchies at high level), live traffic ingestion from phones, ETA models, tile serving via CDN.
- **Twists:** "Road closure must reflect within 1 min".

### #17 Google Docs (sys0) · Hard
- **Must cover:** OT vs CRDT, central server ordering per doc, WebSocket sessions, presence/cursors, snapshots + op log, offline edits.
- **Twists:** "100 people editing one doc" · "User edits offline for 2 hours".

### #18 Razorpay Payment System (sys0) · Hard
- **Must cover:** idempotency keys end-to-end, payment state machine, double-entry ledger, talking to banks/PSPs with timeouts (unknown state!), reconciliation jobs, webhooks with retries/signatures, PCI scope.
- **Twists:** "Bank timed out: did the money move?" · "Webhook delivered 3 times" · "Refund partially failed".

### #19 DynamoDB-style Key-Value Store (sys0) · Hard
- **Must cover:** consistent hashing + vnodes, replication N, quorums R/W, sloppy quorum & hinted handoff, vector clocks/conflicts, Merkle-tree anti-entropy, gossip membership, LSM storage.
- **Twists:** "Network partition: keep accepting writes?" · "Add 10 nodes online".

### #20 LLM Chat Assistant with RAG (2026-style) · Hard
- **Scope:** chat UI with streaming answers grounded in company docs; 5M DAU.
- **Must cover:** document ingestion → chunking → embeddings → vector DB; retrieval + re-ranking; prompt assembly; streaming via SSE;
  GPU inference serving or external API, token-based rate limiting & quotas, semantic cache, conversation memory storage,
  guardrails/PII filtering, evaluation & monitoring (quality, latency, cost per query).
- **Twists:** "Cost is 3× budget" · "Docs updated hourly; answers stale" · "Tenant A must never see tenant B's docs".


## AI system design cases (integrated M20A–M20D)
All scales are hypothetical interview assumptions. Use the normal HLD rubric plus AI dimensions in the interview framework. Reveal prompt first; ask for quality, latency, token throughput, cost, safety and isolation requirements.

### #21 Multi-provider LLM gateway · Hard
- **Scope / must cover:** 1M requests/day; routing, quotas, streaming, retries and cost ledger.
- **Twists:** Provider quota drops by 80%; midstream failure.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #22 Enterprise knowledge assistant (RAG) · Hard
- **Scope / must cover:** 500 tenants; ingestion, hybrid search, ACLs, citations and evaluation.
- **Twists:** Revoked document remains cached.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #23 Customer support agent · Hard
- **Scope / must cover:** Tools, durable state, approvals, idempotency and audit.
- **Twists:** Crash after refund; malicious tool response.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #24 AI coding assistant · Hard
- **Scope / must cover:** Repository context, permissions, streaming, sandbox boundaries.
- **Twists:** Untrusted repository instructs agent to expose credentials.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #25 AI document processing · Hard
- **Scope / must cover:** Upload, OCR, structured extraction, jobs, dedupe and retention.
- **Twists:** Poisoned document and concurrent deletion.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #26 Product recommendation service · Hard
- **Scope / must cover:** Features, ranking, model registry, cold start, experiments.
- **Twists:** Feedback loop amplifies popularity bias.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #27 AI voice assistant · Hard
- **Scope / must cover:** Streaming ASR/TTS, turn-taking, interruption, privacy and latency.
- **Twists:** User interrupts while a tool is running.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.

### #28 Self-hosted inference service · Hard
- **Scope / must cover:** GPU capacity, batching, KV cache, quantization, autoscaling and benchmarks.
- **Twists:** Long prompts saturate replicas; isolate workloads.
- **Gate:** API, data model, architecture, estimates, alternatives, failure modes, evaluation and operational metrics.
