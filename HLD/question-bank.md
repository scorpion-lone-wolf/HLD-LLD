# HLD Interview Question Bank (by question type)

> **Tutor:** draw from here for reviews (§4 of protocol) and mocks. Tag each asked question in the progress
> file's session log so you don't repeat the same one within 2 weeks.

## A. Conceptual (quick-fire, 1-2 min answers)
1. What's the difference between horizontal and vertical scaling?
2. What does a load balancer do? L4 vs L7?
3. Explain CAP. Why is "CA" not a real choice in a distributed system? What does PACELC add?
4. What is consistent hashing and why use virtual nodes?
5. Cache-aside vs write-through vs write-back.
6. What is replication lag? How do you give read-your-writes?
7. Sharding vs partitioning vs replication.
8. What's an idempotency key?
9. At-least-once vs exactly-once delivery.
10. What's a CDN and when doesn't it help?
11. SQL vs NoSQL: how do you choose?
12. What's a message queue vs a pub/sub log (Kafka)?
13. What is a circuit breaker?
14. SLI vs SLO vs SLA.
15. Strong vs eventual consistency, with an example product feature for each.
16. What is a Bloom filter used for in system design?
17. What is the transactional outbox pattern?
18. Saga vs 2PC.
19. Event sourcing vs CQRS.
20. Long polling vs SSE vs WebSocket.

## B. Trade-off ("which would you choose and why?")
1. Fan-out on write vs fan-out on read for a feed.
2. Redis vs Memcached.
3. Postgres vs Cassandra for chat messages.
4. Kafka vs RabbitMQ/SQS for order events.
5. Sync REST calls vs async events between Order and Inventory.
6. Strong consistency for inventory during a flash sale: worth the latency?
7. JWT vs server-side sessions.
8. Monolith vs microservices for a 10-person startup.
9. Active-active vs active-passive multi-region.
10. Precompute vs compute-on-read for leaderboards.
11. Exact vs approximate counting for views/likes.
12. Self-hosted LLM vs API provider for a high-volume feature.

## C. Estimation
1. Storage for 5 years of WhatsApp text messages.
2. QPS of Google search (state assumptions).
3. How many servers to handle 1M concurrent WebSocket connections?
4. Bandwidth for YouTube in India at peak evening hours.
5. Memory needed to cache the top 20% of product pages for a 100M-product catalog.
6. Heartbeat QPS for 100M online users at 30-s intervals.

## D. Debugging / incident ("production is on fire")
1. p99 latency jumped from 200 ms to 2 s after a deploy; p50 unchanged. Where do you look?
2. DB CPU at 100% every day at 2 AM.
3. Users see other users' data in cache. Root causes?
4. Kafka consumer lag keeps growing.
5. After a region failover, some orders are duplicated.
6. Memory on WebSocket servers grows until OOM every ~3 days.
7. A retry storm took down a downstream service.
8. Error rate spikes only for users in one country.

## E. Extend-the-design ("now add…")
1. Add "edit message" and "delete for everyone" to chat.
2. Add multi-currency to a payment system.
3. Add GDPR "delete my data" to a social network.
4. Add a recommendations section to a video platform.
5. Add an AI-generated summary to each long thread, cost-capped.
6. Make a single-region system multi-region.

## F. Classic full design prompts
See `case-studies.md` (#1-#20). Additional prompts for variety: web crawler, Ticketmaster, Uber, Yelp/nearby,
stock exchange order matching, Google Drive, Zoom, ad click aggregator, metrics/monitoring system (Datadog),
distributed cache, unique ID generator, leaderboard for a game, hotel booking, news feed aggregator,
API gateway, feature flag service, online judge (LeetCode).

## G. Real-work / behavioral (system design flavour)
1. Tell me about a system you designed. What would you change now?
2. A design decision you got wrong. How did you find out and fix it?
3. How do you write and review a design doc?
4. How did you migrate a large system with zero downtime?
5. Describe an incident you handled; what changed afterwards?
6. How do you decide build vs buy?
7. How do you push back on a requirement that's too expensive?


## H. AI system design
- Compare RAG, long context and fine-tuning; how do you evaluate each?
- Estimate token throughput, concurrent streams, GPU/hosted cost and TTFT for a workload.
- Explain prefill vs decode, KV cache and batching trade-offs.
- How do ACLs and deletion propagate through vector indexes and caches?
- When is a deterministic workflow preferable to an agent? When is MCP useful?
- How do you recover a tool action with an unknown external outcome?
- Design prompt/model/index rollout with evaluation thresholds and rollback.
- Threat-model indirect prompt injection, data leaks and tool abuse.
