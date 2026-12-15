# LLD / Machine-Coding Interview Framework

## Round formats
| Format | Duration | Output | Evaluated on |
|--------|----------|--------|--------------|
| OOD discussion | 45-60 min | class diagram, key interfaces, a few methods in code, sequence for main flow | modelling, patterns, SOLID, extensibility, communication |
| Machine coding | 90-120 min (+ sometimes 30 min review) | working, runnable, modular code, often in-memory, sometimes command-driven input | correctness, modularity, extensibility, readability, tests, edge cases, concurrency |
| Feature + DB design | 45-60 min | schema, APIs, class design for one feature | data modelling, constraints, API contracts |

## The 7-step method
1. **Clarify (5 min).** Actors, core use cases (pick 3-5), out of scope, scale/concurrency needs, input/output format.
   *Say:* "I'll support X, Y, Z; I'll leave A, B out unless you want them."
2. **Entities & responsibilities (5-10 min).** Nouns → classes, verbs → methods. Identify entities vs value objects vs services.
3. **Relationships & diagram (5 min).** Mermaid/whiteboard class diagram; mark interfaces.
4. **Identify variation points → patterns (5 min).** "What is likely to change?" That's where Strategy/State/Factory/Observer go.
   Don't force patterns; name them only where they buy extensibility.
5. **Core flows (5 min).** Sequence of the main use case; state machine if lifecycle-heavy.
6. **Code (bulk of time).** Order: models/enums → interfaces → core service logic → in-memory repositories → driver/main → tests.
   Keep it **running** at every checkpoint (commit-style increments).
7. **Extend & defend (last 10-15 min).** Handle the "now add X" twist; discuss concurrency, edge cases, what you'd do with more time.

## Machine-coding time plan (90 min)
| Time | Activity |
|------|----------|
| 0-10 | clarify + list entities + mini diagram (paper) |
| 10-20 | skeleton: folders, models, interfaces |
| 20-60 | core logic + driver, run it |
| 60-75 | edge cases, validation, errors, concurrency guard |
| 75-85 | tests for main flows |
| 85-90 | cleanup, README with assumptions |

## Folder skeleton
```
src/
  models/          # entities, value objects, enums
  interfaces/      # (TS) or protocols.py (Py): repositories, strategies
  strategies/      # pricing, allocation, split ...
  services/        # application logic (orchestrates models + repos)
  repositories/    # in-memory implementations
  exceptions/      # domain errors
  main.ts | main.py   # driver / command parser
tests/
```

## Things evaluators look for (and red flags)
✅ Clear names, small classes, interfaces at variation points, DI via constructors, no god class,
enums instead of magic strings, input validation, domain exceptions, thread-safety where shared state exists,
code that runs, a demo, a couple of tests.

❌ Everything in `main`; `Manager` class with 30 methods; `if/else` chains on type; public mutable fields;
patterns used for show; no handling of "spot already taken"; ignoring concurrency when asked; code that doesn't compile.

## Rubric (tutor: 1-4 each, pass = all ≥ 3)
| Dimension | What 4 looks like |
|-----------|-------------------|
| Requirements | asked sharp questions, scoped well, wrote assumptions |
| Modelling | right entities, clean responsibilities, correct relationships |
| Patterns & principles | patterns only where variation exists; SOLID respected |
| Working code | runs, handles main + edge cases, readable |
| Extensibility | twist added fast with minimal edits to existing code |
| Concurrency & robustness | identified shared state, correct locking/atomicity, errors handled |
| Communication | explained choices & trade-offs while coding |

## TS vs Python idiom cheat sheet
| Concept | TypeScript | Python |
|---------|-----------|--------|
| Interface | `interface X {}` (structural) | `typing.Protocol` (structural) / `abc.ABC` (nominal) |
| Abstract class | `abstract class` | `class X(ABC)` + `@abstractmethod` |
| Enum | `enum` or `type T = 'A' \| 'B'` | `enum.Enum` / `StrEnum` |
| Immutable data | `readonly`, `Readonly<T>`, `as const` | `@dataclass(frozen=True)`, `NamedTuple` |
| Private | `private`, `#field` | `_name` (convention), `__name` (mangling) |
| Generics | `class Repo<T>` | `class Repo(Generic[T])` / PEP 695 `class Repo[T]` (3.12+) |
| Lock | `async-mutex` / `Atomics` | `threading.Lock`, `asyncio.Lock` |
| Tests | vitest/jest | pytest |
| Iteration | `[Symbol.iterator]`, generators `function*` | `__iter__`, generators `yield` |
| Singleton | module-level export | module-level instance |


## Additional rubric for AI cases / machine coding
Use all existing dimensions and these three additional dimensions (1–4). Pass requires every dimension >=3. Record the extra scores in the existing mock notes and calculate AI mock average over all dimensions. A score of 1 = absent/unsafe, 2 = partial, 3 = correct and justified, 4 = quantified/tested with alternatives and failure recovery.

| Dimension | What 3–4 requires |
|---|---|
| Quality & evaluation | Defined task success, grounding/accuracy as relevant, versioned evals and regression checks; acknowledges uncertainty |
| Latency & cost | Token/time budgets, cancellation, throughput estimates or tests, fallback and resource limits |
| Safety & security | Tenant isolation, validation, authorization outside the model, prompt injection defense in depth, approval for consequential actions, audit and privacy |
