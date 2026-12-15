# System Design Tutor Kit (HLD + LLD), TypeScript & Python

This folder turns any LLM (Claude, ChatGPT, Gemini, etc.) into a **step-by-step system design tutor**.
It is built for **interview preparation** and **real-world engineering**, and it is designed to be resumed
across many sessions: the LLM reads the files, finds where you stopped, and continues from there.

---

## 1. What's inside

```
system-design-tutor/
├── README.md                  ← you are here (how to use the kit)
├── TUTOR_PROTOCOL.md          ← the rules the LLM MUST follow (read every session)
│
├── HLD.md                     ← High-Level Design curriculum (modules → lessons → mastery gates)
├── progress-HLD.md            ← your HLD progress tracker (LLM updates it)
├── HLD/
│   ├── interview-framework.md ← the 45-60 min HLD interview playbook
│   ├── estimation-cheatsheet.md ← numbers every engineer should know + worked examples
│   ├── case-studies.md        ← 28 system design problems (Bitly → Razorpay → LLM chat)
│   └── question-bank.md       ← interview questions by type (conceptual, trade-off, debugging, behavioral)
│
├── LLD.md                     ← Low-Level Design curriculum (OOP → SOLID → patterns → machine coding)
├── progress-LLD.md            ← your LLD progress tracker (LLM updates it)
└── LLD/
    ├── interview-framework.md ← the LLD / machine-coding round playbook
    ├── patterns-ts-py.md      ← every design pattern with TypeScript AND Python skeletons
    ├── problems.md            ← 28 machine-coding problems, tiered, with requirements & hints
    └── question-bank.md       ← LLD interview questions by type
```

**Sources this was built from:** the learning path at sys0.in/path (19 modules: Foundations → Distributed
systems → Under the hood), the 16 system labs at sys0.in/labs (Bitly, Udemy DB, YouTube, Instagram, WhatsApp,
Spotify, Google Maps, Gmail, Google Docs, Reddit, Discord, Dropbox, Swiggy, BookMyShow, Razorpay, DynamoDB),
and current (2026) interview-prep guidance on HLD frameworks and the LLD / machine-coding round. The HLD
order follows sys0's path; LLD material and the 2026 additions (AI/LLM systems, cost & operations) were
added from wider research.

---

## 2. How to start a session (copy-paste this to your LLM)

Upload or point the LLM to this folder, then paste:

```
You are my system design tutor. Read these files in order:
1. TUTOR_PROTOCOL.md  (follow it strictly)
2. progress-HLD.md    (or progress-LLD.md — whichever track I say)
3. The lesson in HLD.md (or LLD.md) that progress points to
Today's track: HLD   <-- change to LLD if needed
Time I have today: 60 minutes
Start with the review queue, then continue the current lesson. Do not skip steps.
At the end, give me the full updated progress file so I can save it.
```

If your LLM can edit files directly (Claude with file access, Cursor, Claude Code, etc.) it will update the
progress file itself. If not, it will print the updated file and **you paste it back** over the old one.

---

## 3. Recommended order

You can run both tracks in parallel (e.g., HLD on Mon/Wed/Fri, LLD on Tue/Thu/Sat). Suggested pairing so the
tracks reinforce each other:

| Week | HLD focus                         | LLD focus                               |
|------|-----------------------------------|-----------------------------------------|
| 1-2  | M01 Foundations, M02 Simple system| M01 OOP in TS/Py, M02 UML & relationships|
| 3-4  | M03 Caching, M04 Scaling servers  | M03 SOLID, M04 other principles         |
| 5-6  | M05 Databases, M06 Live updates   | M05 Creational, M06 Structural patterns |
| 7-8  | M07 Background jobs, M08 Rate limit| M07 Behavioral patterns                |
| 9-10 | M09 Growing big, M10 Put together | M08 Concurrency, M09 Data modelling/API |
| 11-14| M11-M15 Distributed systems       | M10 Machine-coding craft, M11 Problems T1-T2 |
| 15-18| M16-M20 Advanced + AI systems     | M11 Problems T3-T4, M12 Real-world LLD  |
| 19–24+ | M20A–M20D AI architecture | M12A–M12D AI application design & coding |
| 25+ | M21 Mock interviews | M13 Mock interviews |

Go slower if needed. **The mastery gate matters more than the calendar.**

---

## 4. Golden rules (for you)

1. **Explain it back in your own words.** If you can't, you don't know it yet. That's fine. The tutor re-teaches.
2. **Write the code yourself** (TS or Python). Ask the tutor for hints, not answers.
3. **Say "I don't know"** rather than guess. The progress file tracks weak spots so they come back for review.
4. **Never mark something done that you can't do cold** in an interview.
5. Save the updated progress file **every session**. It is the tutor's memory.

## 5. Integrated AI engineering curriculum

AI is part of the normal HLD and LLD flow, not a separate track. After M20 (HLD) and M12 (LLD), continue through M20A–M20D and M12A–M12D respectively, then the original final mocks. All existing lesson/module IDs and progress are preserved. The new modules add 18 HLD lessons and 17 LLD lessons plus eight checkpoints, eight HLD cases and three LLD machine-coding problems. AI coding uses the primary language; Python/TypeScript ports are optional for AI modules. Focus: production AI application engineering, with introductory ML serving (not a model-training course). Time ranges are illustrative; progress depends on mastery.
