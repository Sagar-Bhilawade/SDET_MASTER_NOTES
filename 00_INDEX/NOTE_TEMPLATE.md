# Note Templates

> **Draft for Sagar's review (2026-12-15, Topic breakdown made deeper the same day).** Two templates only. Pick by what the note is for.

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
