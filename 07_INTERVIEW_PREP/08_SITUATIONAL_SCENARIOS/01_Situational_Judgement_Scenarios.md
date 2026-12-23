# Situational Judgement Scenarios

## What it is
- "What would you do if..." questions about a blocked build, an unclear spec, a release-day blocker.
- There is no definition to give. The interviewer listens to how you decide, who you tell, and what you keep doing meanwhile.
- One answer per scenario, 45 seconds or less. Rehearse each aloud.

## Why it matters
- They are checking **decision-making, risk judgement, communication and ownership**, not textbook knowledge.
- A weak version says "I would wait for the BA", "I would just follow the UI", or "I would block the release". Passive, silent guessing, or overstepping.
- A strong version always has the same four moves:
  1. **Verify** before reacting (is it the app, the script, the environment?)
  2. **Communicate** early, with facts and impact
  3. **Keep working** on whatever is not blocked
  4. **Let the owner decide** (spec, scope and release calls are the BA's, PO's, leadership's)

## Project example
- STANDARD PRACTICE. These are generic scenarios, not claims about a past job.
- Do not say "at NielsenIQ this happened" for any of them unless you really lived it. `TODO(verify)` your own real instance for each, then tell it as a one-line "I have seen this" only if true.
- Safe real anchors from the resume: Playwright suite in CI on Azure DevOps (BASES_PLAYWRIGHT), Fluent Waits and flake rate under 2% (CIP_LEGACY), JMeter on 60+ APIs.

## Answer (say this)

### 1. Requirement is unclear and the BA is unavailable
> "I would not wait idle and I would not guess silently. First I check what already exists: the story, acceptance criteria, Jira comments and linked docs. Then I ask a developer or teammate who knows the area. I write down specific questions, for example for a file upload: size limit, allowed formats, duplicates, empty file. Meanwhile I test the parts that are already clear. When the BA is back I confirm the answers, and I update the story and test cases so the decision is on record."

### 2. The first test case in a new build is blocked
> "I do not stop for the day. First I check whether the cause is the app, the environment, or a recent change, so the bug I raise is accurate. Then I log a blocker defect straight away with steps, build number, logs and screenshot, and tell the developer directly. Then I move to scenarios that don't depend on it. If login is down, for example, I can still test forgot-password screens or field-length validation. I keep the blocked cases marked blocked in the report so nobody thinks they passed."

### 3. The expected result in the requirement looks wrong
> "Say the spec says the account locks after 3 failed logins, but the app locks after 5. I would not trust the UI and I would not rewrite the spec myself. First I reproduce it and check the acceptance criteria and Jira history, in case the requirement changed. Then I raise it with the BA or product owner with evidence. If the app is wrong, I log a defect. If the document is wrong, the BA corrects it. Either way I update the Jira story and my test cases only after they confirm."

### 4. Smoke test fails on a new build
> "I first rule out my side: is it the automation script, the infrastructure, or the environment? I check the logs and rerun to see if it's consistent. If the failure is real and comes from the new change, I do not start full regression, because the build isn't testable. I report the defect with severity and impact to the developers and the release owner, and the build goes back. When the fix arrives I rerun smoke first, and only then go on to regression."

### 5. Critical defect on release day, client wants to deploy today
> "First I confirm it reproduces and that the severity is correct. Then I tell the BA, product owner and release owner clearly: what breaks, who is affected, the business impact, and whether there is a workaround. I do not hide it, and I do not claim the power to block the release. QA gives the risk picture and a recommendation, and leadership makes the release call. If they release anyway, the decision and the known risk are written down, and I plan a hotfix check."

### 6. Critical defect found in production
> "First I reproduce and contain it: check logs, API responses and data, and work with the developers to find the cause. Once it's fixed and verified, I look at prevention from two sides. For development: what let it through, like a missing validation or a review gap. For QA: why did we miss it, which scenario or environment difference was not in our test cases. I add that case, and if it's a repeating risk, an automated check, so the same escape can't happen twice."

### 7. Works on my system, fails on another
> "I avoid saying 'works on my machine' and instead find the difference. I compare the browser and version, OS, feature flags, environment config, build version and test data between the two systems. Usually one variable explains it, for example a feature flag turned on in one environment, or an older Chrome version. Once I find it, I report it with both setups so the developer can fix the real cause, and I add that browser or config to the test matrix if it matters to users."

### 8. Requirement changes after test cases are ready
> "In Agile this is normal, so I do not push back, I assess. First I understand exactly what changed: say the payment page now needs UPI and debit cards as well as credit cards. Then I update the test cases, and prioritise by risk and by the time we have: payment success, failure and refund first, edge cases next. I tell the team early what that does to effort and timeline, and what I would cut or defer if the date can't move. Then the stakeholders choose."

## Why each piece is there
- "Check what exists first" (1, 3) shows you reduce the BA's workload instead of adding to it.
- "Keep testing the unblocked areas" (1, 2) is the ownership signal: your idle time is never the project's problem.
- "Rule out script and environment first" (2, 4) protects you from filing a false defect, which costs credibility.
- "Leadership makes the call" (5) is the line that separates a senior from someone who thinks QA is a gatekeeper. It matches `01_TESTING_FUNDAMENTALS/13_Release_Readiness_And_Signoff.md`.
- "Two prevention angles" (6) is what turns a firefighting answer into a process answer.
- "Name what you would cut" (8) shows you can negotiate scope, not just absorb it.

## If they interrupt or probe
- **Q: What if nobody ever answers your question?** Test the most conservative reading, mark the assumption in the test case and the report, and escalate to the PO or lead after a stated deadline.
- **Q: Who decides severity?** QA proposes with evidence, the team (BA, PO, dev lead) agrees on severity and priority. See `01_TESTING_FUNDAMENTALS/05_Defect_Lifecycle_And_Reporting.md`.
- **Q: Would you ever stop a release?** QA recommends "not ready" with evidence. The business owns the decision.
- **Q: Which automation do you add after a production escape?** One that targets the exact missed risk, only if it's stable and repeatable. Not every bug needs a test.

## Common interview Q&A

| Scenario | One-line answer | Deeper note |
|----------|-----------------|-------------|
| 1. Unclear requirement | Check docs, ask devs, log questions, test the clear parts, confirm later | `01_TESTING_FUNDAMENTALS/09_Requirement_Analysis_And_Testability.md` |
| 2. Blocked first case | Diagnose, file a blocker, test independent areas | `01_TESTING_FUNDAMENTALS/05_Defect_Lifecycle_And_Reporting.md` |
| 3. Spec looks wrong | Reproduce, check criteria, raise to BA, update after confirmation | this note |
| 4. Smoke fails | Rule out script/env, reject the build, skip regression, rerun | `01_TESTING_FUNDAMENTALS/01_Types_And_Levels_Of_Testing.md` |
| 5. Release-day blocker | Confirm, communicate impact, leadership decides | `01_TESTING_FUNDAMENTALS/13_Release_Readiness_And_Signoff.md` |
| 6. Production defect | Reproduce, find cause, prevent on dev and QA side | `04_TEST_ENGINEERING/09_Test_Suite_Metrics.md` (escape rate) |
| 7. Works on my machine | Compare browser, flags, config, build, data | `04_TEST_ENGINEERING/05_Passes_Locally_Fails_In_CI.md` |
| 8. Late requirement change | Understand, add and prioritise, communicate impact | `05_PROCESS_AND_TOOLING/01_Agile_Scrum_And_Jira.md` |

### Where new scenarios go
- A scenario that belongs to a topic with a note (flaky tests, CI, test data, API) goes into **that note's Q&A**, plus one new row in the table above.
- A scenario about judgement, process or communication with no topic home gets a new Answer block here.
- Every new scenario gets a row in the table, so this note stays the one place to scan before an interview.

## Weak areas to watch
- Saying "I would wait" or "I would escalate" with no interim action.
- Saying "I would block the release" or "I would reject the requirement". You recommend, they decide.
- Skipping the verify step and filing a defect that turns out to be a test-data or environment issue.
- Inventing a past incident to sound experienced. Tell only what happened.

## Key takeaway
- **Verify, communicate, keep working, let the owner decide.**
