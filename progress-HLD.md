# progress-HLD.md: HLD Progress Tracker
> **LLM tutor:** read this first every session (see `TUTOR_PROTOCOL.md`). Update it after every gate and at the end of every session.
> If you can't write files, print the whole updated file in one code block for the learner to save.
## Legend
`⬜ not started` · `🟡 in progress (step n/m)` · `✅ passed` · `⚡ fast-tracked (8/8 on first try)` · `🔁 needs retry` · `⏭️ skipped-by-learner (still in review queue)`
Gate score format: `G1/G2/G3/G4 = total` e.g. `2/2/1/2 = 7`. Pass = every level ≥1 and total ≥6.

## LEARNER PROFILE
| Field | Value |
|---|---|
| Name | |
| Role & years of experience | |
| Target level (SDE-1 / SDE-2 / Senior / Staff) | |
| Primary language (TS / Python) | |
| Target companies / round types | |
| Interview date | |
| Hours per week | |
| Diagnostic results (first session) | |

## CURRENT POINTER
- **Module:** M01 · What is system design?
- **Lesson:** L1.1 What system design means (HLD vs LLD)
- **Step:** 1 (not started)
- **Next action:** run onboarding (TUTOR_PROTOCOL §6), then start L1.1 What system design means (HLD vs LLD)

## REVIEW QUEUE (spaced repetition: +1d, +3d, +7d, +21d)
| Lesson | Topic | Next review date | Interval stage (1-4) | Last result |
|---|---|---|---|---|
| | | | | |

## WEAK AREAS (specific, actionable)
| Since | Lesson | What exactly is shaky | Plan |
|---|---|---|---|
| | | | |

## OVERALL
- Items completed: **0 / 128**
- Current module: M01 · What is system design?
- Streak (sessions): 0

## LESSONS

### M01 · What is system design?
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L1.1 | What system design means (HLD vs LLD) | ⬜ | | | | |
| L1.2 | The design process | ⬜ | | | | |
| L1.3 | Functional vs non-functional requirements | ⬜ | | | | |
| L1.4 | Everything is a trade-off | ⬜ | | | | |
| L1.5 | Capacity estimation | ⬜ | | | | |
| L1.6 | Lab: capacity of a food delivery app | ⬜ | | | | |
| L1.7 | Lab: find what the founder needs | ⬜ | | | | |
| CP1 | Checkpoint: ride-hailing requirements + estimates | ⬜ | | | | |

### M02 · Simple system (client→server→DB)
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L2.1 | Life of a request | ⬜ | | | | |
| L2.2 | API design (REST/gRPC/GraphQL) | ⬜ | | | | |
| L2.3 | Data modelling: SQL vs NoSQL | ⬜ | | | | |
| L2.4 | Indexes & query performance | ⬜ | | | | |
| L2.5 | Build: single-server URL shortener | ⬜ | | | | |
| L2.6 | Lab: Udemy-like database | ⬜ | | | | |
| CP2 | Checkpoint: simple Twitter API + schema | ⬜ | | | | |

### M03 · Caching
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L3.1 | Why and where to cache | ⬜ | | | | |
| L3.2 | Cache patterns | ⬜ | | | | |
| L3.3 | Eviction policies | ⬜ | | | | |
| L3.4 | Invalidation, stampede, penetration, hot keys | ⬜ | | | | |
| L3.5 | CDN | ⬜ | | | | |
| CP3 | Checkpoint: add caching to Twitter design | ⬜ | | | | |

### M04 · When one server isn't enough
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L4.1 | Vertical vs horizontal | ⬜ | | | | |
| L4.2 | Stateless services & sessions | ⬜ | | | | |
| L4.3 | Load balancers | ⬜ | | | | |
| L4.4 | Autoscaling & deploys | ⬜ | | | | |
| L4.5 | Problems on the second server | ⬜ | | | | |
| CP4 | Checkpoint: URL shortener at 50k QPS | ⬜ | | | | |

### M05 · When one database isn't enough
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L5.1 | Read replicas | ⬜ | | | | |
| L5.2 | Replication lag & read-your-writes | ⬜ | | | | |
| L5.3 | Failover | ⬜ | | | | |
| L5.4 | Backups & recovery | ⬜ | | | | |
| L5.5 | Connection pooling | ⬜ | | | | |
| CP5 | Checkpoint: e-commerce data tier | ⬜ | | | | |

### M06 · Live updates
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L6.1 | Polling / long polling / SSE / WebSockets | ⬜ | | | | |
| L6.2 | Real-time across many servers | ⬜ | | | | |
| L6.3 | Presence | ⬜ | | | | |
| CP6 | Checkpoint: live order tracking | ⬜ | | | | |

### M07 · Background jobs
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L7.1 | Queues & workers | ⬜ | | | | |
| L7.2 | At-least-once & idempotency | ⬜ | | | | |
| L7.3 | Retries, backoff, DLQ | ⬜ | | | | |
| L7.4 | Scheduled jobs at scale | ⬜ | | | | |
| CP7 | Checkpoint: image processing pipeline | ⬜ | | | | |

### M08 · Rate limiting
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L8.1 | Why and where | ⬜ | | | | |
| L8.2 | Algorithms (build in TS + Py) | ⬜ | | | | |
| L8.3 | Distributed rate limiting | ⬜ | | | | |
| CP8 | Checkpoint: rate limiter service | ⬜ | | | | |

### M09 · Growing big
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L9.1 | Archiving & hot/cold data | ⬜ | | | | |
| L9.2 | Partitioning / sharding basics | ⬜ | | | | |
| L9.3 | Consistent hashing | ⬜ | | | | |
| L9.4 | Search | ⬜ | | | | |
| L9.5 | Blob / object storage | ⬜ | | | | |
| CP9 | Checkpoint: scale the Udemy DB | ⬜ | | | | |

### M10 · Putting it together
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L10.1 | Interview framework end-to-end | ⬜ | | | | |
| L10.2 | Lab: design Bitly | ⬜ | | | | |
| L10.3 | Lab: Instagram feed | ⬜ | | | | |
| CP10 | PART A EXAM: random case #1-#6, 45 min | ⬜ | | | | |

### M11 · Microservices
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L11.1 | Boundaries | ⬜ | | | | |
| L11.2 | Sync vs async, gateway, discovery | ⬜ | | | | |
| L11.3 | Observability | ⬜ | | | | |
| CP11 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M12 · Problems in distributed systems
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L12.1 | Timeouts, retries, circuit breakers | ⬜ | | | | |
| L12.2 | Time and ordering | ⬜ | | | | |
| L12.3 | Distributed counters & IDs | ⬜ | | | | |
| L12.4 | Distributed locks & fencing | ⬜ | | | | |
| CP12 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M13 · Replication in depth
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L13.1 | Leader models & quorums | ⬜ | | | | |
| L13.2 | Leader election & consensus | ⬜ | | | | |
| L13.3 | Consistency models, CAP, PACELC | ⬜ | | | | |
| L13.4 | Conflict resolution (LWW, CRDT, OT) | ⬜ | | | | |
| CP13 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M14 · Partitioning in depth
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L14.1 | Hot spots & skew | ⬜ | | | | |
| L14.2 | Secondary indexes | ⬜ | | | | |
| L14.3 | Rebalancing | ⬜ | | | | |
| CP14 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M15 · Messaging: Kafka & pub/sub
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L15.1 | Pub/sub vs queues; Kafka model | ⬜ | | | | |
| L15.2 | Ordering & delivery guarantees | ⬜ | | | | |
| L15.3 | Fan-out, outbox, CDC | ⬜ | | | | |
| CP15 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M16 · Transactions across services
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L16.1 | 2PC and its problems | ⬜ | | | | |
| L16.2 | Sagas | ⬜ | | | | |
| L16.3 | Idempotency & reconciliation | ⬜ | | | | |
| CP16 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M17 · Events and streams
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L17.1 | Event sourcing | ⬜ | | | | |
| L17.2 | CQRS | ⬜ | | | | |
| L17.3 | Stream vs batch | ⬜ | | | | |
| CP17 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M18 · Availability & going global
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L18.1 | SLI/SLO/SLA, nines | ⬜ | | | | |
| L18.2 | Redundancy & degradation | ⬜ | | | | |
| L18.3 | Multi-region | ⬜ | | | | |
| L18.4 | DR & chaos | ⬜ | | | | |
| CP18 | PART B EXAM: random case #7-#14, 45 min | ⬜ | | | | |

### M19 · Classic algorithms in action
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L19.1 | Bloom filters | ⬜ | | | | |
| L19.2 | HyperLogLog & Count-Min Sketch | ⬜ | | | | |
| L19.3 | Geohash / quadtree / S2 | ⬜ | | | | |
| L19.4 | Merkle trees & gossip | ⬜ | | | | |
| L19.5 | LSM vs B-tree | ⬜ | | | | |
| L19.6 | Top-K & leaderboards | ⬜ | | | | |
| L19.7 | Delta sync & chunking | ⬜ | | | | |
| CP19 | Checkpoint (15-min mini interview) | ⬜ | | | | |

### M20 · Real-world engineering
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L20.1 | AuthN/AuthZ | ⬜ | | | | |
| L20.2 | Security in design | ⬜ | | | | |
| L20.3 | Cost-aware design | ⬜ | | | | |
| L20.4 | Design docs / RFC / ADR | ⬜ | | | | |
| L20.5 | Operating it: on-call, migrations | ⬜ | | | | |
| L20.6 | AI/LLM systems | ⬜ | | | | |
| CP20 | Checkpoint: case #20 LLM chat with RAG | ⬜ | | | | |


### M20A · AI foundations and inference
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L20A.1 | Models, tokens and inference | ⬜ | | | | |
| L20A.2 | AI requirements and capacity | ⬜ | | | | |
| L20A.3 | LLM gateway and serving | ⬜ | | | | |
| L20A.4 | Streaming, caching and economics | ⬜ | | | | |
| CP20A | Checkpoint | ⬜ | | | | |

### M20B · RAG, embeddings and knowledge systems
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L20B.1 | Document ingestion and indexing | ⬜ | | | | |
| L20B.2 | Vector, keyword and hybrid retrieval | ⬜ | | | | |
| L20B.3 | RAG orchestration and citations | ⬜ | | | | |
| L20B.4 | RAG at scale and security | ⬜ | | | | |
| CP20B | Checkpoint | ⬜ | | | | |

### M20C · Agents, tools and durable workflows
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L20C.1 | Tool calling and structured workflows | ⬜ | | | | |
| L20C.2 | Durable execution and memory | ⬜ | | | | |
| L20C.3 | MCP and multi-agent architecture | ⬜ | | | | |
| L20C.4 | Approvals and audit | ⬜ | | | | |
| CP20C | Checkpoint | ⬜ | | | | |

### M20D · AI production engineering and applied ML
| ID | Lesson | Status | Date | Gate score | Lang | Notes |
|---|---|---|---|---|---|---|
| L20D.1 | Evaluation and observability | ⬜ | | | | |
| L20D.2 | AI security and privacy | ⬜ | | | | |
| L20D.3 | Rollouts, incidents and lifecycle | ⬜ | | | | |
| L20D.4 | Classical ML and recommendations | ⬜ | | | | |
| L20D.5 | Multimodal and asynchronous AI | ⬜ | | | | |
| L20D.6 | AI architecture capstone | ⬜ | | | | |
| CP20D | Checkpoint | ⬜ | | | | |

## MOCK INTERVIEWS (M21)
Target: 10 mocks (at least 3 AI cases), avg ≥ 3.25/4 on every dimension (rubric: `HLD/interview-framework.md`).
| # | Date | Case study | Req | Est | HLD | Deep dive | Trade-offs | Comms | Avg | Notes / redo? |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | |

## SESSION LOG (append one row per session; newest at bottom)
| # | Date | Minutes | Covered | Gate results | Questions asked (IDs) | Next step |
|---|---|---|---|---|---|---|
| | | | | | | |
