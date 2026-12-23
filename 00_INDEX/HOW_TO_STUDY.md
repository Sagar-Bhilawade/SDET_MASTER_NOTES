# HOW TO STUDY (SAGAR BHILAWADE)

The topic list now lives in SDET_MASTER_NOTES. This file is only about METHOD.

No fixed schedule. No daily quota. Study when there's time — one topic or ten. Pace is Sagar's call: as many notes per sitting as feels comfortable, never a one-per-day cap.

## The Prep Model

Every session has three parts. The second one is where the value is.

1. READ
   - Work through one note, with Claude, 1-3 times, until every part makes sense
   - Understand the concept, not the syntax

2. RECALL - OUT LOUD
   - Close the note
   - Say the ONE 45-second answer (100-110 words) out loud, not in your head
   - Repeat until you know it by heart
   - Only the Answer section is rehearsed. Everything else is for understanding

3. MARK THE GAPS
   - Note where you hesitated or blanked
   - Those are the topics to return to

Rule:
Reading for two hours is not preparation. Recall is preparation.
The gap between "I understand this" and "I can explain this cleanly"
only shows up when you speak it — and an interview is the worst place
to discover it.

## Studying With Claude (daily routine, started 2026-12-15)

Each day, study together by voice:

1. Pick a note (delivery notes in 07_INTERVIEW_PREP come first)
2. READ it together, 1-3 passes, until you understand each part
3. Close it. Say the 45-second answer out loud
4. Claude points out mistakes: wrong facts, claims not backed by the resume,
   a missing trade-off, a weak first two sentences
5. Fix, repeat until it is by heart
6. Note the gaps in PROGRESS_TRACKER.md (read / revision dates)

Three note templates (see `.claude/skills/notes/note_template.md`):
- **A, technical notes:** explain the topic, then one answer
- **B, delivery notes:** the answer is the note, plus "why each piece is there" and "if they interrupt"
- **C, practical drills (folder 10):** a task, then solution; cover the answer, solve it aloud in the time limit, then compare. No spoken answer; the drill order at the end says what to redo first

Keep Weak Areas to Watch in every A and B note.

**Run the code while you read.** The notes are written, not run. Try each example in your own projects as you reach it. If something errors or differs, tell Claude and the note gets fixed. `TODO(verify)` marks what to check first. It is what you skim in the last hour.

## Per-Topic Method

For every note:

1. Understand the concept
2. Locate it in your own project (BASES_PLAYWRIGHT or CIP_LEGACY)
3. Say the 45-second answer without looking
4. Say it again with the first two sentences only (the "if they cut in" version)
5. Say the TRADE-OFF — what does this approach cost?
6. Have the obvious follow-up question ready

Step 5 is the one most people skip, and it's the seniority signal.
Every design answer should name a cost, not just a benefit.

## Priority Order

1. Playwright basics and framework design
2. Flakiness, troubleshooting, real-world problems
3. API testing and SQL
4. CI/CD — Azure DevOps, GitHub Actions, Docker, Kubernetes
5. Selenium / Java depth (interviewers WILL probe the 2 years)
6. Leadership, architecture decisions, tool selection
7. Interview communication, design questions, behavioral stories

## Success Criteria

Not time-based. You are ready when you can:

- Explain both frameworks end to end, as decisions with trade-offs
- Answer Playwright and Selenium fundamentals without hesitation
- Give five root causes for flakiness, and say why retries aren't the fix
- Explain where auto-waiting stops (element ready ≠ data ready)
- Explain ThreadLocal driver management and why remove() matters
- Discuss API testing across both RestAssured and Playwright request context
- Write the common SQL patterns from memory
- Argue tool selection, including when NOT to pick Playwright
- Tell your impact stories in about 45 seconds each
- Handle a 45-60 minute loop without running out of depth

## Rules

- Interviews are part of prep, not something to earn by finishing prep
- Speak answers out loud; re-reading feels productive and isn't
- Every metric you state must match the resume
- Never claim a tool that isn't on the resume
- Keep the job-switch narrative strictly SDET-focused and resume-backed
