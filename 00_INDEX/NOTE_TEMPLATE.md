# Note Templates

> **Draft for Sagar's review (2026-12-15).** Two templates only. Pick by what the note is for.

| Template | Used for | Folders |
|----------|----------|---------|
| **A. Technical note** | Topic notes | 01–06, 11, 12 |
| **B. Delivery note** | Spoken scripts: self-intro, project stories, HR and salary, company-specific prep, communication, design questions, behavioral stories | 07 |

**Not converted** (no 30s/2min split, own format): `08_QUICK_REVISION` (cheatsheets; they mirror the notes' answers and never contradict them), `09_EXTERNAL_REFS`, `10_PRACTICAL_ROUNDS`.

## Rules for both

- ONE answer per note: about 45 seconds, **100-110 words, never more**. Longer and the
  interviewer gets bored or cuts in. Depth belongs in the Q&A and follow-ups.
  No 30-second version. No 2-minute version.
- The FIRST TWO SENTENCES must work alone. If the interviewer cuts in
  after sentence 2, the point has already landed.
- Then ONE concrete example. Depth goes to the Q&A, not to a second script.
- Rehearse only the Answer section. Every other section is for understanding.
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
- Main subtopics, important terms and exact wording
- When to use it / when not to use it
- Trade-offs and limitations
- Exact surface to remember: commands, syntax, methods, config keys,
  annotations, locators, assertions, error wording
- Manual angle (sub-heading, only if the topic has one)
- Automation angle (sub-heading, only if the topic has one):
  what to automate, what stays manual, best level (UI / API / DB / unit / CI)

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
