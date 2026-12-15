# LLD Interview Question Bank (by question type)

## A. Conceptual quick-fire
1. Four pillars of OOP, each with a real example from your code.
2. Abstract class vs interface (TS) / ABC vs Protocol (Python).
3. Composition vs inheritance: when to choose which?
4. Explain each SOLID principle with a violation and the fix.
5. Aggregation vs composition.
6. What is dependency injection? Why does it help testing?
7. Strategy vs State pattern.
8. Decorator vs Proxy vs Adapter.
9. Factory Method vs Abstract Factory.
10. Why is Singleton considered an anti-pattern sometimes? Thread-safe singleton in Python?
11. Observer: how do you avoid memory leaks?
12. Value object vs entity.
13. What is the Law of Demeter?
14. Optimistic vs pessimistic locking.
15. Python GIL: what does it protect and what doesn't it?
16. Can Node.js code have race conditions? How?
17. Deadlock conditions and prevention.
18. Shallow vs deep copy (Prototype).
19. Cohesion vs coupling.
20. What is a Repository and why put an interface in front of it?

## B. Code-review / refactor ("what's wrong with this?")
The tutor writes a 20-60 line snippet with one or more of: god class, type-switch, LSP violation,
hard-coded dependency, mutable shared state without lock, leaky abstraction, primitive obsession
(`price: number` everywhere), boolean flag arguments, deep inheritance. Learner must: list problems → rank by severity → refactor.

## C. "Design the classes for…" (OOD discussion, 45 min)
Parking lot · Elevator · Vending machine · ATM · Library · Chess · Splitwise · BookMyShow · Hotel booking ·
Amazon cart & checkout · Coupon/discount engine · Notification service · Logger · LRU cache · Meeting room scheduler ·
Online judge · Inventory management · Traffic signal controller · Food delivery order flow · Digital wallet.

## D. Machine coding (90-120 min, runnable)
See `problems.md` P1-P25. Typical constraints given by companies: in-memory only, command-line input
("ADD_EXPENSE u1 1000 4 u1 u2 u3 u4 EQUAL"), no frameworks, must be extensible, show a demo.

## E. Extension twists (use after any design)
- Add a new type (vehicle, payment method, split type) without editing existing classes.
- Make it thread-safe / handle two concurrent requests for the same resource.
- Add undo.
- Add persistence (swap in-memory repo for DB) without changing services.
- Add notifications when state changes.
- Support multiple tenants / cities / currencies.
- Add rate limiting or quotas.
- Add audit logging for every state change.

## F. Concurrency-specific
1. Implement a thread-safe bounded blocking queue.
2. Thread-safe LRU cache: one lock or striped locks?
3. Print numbers 1-N alternately from two threads / two async tasks.
4. Design a seat-booking method that prevents double booking (in-memory + DB variants).
5. Implement a token-bucket rate limiter safe under concurrency.
6. Money transfer with deadlock avoidance.

## G. Real-work / behavioral (LLD flavour)
1. Describe a refactor you did that improved design. How did you keep it safe?
2. A time a pattern made the code worse.
3. How do you review a PR for design quality?
4. How do you design code to be testable?
5. A bug caused by concurrency you've debugged.


## H. AI LLD
- Design a typed provider interface that supports both streaming and non-streaming calls.
- Implement cancellation and bounded backpressure for async token streams.
- Design repository interfaces for versioned ingestion and tenant-scoped retrieval.
- Validate structured outputs; distinguish invalid model output from transport errors.
- Implement state machine, approval and idempotency for a durable tool workflow.
- Design atomic token reservations and cache keys with isolation and versioning.
- Test prompt injection and provider failures using deterministic fake clients.
- Design an evaluation harness and privacy-safe tracing hooks.
