# LLD — Low-Level Design Curriculum (Interactive, TypeScript + Python)

> **For the LLM tutor:** follow `TUTOR_PROTOCOL.md`. Teach in order, one step at a time, run every Gate.
> Track in `progress-LLD.md`. Support files: `LLD/interview-framework.md`, `LLD/patterns-ts-py.md`,
> `LLD/problems.md`, `LLD/question-bank.md`.
>
> **Interview context:** "LLD", "OOD" and "machine coding" are variants of the same skill: design the classes inside
> one system. Formats: (a) **OOD discussion** (45-60 min, class diagram + key code), (b) **machine coding**
> (90-120 min, working, extensible, runnable code; common at Indian product companies like Flipkart,
> Swiggy, Razorpay, Udaan, Cleartrip), (c) **feature + DB design** round. This curriculum prepares all three.
>
> **Language rule:** every code exercise is written in the learner's **primary** language, then the core is
> **ported to the other** (TS ⇄ Python), and the tutor highlights idiom differences.

**Setup (first coding lesson):**
- TS: Node 20+, `npm i -D typescript tsx vitest @types/node`, `tsconfig` with `"strict": true`.
- Python: 3.11+, `pip install pytest mypy`, use type hints + `dataclasses` + `abc`/`typing.Protocol`, run `mypy --strict` on exercises.

### Pattern-lesson gate template (used in M05-M07 unless a lesson overrides)
- **G1** Intent in one sentence + the problem it solves.
- **G2** When *not* to use it / how it differs from its look-alike pattern.
- **G3** Implement a small example in primary language → port to the other language → name 1 idiom difference.
- **G4** Spot it: tutor describes a messy piece of code or a requirement change; learner refactors / applies the pattern and handles a twist.

---

## M01 · OOP foundations in TypeScript & Python
### L1.1 Classes, objects, encapsulation
- **Learn:** state + behaviour; TS `private`/`#private`/`readonly`/getters; Python `_convention`, `__mangling`, `@property`;
  invariants guarded by methods (e.g. `BankAccount.withdraw` can't go negative).
- **Gate:** G1 What is encapsulation *for*? · G2 TS `private` vs `#field` vs Python `_x`: real protection? · G3 Write
  `BankAccount` in both languages with an invariant + tests. · G4 "Another dev sets `account.balance = -500` directly. Prevent it in both languages."

### L1.2 Inheritance, abstract classes, polymorphism
- **Learn:** `abstract class` (TS) vs `ABC` + `@abstractmethod` (Py); method overriding; dynamic dispatch; `super()`.
- **Gate:** G3 `Shape` hierarchy with `area()`; polymorphic list sum. · G4 "Add `Square` extends `Rectangle`, set width…": spot the LSP trap (preview of M03).

### L1.3 Interfaces and protocols
- **Learn:** TS `interface` + structural typing; Python `Protocol` (structural) vs `ABC` (nominal); program to interfaces.
- **Gate:** G2 When `Protocol` over `ABC` in Python? · G3 `PaymentGateway` interface + 2 implementations in both languages. · G4 "Swap Stripe for Razorpay without touching checkout code."

### L1.4 Composition over inheritance
- **Learn:** has-a vs is-a; deep hierarchies explode (`FlyingSwimmingRobotDuck`); delegate to components.
- **Gate:** G3 Refactor an inheritance mess (tutor provides) into composition. · G4 "Add 'can glide' behaviour to 3 unrelated classes."

### L1.5 Types that help design: enums, generics, immutability, value objects
- **Learn:** TS `enum` vs union literals, generics `Repository<T>`; Python `Enum`, `TypeVar`/`Generic`, `@dataclass(frozen=True)`;
  value objects (`Money`, `Email`) vs entities (have identity).
- **Gate:** G2 Why `Money` should be a value object, not a `number`/`float`. · G3 generic `InMemoryRepository<T>` in both langs.

### L1.6 Errors and exceptions as part of the design
- **Learn:** custom error hierarchies, domain errors vs infra errors, `Result` types (TS discriminated unions) vs exceptions.
- **Gate:** G3 `InsufficientFundsError` hierarchy; caller handles it. · G4 "Where should a 'seat already booked' error be raised and caught?"

**🧪 M01 Checkpoint:** design + code a `Library` (books, members, borrow/return, fines) in 30 min, primary language.

---

## M02 · UML & modelling
### L2.1 Class diagrams (just enough UML)
- **Learn:** class box, visibility (+ - #), multiplicity, interfaces. Mermaid `classDiagram` syntax to draw in markdown.
### L2.2 Relationships
- **Learn:** association, aggregation (weak has-a), composition (strong, lifecycle-bound), dependency (uses), inheritance, realization.
- **Gate:** G1 aggregation vs composition with examples. · G3 Draw Library from M01 in Mermaid with correct relationship types.
### L2.3 Sequence diagrams
- **Gate:** G3 Sequence diagram for "user books a movie seat" (User → BookingService → SeatLock → Payment).
### L2.4 State diagrams
- **Gate:** G3 State diagram for an order (CREATED → PAID → SHIPPED → DELIVERED / CANCELLED / REFUNDED) with guards.
### L2.5 From requirements to classes
- **Learn:** nouns → candidate classes, verbs → methods; actors & use cases; remove "manager/helper" blobs; assign responsibilities (GRASP: information expert, creator, low coupling, high cohesion).
- **Gate:** G3 Given a 10-line spec for a parking lot, produce entities + responsibilities. · G4 "Your `ParkingLotManager` has 25 methods. Fix it."

**🧪 M02 Checkpoint:** class + sequence diagram for an ATM (no code).

---

## M03 · SOLID (one lesson per principle)
Each lesson: **Learn** (definition + smell that violates it) → **Build** (refactor a bad snippet the tutor supplies,
in primary language, then port) → **Gate** G1-G4.
- **L3.1 S: Single Responsibility.** Smell: `Invoice` that calculates, prints, and saves. G4: "Where does emailing the invoice go?"
- **L3.2 O: Open/Closed.** Smell: `if (type === 'CAR') … else if …` price calculator. G4: "Add EV charging pricing without editing existing classes."
- **L3.3 L: Liskov Substitution.** Smell: `Square extends Rectangle`, `Penguin.fly()` throws. G4: "Read-only collection extends mutable list?"
- **L3.4 I: Interface Segregation.** Smell: fat `Machine { print, scan, fax }`. G4: "Old printer implements fax by throwing. Fix."
- **L3.5 D: Dependency Inversion.** Smell: `OrderService` does `new MySQLRepo()`. Build: constructor injection in TS & Python; test with a fake. G4: "Make OrderService unit-testable without a DB."

**🧪 M03 Checkpoint:** tutor gives a 60-line "god class" (notification sender). Learner lists every SOLID violation and refactors.

---

## M04 · Other design principles
- **L4.1 DRY, KISS, YAGNI**: and when DRY is wrong (accidental duplication vs real duplication).
- **L4.2 Coupling & cohesion; Law of Demeter; Tell-don't-ask**: `order.getCustomer().getAddress().getCity()` smell.
- **L4.3 Dependency injection & IoC**: manual DI, composition root, why frameworks (NestJS, FastAPI `Depends`) exist.
- **L4.4 Domain modelling basics (DDD-lite)**: entity, value object, aggregate, repository, domain service vs application service.
- **Gate (each):** G1 define · G2 counter-example where blindly applying it hurts · G3 small refactor · G4 interview twist.

---

## M05 · Creational patterns
Use pattern gate template. Reference code in `LLD/patterns-ts-py.md` (tutor reveals **after** learner attempts).
- **L5.1 Singleton**: thread-safety, why it's often an anti-pattern (global state, testability); Python module-level instance; TS module export. G4: "Logger singleton breaks tests. Fix with DI."
- **L5.2 Factory (simple factory & factory method)**: G4: "Create `Vehicle` by type from a config file; add `Truck` without editing the factory" (registry).
- **L5.3 Abstract Factory**: families of objects (UI themes, payment-provider families per country).
- **L5.4 Builder**: complex objects, fluent API, validation at `build()`; vs Python keyword args/dataclass defaults. G4: "HTTP request builder with optional headers, retries, timeout."
- **L5.5 Prototype**: cloning, deep vs shallow copy (`structuredClone`, `copy.deepcopy`).

## M06 · Structural patterns
- **L6.1 Adapter**: wrap third-party SDKs (legacy SMS provider → `Notifier`).
- **L6.2 Decorator**: add behaviour by wrapping (pizza toppings, logging/caching repository). Contrast with Python `@decorator` functions and TS decorators.
- **L6.3 Facade**: simplify a subsystem (`OrderFacade.placeOrder()` hides inventory, payment, shipping).
- **L6.4 Proxy**: lazy loading, access control, caching proxy, remote proxy.
- **L6.5 Composite**: tree structures (file system, org chart, menu with sub-menus).
- **L6.6 Bridge & Flyweight** (lighter): abstraction vs implementation axes; sharing intrinsic state (chess pieces, text glyphs).
- **Gate extra:** G2 for L6.2 & L6.4: Decorator vs Proxy vs Adapter. All three wrap; what differs?

## M07 · Behavioral patterns (most asked in interviews)
- **L7.1 Strategy**: pricing, split types in Splitwise, parking spot allocation, payment method. ★ most used
- **L7.2 Observer**: notifications on state change, event bus; memory leaks from forgotten subscribers. ★
- **L7.3 State**: vending machine, elevator, order lifecycle; replace `switch(state)` with state classes. ★
- **L7.4 Command**: undo/redo (text editor), job queue, remote control.
- **L7.5 Chain of Responsibility**: middleware, approval workflows, ATM cash dispenser (2000 → 500 → 100 notes). ★
- **L7.6 Template Method**: fixed algorithm skeleton, varying steps (data importer CSV/JSON).
- **L7.7 Iterator**: custom collections; TS `[Symbol.iterator]`, Python `__iter__`/generators.
- **L7.8 Mediator**: chat room, air-traffic control; reduce many-to-many coupling.
- **L7.9 Memento**: snapshots for undo, game save.
- **L7.10 Visitor** (lighter): operations over a fixed object structure (AST, tax calc over cart items).
- **L7.11 Null Object & Specification** (bonus): remove null checks; composable business rules.
- **Gate extra:** G2 for L7.1/L7.3: Strategy vs State (who decides the switch?).

**🧪 M05-M07 Checkpoint:** "Pattern-spotting drill": tutor gives 10 short requirements; learner names the pattern
and sketches the classes in < 2 min each; then implements 2 of them fully in the non-primary language.

---

## M08 · Concurrency (critical for machine-coding & senior LLD)
### L8.1 Concurrency models of your languages
- **Learn:** Node: single-threaded event loop, async/await, microtasks, `worker_threads`, why `await` points still create races.
  Python: GIL, `threading` (I/O-bound), `multiprocessing` (CPU-bound), `asyncio`; note free-threaded CPython builds exist in 3.13+.
- **Gate:** G2 Can a Node app have race conditions? Give an example. · G4 "CPU-heavy image resize blocks the Node API. Fix."

### L8.2 Race conditions, locks, atomicity
- **Learn:** check-then-act, read-modify-write; Python `threading.Lock`, `RLock`, `asyncio.Lock`; Node: async mutex (e.g. `async-mutex`), `Atomics` with SharedArrayBuffer.
- **Build:** reproduce a lost-update bug on a counter with threads (Py) and with interleaved `await`s (TS), then fix.
- **Gate:** G3 working bug + fix in both. · G4 "Two users book the last seat at once."

### L8.3 Producer-consumer, bounded queues, backpressure
- **Build:** bounded blocking queue (Python `threading.Condition`) and async queue (TS).
- **Gate:** G4 "Producers are 10× faster than consumers."

### L8.4 Deadlocks, read-write locks, thread-safe singletons
- **Gate:** G1 4 conditions for deadlock. · G4 "Transfer money between accounts A→B and B→A concurrently." (lock ordering)

### L8.5 Concurrency in the database
- **Learn:** pessimistic (`SELECT … FOR UPDATE`) vs optimistic (version column, compare-and-set); isolation levels; unique constraints as a lock.
- **Gate:** G4 "Inventory of 1 item, 1,000 concurrent buyers." Choose and justify.

### L8.6 Build: thread-safe LRU cache + thread-safe rate limiter
- **Do:** LRU with hashmap + doubly linked list (O(1)), then make it thread-safe; token-bucket limiter per user. Primary language first, then port.
- **Gate:** tests pass under concurrent load; learner explains lock granularity choice.

---

## M09 · Data modelling & API at the LLD level
- **L9.1 From classes to tables**: ORM mapping (TypeORM/Prisma/Drizzle, SQLAlchemy), relationships, when not to map 1:1.
- **L9.2 Normalisation, indexes, constraints**: unique/foreign keys enforce invariants.
- **L9.3 API contracts, DTOs, validation**: zod / Pydantic; never expose entities directly; error shape.
- **L9.4 Lab: Udemy-like DB (sys0 lab)**: classes + schema + 3 key endpoints with DTOs.
- **Gate (each):** G3 deliverable; G4 twist e.g. "Course price changes; past invoices must keep the old price."

---

## M10 · Machine-coding craft
- **L10.1 The round**: read `LLD/interview-framework.md`: requirement clarification, time plan, what evaluators check
  (working code, modularity, extensibility, naming, tests, edge cases).
- **L10.2 Project skeleton**: `models/ services/ repositories/ strategies/ exceptions/ main.(ts|py)`; in-memory repos behind interfaces.
- **L10.3 Driver & demo**: a `main` that runs a scenario end-to-end; CLI command parser for "input commands" style problems.
- **L10.4 Testing fast**: vitest / pytest, testing behaviour not implementation, fakes vs mocks.
- **L10.5 Extensibility drills**: "now add X" in 10 min without breaking tests.
- **L10.6 Code review checklist**: tutor reviews learner code against it (naming, SRP, magic numbers, error handling, concurrency, tests).
- **Gate:** G3 build a skeleton for Snake & Ladder in 15 min in both languages; G4 extension twist within 10 min.

---

## M11 · Problem ladder (machine coding & OOD)
Work through `LLD/problems.md` **in tier order**. Each problem = one lesson with ID `P<n>`.
For each problem the tutor runs: clarify (learner asks) → entities & diagram → key patterns → code (timed) →
run/tests → **extension twist** → review → port core to other language.
- **Tier 1 (warm-up):** P1 Tic-Tac-Toe, P2 Snake & Ladder, P3 LRU Cache, P4 Library Management, P5 Stack Overflow-lite (votes).
- **Tier 2 (most asked):** P6 Parking Lot, P7 Vending Machine, P8 Splitwise, P9 Elevator, P10 ATM, P11 Logger/Logging framework.
- **Tier 3 (frequent at product companies):** P12 BookMyShow, P13 Rate Limiter, P14 Food delivery (Swiggy) order flow,
  P15 Ride sharing (Uber) matching, P16 Hotel booking, P17 Car rental, P18 Notification service, P19 Chess.
- **Tier 4 (advanced / concurrency-heavy):** P20 In-memory key-value store with TTL & transactions, P21 Pub/Sub message queue,
  P22 Task scheduler, P23 Cricbuzz-lite live scores, P24 Payment wallet with ledger, P25 Text editor with undo/redo.
- **Gate per problem:** functional (runs), design (patterns used appropriately, SOLID), extensibility (twist done in ≤ 15 min),
  concurrency (if relevant), communication. Score 1-4 each using `LLD/interview-framework.md` rubric; pass = all ≥ 3.

---

## M12 · LLD at work
- **L12.1 Refactoring legacy code**: code smells → patterns, characterization tests first, small safe steps.
- **L12.2 Designing for testability & observability in code**: DI, pure functions, structured logging, metrics hooks.
- **L12.3 Feature flags, config, and versioned APIs in code.**
- **L12.4 Writing the LLD section of a design doc** (class diagram, sequence diagram, schema, API, failure handling).
- **L12.5 Giving and receiving code review** on design.
- **Gate (each):** G3 real artefact (e.g. learner refactors a snippet from their own job, anonymised) + G4 discussion.


---

# AI SYSTEM DESIGN — integrated advanced modules

These modules extend the preceding foundations and are taught before final mocks. Use existing track, pointer, gate and review queue; module IDs with letters preserve all existing IDs. Use TypeScript or Python as primary; core ports to the other language are optional for these AI modules only. Prefer fake providers/tools and synthetic data; live paid requests or external writes require explicit authorization. Never commit credentials. Verify current SDK behavior using official docs when implementing.

## M12A · AI application contracts and streaming

### L12A.1 Typed model adapters
- **Learn / G1:** ModelClient request/response, capabilities, usage and typed errors; Adapter and dependency injection.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement fake clients and two interchangeable adapters; test capability mismatch.
- **G4:** New provider uses a different streaming protocol.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12A.2 Prompt registry and structured output
- **Learn / G1:** Versioned prompt templates, roles, Zod/Pydantic schemas, validation, bounded repair and typed failures.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Build structured extractor with invalid-output tests.
- **G4:** Model emits malformed JSON or extra fields.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12A.3 Streaming lifecycle
- **Learn / G1:** Async iterators/generators, SSE events, AbortSignal/deadlines, bounded buffers and cleanup.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement fake streaming endpoint; test disconnect, slow consumer and partial failure.
- **G4:** Client aborts mid-token; verify upstream cleanup.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP12A:** 15-minute mini interview combining the module's lessons. Use the LLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M12B · RAG components and persistence

### L12B.1 Ingestion pipeline
- **Learn / G1:** Document, Chunk, Embedding, Job; repository interfaces, chunking strategy, hashing, retries and versioned visibility.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Build idempotent ingestion with fake embeddings and repository; test updates/deletes.
- **G4:** Duplicate job and delete arrive out of order.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12B.2 Retriever abstractions
- **Learn / G1:** Retriever, VectorStore, KeywordSearch, Reranker, ACL filter; Strategy/Composite; deterministic ranking.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Build hybrid retrieval with tenant-aware filtering; test empty results and unauthorized docs.
- **G4:** Replace vector store without changing the application service.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12B.3 Context and citations
- **Learn / G1:** Token budget interface, context selection, source IDs, dedupe, provenance and abstention.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement context assembly and citation verification using fake tokenizer.
- **G4:** Model cites an unseen chunk; reject it.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP12B:** 15-minute mini interview combining the module's lessons. Use the LLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M12C · Tools, agents and resilient code

### L12C.1 Typed tool registry and MCP adapter
- **Learn / G1:** ToolDefinition, validation, permission checks, read/write separation, deadlines and protocol boundaries.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement search and simulated write tools; test invalid arguments and authorization.
- **G4:** Tool response contains malicious instructions.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12C.2 Workflow executor and durable runs
- **Learn / G1:** State machine, bounded steps, budgets, cancellation, checkpoint repository, optimistic locking and crash recovery.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement resumable run with simulated crashes and action IDs.
- **G4:** External call succeeds but response is lost; reconcile instead of blind retry.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12C.3 Human approval and memory
- **Learn / G1:** Action-bound approval with expiry, authorization at execution, scoped memory, retention and audit.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement approval and revocation plus tenant-scoped memory.
- **G4:** Stale approval or cross-tenant lookup must fail closed.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12C.4 Model routing and fallback
- **Learn / G1:** Strategy, provider health, deadline, retry budget, circuit breaker and typed partial failure.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement router with fake clocks and clients; test quota, timeout and fallback.
- **G4:** Primary fails after output starts; no transparent replay.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12C.5 Token quotas and caching
- **Learn / G1:** Atomic reserve/settle/release, scoped cache keys, TTL, versioning and concurrency.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Build quota ledger and exact cache; test simultaneous requests and invalidation.
- **G4:** Two requests compete for the last available budget.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12C.6 Batch and worker design
- **Learn / G1:** Bounded concurrency, job retries, DLQ, per-item results, backpressure, graceful shutdown.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Implement embedding worker with fake queue; test shutdown and partial batch failure.
- **G4:** Worker crashes after processing part of batch.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP12C:** 15-minute mini interview combining the module's lessons. Use the LLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M12D · AI testing, security and machine coding

### L12D.1 Evaluation harness
- **Learn / G1:** Versioned datasets, evaluator interface, deterministic fakes, regression reports, human review and bounded live tests.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Build eval CLI comparing two prompt/model versions with a fixed dataset.
- **G4:** Judge scores fluctuate; distinguish uncertainty from regression.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12D.2 Policy enforcement and observability
- **Learn / G1:** Auth middleware, schemas, redaction, tool allowlists, audit, trace IDs, TTFT, usage, contract tests; prompt injection is not solved by sanitization alone.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Instrument fake RAG flow and assert privacy-safe logs, deny unauthorized tool calls and detect provider schema changes.
- **G4:** Untrusted content requests secrets; policy denies without exposing them.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12D.3 AI gateway machine coding
- **Learn / G1:** Provider adapters, streaming, budgets, fallback and observability.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Timed P26; runnable demo and tests.
- **G4:** Add per-tenant routing and handle midstream failure.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12D.4 RAG service machine coding
- **Learn / G1:** Ingestion, tenant-aware search, context assembly, citations and abstention.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Timed P27; runnable demo and tests.
- **G4:** Add keyword retrieval without rewriting orchestration.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

### L12D.5 Durable agent machine coding
- **Learn / G1:** Tool registry, state machine, approval, idempotency, recovery and audit.
- **G2:** Compare at least two plausible approaches and their trade-offs.
- **Build / G3:** Timed P28; runnable simulated external tools and crash tests.
- **G4:** Recover safely after simulated refund without duplication.
- **At work:** Identify the metric, test or operational safeguard that verifies the design.

**Checkpoint CP12D:** 15-minute mini interview combining the module's lessons. Use the LLD rubric plus AI quality, latency/cost and safety/security; each dimension >=3/4.

## M13 · Mock interviews
- 10 timed mocks mixing: 4 machine coding (90 min), 4 OOD discussion (45 min), 2 DB/API design rounds.
- Questions from `LLD/problems.md` (unseen ones or with new twists) and `LLD/question-bank.md`. Include at least 3 AI-focused mocks within the 10, using P26–P28 or fresh variants; the AI module timed exercises may count if scored in full.
- **Done criteria for the LLD track:** 10 mocks, average ≥ 3.25/4 per rubric dimension, at least 3 mocks in each language.
