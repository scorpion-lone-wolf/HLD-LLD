# Progress & Evidence

## Restart state

- Restart requested: 2026-12-03
- This run starts from the beginning.
- All concepts are treated as unassessed until re-evaluated.
- Prior study/diagnostic evidence is not carried forward as mastery evidence.
- Profile calibration and baseline assessment restart from a clean state.


## Unified evidence scale

| Level | Status | Meaning |
|---:|---|---|
| U | unassessed | no evidence |
| 0 | unfamiliar | cannot yet explain/use |
| 1 | learning | recognizes after explanation |
| 2 | practicing | uses with guidance |
| 3 | verified | independently applies to a familiar problem |
| 4 | transfer-verified | independently applies to an unfamiliar problem and defends trade-offs |
| R | revisit | prior knowledge needs refresh |

Topic verification does not mean domain interview-ready.

## Profile calibration

| Item | Value |
|---|---|
| Target role(s) | not collected |
| Target seniority | not collected |
| Target companies | not collected |
| Target-company overlay | not collected |
| Expected interview families | not collected |
| Known round format(s) | not collected |
| Code must run? | not collected |
| Internet/docs/AI policy | not collected |
| Primary LLD language | TypeScript / Node.js |
| Interview date / pacing constraint | not collected |

## Baseline domains

| Domain | Status | Level | Evidence / gaps |
|---|---|---:|---|
| Problem framing / requirements | unassessed | U | |
| Programming / TypeScript essentials | unassessed | U | |
| Data structures / complexity | unassessed | U | |
| OOP / modeling | unassessed | U | |
| Testing / errors | unassessed | U | |
| Networking / HTTP | unassessed | U | |
| APIs | unassessed | U | |
| Databases / indexes / transactions | unassessed | U | |
| Concurrency / failure reasoning | unassessed | U | |
| System-design reasoning | unassessed | U | |
| Interview communication | unassessed | U | |

## Domain entry gates

| Gate | Status | Notes |
|---|---|---|
| LLD entry | unassessed | |
| HLD entry | unassessed | |
| ML foundations entry | unassessed | |
| ML system-design entry | unassessed | |
| GenAI foundations entry | unassessed | |
| GenAI system-design entry | unassessed | |

## Concept evidence registry

Add/update a row whenever a concept is assessed or taught.

| Concept ID | Topic | Status | Level | Evidence | Next action |
|---|---|---|---:|---|---|
| — | — | — | — | — | — |

Concept IDs are defined in `INTERVIEW_CURRICULUM.md`, e.g. `FND-09`, `LLD-04`, `HLD-12`, `MLF-05`, `MLS-08`, `GAI-03`, `GSD-07`.

## Case-study evidence

| Domain | Problem | Mode | Result | Gaps exposed | Next action |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Modes:
- guided
- semi-independent
- realistic untimed mock
- timed mock

## Domain readiness

| Domain | Readiness | Evidence |
|---|---|---|
| LLD / OOD | not-ready | no mocks yet |
| HLD | not-ready | no mocks yet |
| ML System Design | not-ready | no mocks yet |
| GenAI System Design | not-ready | no mocks yet |
| Resume / Production Deep Dive | not-ready | no mock/deep-dive evidence yet |

## Evidence entry template

```text
### YYYY-MM-DD — <Concept ID> <Topic>

Level before:
Level after:
Status:

Evidence:
- explanation:
- application:
- transfer:
- trade-off reasoning:
- retention (if applicable):

Gaps:
-

Interrupted topic (if remediation):
-

Next prerequisite / action:
-
```

## Rules

- Never infer positive evidence from job title or years of experience.
- Never mark Level 3+ because a lesson was merely completed.
- Level 4 requires unfamiliar transfer plus trade-off defense.
- A failed retention check may move a topic to `revisit`.
