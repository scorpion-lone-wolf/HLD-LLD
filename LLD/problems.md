# LLD / Machine-Coding Problem Set (P1-P28)

> **Tutor:** reveal only the **Prompt** first. Let the learner ask clarifying questions; answer from
> **Requirements**. Use **Patterns hint** only as a level-2 hint. Spring the **Twists** after the base solution runs.
> Each problem: code in primary language, port core (models + one strategy/state) to the other language.

---

## Tier 1: Warm-up

### P1 Tic-Tac-Toe
- **Prompt:** Design a N×N tic-tac-toe game for 2 players.
- **Requirements:** configurable N, win detection (row/col/diag), draw, invalid moves.
- **Entities:** Game, Board, Player, Cell/Move, GameStatus enum.
- **Patterns hint:** Strategy for win-checking; O(1) win check with row/col/diag counters.
- **Twists:** undo last move (Command) · bot player (Strategy) · 3 players.

### P2 Snake & Ladder
- **Requirements:** board of 100, snakes/ladders config, multiple players, dice.
- **Patterns hint:** Dice as interface (normal/crooked/multi-dice); Factory for board from config.
- **Twists:** 2 dice · special cell that gives extra turn · play until only 1 player left.

### P3 LRU Cache
- **Requirements:** `get`, `put`, capacity, O(1).
- **Hint:** hashmap + doubly linked list. (Python: compare with `OrderedDict`; TS: `Map` preserves insertion order.)
- **Twists:** TTL per key · thread-safe · LFU instead (Strategy for eviction).

### P4 Library Management
- **Requirements:** books & copies, members, borrow/return, due dates, fines, search by title/author.
- **Twists:** reservations queue with notification (Observer) · different member tiers with limits (Strategy).

### P5 Stack Overflow-lite
- **Requirements:** questions, answers, comments, votes, reputation, tags, accept answer.
- **Twists:** prevent self-voting & double voting · reputation rules change (Strategy/rules engine).

## Tier 2: Most asked

### P6 Parking Lot ★
- **Prompt:** Design a multi-floor parking lot.
- **Requirements:** spot types (bike/car/truck/EV), entry/exit gates, ticket, fee by duration & vehicle type, display free spots per floor.
- **Entities:** ParkingLot, Floor, Spot (+ types), Vehicle (+ types), Ticket, Gate, Payment, FeeCalculator.
- **Patterns hint:** Strategy (spot allocation: nearest/by floor; pricing), Factory (vehicle/spot), Observer (display boards), Singleton-ish lot (prefer DI).
- **Concurrency:** two entry gates assigning the same spot → lock per floor/spot type or atomic claim.
- **Twists:** EV charging pricing · reserved spots · hourly + flat weekend pricing · multiple lots.

### P7 Vending Machine ★
- **Requirements:** select product, insert coins/notes, dispense, return change, out-of-stock, cancel.
- **Patterns hint:** **State** (Idle → HasMoney → Dispensing), Chain of Responsibility for change.
- **Twists:** card payment · admin restock mode · change can't be made exactly.

### P8 Splitwise ★
- **Requirements:** users, groups, add expense with EQUAL/EXACT/PERCENT split, balances, settle up, show balances.
- **Patterns hint:** Strategy for split types with validation; balance sheet map; command-style input parser.
- **Twists:** simplify debts (min transactions: greedy on net balances) · multi-currency · expense edit/delete.

### P9 Elevator ★
- **Requirements:** N elevators, M floors, external & internal requests, direction, door states.
- **Patterns hint:** State (Idle/MovingUp/MovingDown/Maintenance), Strategy for dispatch (nearest car, SCAN/LOOK), Observer for displays.
- **Concurrency:** requests arrive while moving; simulation loop with ticks.
- **Twists:** VIP/fire mode · odd/even floor elevators · minimize energy.

### P10 ATM
- **Requirements:** card + PIN auth, balance, withdraw, deposit; cash dispenser with denominations.
- **Patterns hint:** State (card inserted/authenticated…), Chain of Responsibility (2000 → 500 → 200 → 100).
- **Twists:** daily limit · bank network down mid-transaction (rollback) · two ATMs, same account.

### P11 Logging Framework
- **Requirements:** levels, multiple sinks (console/file/remote), format, async logging.
- **Patterns hint:** Chain of Responsibility (levels), Strategy (formatters), Observer/multiple appenders, Singleton (discuss DI).
- **Twists:** per-module log level · sampling · back-pressure when sink is slow.

## Tier 3: Product-company favourites

### P12 BookMyShow ★
- **Requirements:** cities, theatres, screens, shows, seat layout & categories, search, hold seats, pay, confirm, cancel.
- **Key point:** seat hold with expiry + no double booking. Show in-memory lock with timeout **and** describe DB approach (unique constraint / optimistic version).
- **Twists:** dynamic pricing · hold expires while paying · group booking must be adjacent seats.

### P13 Rate Limiter
- **Requirements:** per-user limits, pluggable algorithm (token bucket, sliding window), thread-safe.
- **Twists:** different limits per tier · distributed version discussion (Redis).

### P14 Food Delivery Order Flow (Swiggy/Zomato)
- **Requirements:** restaurants, menus, cart, place order, assign rider, order state machine, notifications, ratings.
- **Patterns hint:** State (order lifecycle), Strategy (rider assignment), Observer (notifications).
- **Twists:** restaurant rejects order · rider cancels · coupon engine (Specification/Strategy).

### P15 Ride Sharing (Uber/Ola)
- **Requirements:** riders, drivers, request ride, match nearest available driver, trip lifecycle, fare.
- **Twists:** surge pricing · shared rides · driver goes offline mid-match (concurrency).

### P16 Hotel Booking
- **Requirements:** search by date & room type, book, cancel with policy, no overbooking.
- **Twists:** overlapping date ranges check (interval logic) · cancellation policies as Strategy.

### P17 Car Rental
- **Requirements:** branches, vehicles, reservations, pickup/return, late fees, damage add-ons (Decorator).

### P18 Notification Service (LLD)
- **Requirements:** channels (email/SMS/push), templates, user preferences, retries.
- **Patterns hint:** Strategy/Factory per channel, Template Method for send flow, Observer for event triggers, Decorator for retry/logging.

### P19 Chess
- **Requirements:** board, pieces with move rules, turns, check/checkmate, castling optional.
- **Patterns hint:** polymorphic `Piece.canMove`, Command for moves + undo, Factory for setup.

## Tier 4: Advanced / concurrency-heavy

### P20 In-memory Key-Value Store
- **Requirements:** get/set/delete, TTL, `BEGIN/COMMIT/ROLLBACK` nested transactions, thread-safe.
- **Twists:** snapshots (Memento) · LRU eviction when memory full.

### P21 Pub/Sub Message Queue
- **Requirements:** topics, publishers, multiple subscribers, consumer offsets, retry on failure, ordering per topic.
- **Twists:** consumer groups · dead-letter · back-pressure.

### P22 Task Scheduler
- **Requirements:** schedule one-off & recurring tasks, worker pool, priority, cancel.
- **Hint:** min-heap by next run time + worker threads/async workers.

### P23 Cricbuzz-lite
- **Requirements:** matches, innings, ball-by-ball updates, live scorecard, subscribers.
- **Patterns hint:** Observer, Command (ball events), State (innings).

### P24 Wallet with Ledger
- **Requirements:** add money, pay, transfer, history; double-entry ledger; idempotent operations; no negative balance.
- **Concurrency:** simultaneous transfers A→B and B→A (lock ordering), idempotency keys.

### P25 Text Editor with Undo/Redo
- **Requirements:** insert/delete text, cursor, undo/redo, copy/paste.
- **Patterns hint:** Command (+ inverse) or Memento; discuss rope/gap buffer briefly.


## Tier 5: AI application engineering (after M12C)
Track P26–P28 through L12D.3–L12D.5, not a second completion row. Use fake providers and tools by default; runnable demo, tests and README required. AI mock rubric applies.

### P26 LLM Gateway
- **Prompt:** Design a model-agnostic gateway with streaming.
- **Requirements:** typed provider adapters, usage accounting, token quota, cancellation, retry budget and fallback before output.
- **Patterns hint:** Adapter, Strategy, DI, circuit breaker.
- **Tests:** malformed output, timeout, concurrent budget reservation, cancellation and partial failure.
- **Twists:** tenant-specific routing; do not replay after output begins.

### P27 RAG Knowledge Service
- **Prompt:** Build a scoped document ingestion and question-answer service.
- **Requirements:** versioned ingestion, chunk/embedding repository, authorized retrieval, token budget, citations and abstention.
- **Patterns hint:** Strategy, Repository, pipeline.
- **Tests:** update/delete race, cross-tenant access, missing context and invalid citation.
- **Twists:** add hybrid retrieval or reranker without rewriting orchestration.

### P28 Durable Agent Workflow
- **Prompt:** Build an agent-assisted refund workflow with simulated external calls.
- **Requirements:** schema-validated tool registry, bounded state machine, approval bound to action/user/expiry, persistent checkpoints, idempotency and audit.
- **Patterns hint:** State, Command, Adapter, Repository.
- **Tests:** unauthorized call, stale approval, untrusted tool response, crash after side effect, cancellation.
- **Twists:** recover without duplicate refund; reconcile unknown external outcome before retry.
