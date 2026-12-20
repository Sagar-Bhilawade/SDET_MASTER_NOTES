# Note Templates

> **Draft for Sagar's review (2026-12-15, Topic breakdown made deeper the same day).** Three templates. Pick by what the note is for.

| Template | Used for | Folders |
|----------|----------|---------|
| **A. Technical note** | Topic notes | 01–06, 11, 12 |
| **B. Delivery note** | Spoken scripts: self-intro, project stories, HR and salary, company-specific prep, communication, design questions, behavioral stories | 07 |
| **C. Practical drill** | Things you do live: coding, SQL, code review, live UI and API tests, take-home, locators | 10 |

**Not converted** (no 30s/2min split, own format): `08_QUICK_REVISION` (cheatsheets; they mirror the notes' answers and never contradict them) and `09_EXTERNAL_REFS`.

## Rules for A and B

- ONE answer per note: about 45 seconds, **100-110 words, never more**. Longer and the
  interviewer gets bored or cuts in. Depth belongs in the Q&A and follow-ups.
  No 30-second version. No 2-minute version.
- The FIRST TWO SENTENCES must work alone. If the interviewer cuts in
  after sentence 2, the point has already landed.
- Then ONE concrete example. Depth goes to the Q&A, not to a second script.
- Rehearse only the Answer section. Every other section is for understanding.
- Word count covers the quoted answer only. Do not put a "~110 words" line under it.
- Honesty: no invented tools, no invented metrics. Numbers come only from
  the verified table in CLAUDE.md. Resume.tex wins any disagreement.
- Never write "at NielsenIQ we did X" unless it is backed by the resume.
  Where no real example exists, write a standard-practice example
  ("here is how I would set this up") and tag it:
      TODO(practice-project): replace with the real practice project
  Once the practice project exists, swap in the real example.

## Template A: technical note

```markdown
# <Topic>

## What it is
- Plain-English definition (2-4 lines)
- What problem it solves
- Where it fits in the testing lifecycle

## Why it matters
- What the interviewer is really checking
- What a weak answer sounds like
- What a strong SDET answer adds

## Topic breakdown
A reference card is not enough. This section must teach the topic to someone
meeting it for the first time, in this order:
1. **How it works, in plain words** (3-6 lines, before any table or code):
   the mechanism and the "why", not only the names.
2. Main subtopics, important terms and exact wording
3. When to use it / when not to use it; trade-offs and limitations
4. **Worked examples**: every code block gets one line saying what it does
   and what you would see (output, report, failure message). No bare snippets.
5. **Broken -> fixed**: for the topic's biggest trap, show the bad code or
   config, what goes wrong, then the fix.
6. **Commands to run**: the CLI commands and flags for the topic, if the tool
   has them (for Playwright: `npx playwright test ...`, `--ui`, `--debug`,
   `show-report`, `codegen`, and so on).
7. Exact surface to remember: syntax, methods, config keys, annotations,
   locators, assertions, error wording
8. Manual angle (sub-heading, only if the topic has one)
9. Automation angle (sub-heading, only if the topic has one):
   what to automate, what stays manual, best level (UI / API / DB / unit / CI)
10. **Try it (10 minutes)**: 2-4 steps Sagar can do on any demo site, so the
    topic is understood by doing. Later these become tasks in the practice
    project.
- Gap found while preparing? Sagar says it aloud; Claude adds it here on the spot.
- Heading levels: the numbered items above are `###` sub-headings of
  `## Topic breakdown`, one level each. No sub-heading is a sibling of the
  topics it introduces.
- Examples use neutral names (Alex, Priya, user@example.com), never Sagar's
  name or any employer or product name.
- The notes session only WRITES. It never runs code, installs anything or
  opens a browser. Code examples come from the official Playwright docs
  (cite the page) or are written to match them. Never write "verified",
  "ran green" or an observed result as if it was executed; write what the
  docs say should happen. Sagar runs the "Try it" steps himself while
  studying and tells Claude if one does not hold.

## Project example
- REAL: BASES_PLAYWRIGHT (Playwright / current work) or
        CIP_LEGACY (Selenium / Java / API / DB), straight from the resume
- or STANDARD PRACTICE: "here is how I would set this up"
  + TODO(practice-project) tag

## Answer (say this)
- ONE answer, about 45 seconds, 100-110 words
- Sentences 1-2: the complete answer on its own
- Then one example, then stop

## Common interview Q&A
- Q1..Qn, each with a short spoken answer
- Include the follow-ups the interviewer asks immediately

## Weak areas to watch
- Interview traps, practical mistakes, overclaiming risk

## Key takeaway
- One line that must land
```

## Template B: delivery note

There is no topic to explain here. The Answer *is* the note.

```markdown
# <Topic>

## What it is
- What this answer is for, in 2-3 lines

## Why it matters
- What the interviewer is really checking
- What a weak version sounds like

## Project example
- REAL: BASES_PLAYWRIGHT or CIP_LEGACY, straight from the resume
- or STANDARD PRACTICE + TODO(practice-project) tag
- Delivery notes need this too: the answer is only believable with a project behind it

## Answer (say this)
- ONE answer, about 45 seconds, 100-110 words
- Sentences 1-2 stand alone
- Facts only from the resume and the verified metrics table
- Note with many questions (HR, behavioral, design questions):
  one Answer block per question, each 45 seconds or shorter
- Project stories: one Answer per project

## Why each piece is there
- What each sentence is doing and what it protects you from
- Discussed together while preparing, not memorised


## If they interrupt or probe
- Follow-ups to expect, discussed together while preparing
- Follow-up questions to expect, with a one-line reply each

## Common interview Q&A
- Q1..Qn, each with a short spoken answer

## Weak areas to watch
- Where you get caught, overclaiming risk

## Key takeaway
- One line that must land
```

---

## Template C: practical drill

For notes you practise by doing, not by explaining: you cover the answer, solve it in the time limit, then compare. There is no "What it is", "Why it matters", spoken Answer, "Try it" or "Key takeaway". The task itself is the start of the note.

````markdown
# <Round or topic>

One line: how to use this file (cover the answer, solve it aloud in 5-10 minutes, then compare).

## Schema or setup            (SQL, locators, API drills only: the tables, the HTML or the base URL, with sample data)

## Problems                   (or "## Drills", or "## Gotchas")

### N. <Title>
- **Task:** the prompt exactly as an interviewer would say it, with a tiny example input and output
- **Say first:** the clarifying questions and the approach, 2-3 lines, with the complexity
- **TypeScript:** complete, correct solution in a ```typescript block      (TypeScript FIRST)
- **Java:** complete, correct solution in a ```java block                  (second)
  **Does:** ... **You see:** ...   under every code block, with a hand-traced result
- **Edge cases:** one line (empty, one item, duplicates, NULLs, case, unicode, negatives)
- **What they check / common mistakes:** one or two lines

## Drill order
1. The three problems to redo first
````

### Variants (same spirit, different labels)
| Note type | Use |
|-----------|-----|
| SQL | Task, Say first (NULLs, ties, duplicates), `sql` block, Does/You see with the exact result rows traced against the sample data, dialect line (PostgreSQL by default, MySQL and Oracle in one line) |
| Locators | HTML snippet, Task, Locator (Playwright first, Selenium second), Does/You see, Why not the alternative |
| Code review | Task ("review this"), Code, What is wrong (numbered), Fixed version, How to say it aloud, What they check |
| Debug drills | Symptom, Cause, Fix with code |
| Idioms and gotchas | Question (a one-line probe), Answer, a broken -> fixed pair with Does/You see, What they check |
| Take-home | Task, Questions to send first, Scope it (build or skip table), Folder structure, README must-haves, Time plan, What reviewers check |
| Method note (for example the 5-step approach) | Title, the method with a one-line example per step, a say-it-aloud script, common mistakes |

### Rules for Template C
- **TypeScript first, Java second**, because the stack is Playwright-first.
- **Every code block gets a "Does / You see" line**, written by tracing the code by hand on a small input.
- **Never claim a result was run.** The notes session only writes; Sagar runs the code while studying and reports.
- **No project claims and no metrics** ("at X we did..."). Drills are generic; stories belong in folder 07.
- **Neutral names** (Alex, user@example.com), never Sagar or an employer name.
- **Dialects:** say which one a query targets. Default to PostgreSQL, with the MySQL and Oracle variant in one line.
- **Anything unsure gets `TODO(verify)`.**
- **A found bug becomes a plain trap line.** Do not write "an earlier version of this note was wrong".
- **Keep every problem** the old note had; add a missing common variant only if it is clearly standard.

