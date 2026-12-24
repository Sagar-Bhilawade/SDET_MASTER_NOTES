# Project Stories — The Two-Track Walkthrough

## What it is

The detailed version of your two projects — what you'd say when an interviewer stops the small talk and says *"walk me through a project you've worked on."* This goes deeper than the behavioral stories: it's architecture, decisions, trade-offs, and your specific ownership.

Each project is **one 45-second answer**. Everything deeper below is for understanding and for the follow-ups, not for memorising.

---

## Why it matters

Behavioral rounds test *how you operate*. Project deep-dives test *whether you actually did the work you claim*. A senior interviewer will pick one thread — "why fixtures over hooks?", "how did you handle test data?", "what broke and how did you fix it?" — and follow it until you either demonstrate real ownership or run out of depth. The candidates who get the 20-24 LPA offer are the ones where every layer has a reason, and every reason names a cost.

---

## Project example

This note *is* the project example. The two projects, straight from the resume:

- **BASES_PLAYWRIGHT (Track 1, Jan 2025 – present):** Playwright, TypeScript, GitHub Copilot Chat, Playwright CLI workflows, Azure DevOps. UI E2E with API-assisted setup/cleanup. AI-assisted workflows (the 30% figure is on the resume but not yet defensible: see TODO(verify) in Weak areas).
- **CIP_LEGACY (Track 2, Nov 2022 – Dec 2024):** Selenium, Java, RestAssured, TestNG, Maven, SQL (Oracle/MySQL), Jenkins. automated regression scenarios.

---

## Answer (say this)

**How to use it:** after your intro, answer only what they ask. They name one project: give that one opening (60-90 seconds), then stop and let them dig. "Walk me through your projects": give the one-line headlines below and ask which to go deeper on. Decisions and costs are NOT in the opening; they are the follow-up layer (see "If they interrupt or probe").

### Headlines (all three, about 25 seconds total)
> "Two automation tracks. Currently Playwright with TypeScript for UI end-to-end automation on a modern cloud application. Before that, enterprise Selenium with Java, RestAssured and SQL validation. Which would you like to go deeper on?"

### Project 1 opening: BASES_PLAYWRIGHT (under 60 seconds)
> "My current project is a Playwright and TypeScript end-to-end suite for a modern cloud analytics application, running in Azure DevOps pipelines. I own the framework: the fixture layer, the Page Object structure, the Playwright config and how tests get their data. Most tests set up their state through API calls, so each UI test starts from a known state instead of clicking through setup. We log in once, save the storage state, and reuse it across tests, so tests don't sign in through the UI every run. One dedicated test covers the login flow itself. I also use GitHub Copilot Chat and Playwright CLI to draft and maintain tests, and I review everything before it goes in."

### Project 2 opening: CIP_LEGACY (under 60 seconds)
> "Before that, for about two years, I worked on an enterprise regression suite on Selenium and Java. It covered UI flows with Selenium WebDriver, API validation with RestAssured, and SQL checks against Oracle and MySQL to confirm the UI action actually saved. It ran on TestNG and Maven, with Jenkins for CI. The framework was a team effort. My area was keeping the parallel run stable. Each thread got its own WebDriver, so tests never shared a browser, and I made sure every driver was torn down after each run, so the thread pool didn't leak. I also replaced hard sleeps with explicit waits, so each step waited on the real condition."

### The bridge between them (the senior signal)

> "Having built in both a legacy Selenium stack and a modern Playwright one, I don't see Playwright as universally better; I see it as better for my context, a greenfield TypeScript product with a team that could adopt it. If I walked into a shop with a mature, stable Selenium grid and a Java team, I'd tell them not to migrate. That's a decision you can only make credibly if you've lived in both. It's the difference between knowing a tool and making tooling decisions, and it's why I choose by trade-off, not habit. That's the signal I want to leave."

---

## Why each piece is there

### BASES_PLAYWRIGHT: what sits behind the answer

**The context:** a Playwright + TypeScript suite for a BASES analytics product. The main scope is UI E2E automation, with Playwright request/API capabilities used for setup, cleanup, and test data control so the UI tests start from a reliable state.

**What I own:** the framework architecture — the fixture layer, API-assisted setup/cleanup, `playwright.config.ts`, the Page Object structure, and CI execution in Azure DevOps.

**The design decisions that matter:**
- **Fixtures over raw hooks** for setup, because they compose and evaluate lazily — a test only pays for the fixtures it actually uses. Cost: a steeper learning curve for someone new to Playwright.
- **Storage-state auth** so tests don't log in through the UI every run. Cost: it creates a coverage gap — the login flow itself is no longer exercised by most tests, so I keep one dedicated UI login test to cover it.
- **Parallel execution and web-first assertions** in CI instead of wasted `waitForTimeout` calls. TODO(verify): confirm what you actually did before you say it.

**AI angle, exactly as built (his own account, 2026-12-23):** two connected agents in VS Code with GitHub Copilot. (1) A QA knowledge agent, my own local setup with GitHub, Azure DevOps, Jira, Figma and Playwright MCP: test case, test data, SQL, API and automation skills; it uploads test cases to Azure DevOps and comments on Jira. (2) A QA automation agent in the BASES Playwright repo: planner, generator and healer skills on Playwright CLI; the healer fixes broken locators and waits in the test code. About 30% efficiency gain on the automation-agent work. Say exactly this. Never claim runtime self-healing selectors in CI or production, never name NielsenIQ developer repos, code or tickets, and do say the review gate: AI drafts go through my review before anything enters the suite.

### CIP_LEGACY: what sits behind the answer

**The context:** a large regression suite for a CIP product. Selenium WebDriver for UI, RestAssured for the API layer, SQL against Oracle/MySQL for backend validation. TestNG as the runner, Maven for the build, Jenkins for CI.

**What I own:** contributed heavily to framework architecture, owned the parallel-execution stability and the flakiness reduction.

**The design decisions that matter:**
- **ThreadLocal WebDriver** for parallel runs, because a shared driver across threads is the classic race condition. Cost: you *must* call `remove()` in teardown or you leak drivers and poison the thread pool. See [Parallel Execution & ThreadLocal](../../03_SELENIUM_JAVA/02_TESTNG/03_Parallel_Execution_And_ThreadLocal.md).
- **Explicit waits only, never mixed with implicit** — mixing them produces unpredictable timeouts. Replaced hard sleeps with Fluent Waits that poll on the real condition. This is what drove the flakiness reduction.
- **POJO serialization with Jackson** for API payloads, using `@JsonIgnoreProperties(ignoreUnknown = true)` so a new field in the response doesn't break every test.

---

## If they interrupt or probe

**Decision answers (only when asked "why"; 30-40 seconds each):**
- **Why fixtures over hooks?** "They compose and only run when a test needs them. The cost is a steeper learning curve for newcomers."
- **Why stored-state login?** "Tests skip the UI login every run. The cost is a coverage gap, so I keep one dedicated UI login test."
- **Why ThreadLocal driver (legacy)?** "A shared driver across threads is the classic race condition. The cost: you must call remove() in teardown or drivers leak."
- **Why Fluent Waits (legacy)?** "They poll the real condition instead of guessing a delay, which is what reduced flakiness. I measured on first attempt, before retries."

### BASES_PLAYWRIGHT

- **"How do you keep it non-flaky in parallel?"** → Every test owns its data through a fixture; no shared mutable state; web-first assertions instead of sleeps. See [Waiting Strategies](../../02_PLAYWRIGHT/01_BASICS/07_Waiting_Strategies.md).
- **"Why Playwright over Cypress here?"** → Multi-tab/context support, strong auto-waiting, parallel execution, and built-in request context for setup/cleanup. See [Tool Selection](../../06_LEADERSHIP_AND_ARCHITECTURE/01_Tool_Selection_Framework.md).
- **"Kubernetes — why does that matter to tests?"** → Rolling deploys can swap the target mid-run; readiness checks and retrying on the right conditions matter. See [Docker & Kubernetes](../../05_PROCESS_AND_TOOLING/03_Docker_And_Kubernetes.md).

### CIP_LEGACY

- **"Walk me through your framework."** → The full answer lives in [Framework Architecture](../../03_SELENIUM_JAVA/06_FRAMEWORK_AND_BUILD/01_Framework_Architecture.md) — describe it as decisions with costs, not a layer diagram.
- **"How did you validate the database?"** → JDBC queries checking that the UI action actually persisted correctly, orphan detection with joins. See [SQL For Testers](../../03_SELENIUM_JAVA/05_SQL_AND_DB/01_SQL_For_Testers.md).
- **"How did you know flakiness was actually fixed?"** → Measured first-attempt pass rate, not after-retry. Reproduced under stress before claiming a fix. See [Test Flakiness Mastery](../../04_TEST_ENGINEERING/01_Test_Flakiness_Mastery.md).

---

## Common interview Q&A

**Q: "Which project are you most proud of?"**
The legacy flakiness work: it was the harder engineering problem and I can explain the cause and the fix. Then the Playwright framework as the modern work. No CI time number: none is verified.

**Q: "What would you do differently?"**
Have a real answer. *"On the legacy side I abstracted too early — built page objects before I knew the right shape. I'd wait until the third repetition now."* (Ties to your failure story.)

**Q: "What was the hardest bug you found?"**
The data-collision flakiness: intermittent reds with no code change, root-caused to tests sharing data under parallel scheduling. Fixed structurally, not with retries.

**Q: "How big was the team? What was your role in it?"**
Be precise about "I" vs "we". You *contributed to* the legacy framework; you *own* the Playwright framework design. Never inflate — the resume dates make role claims checkable.

---

## Weak areas to watch

- **Don't blur the two stacks together.** Keep them cleanly separated by date and tool. The interviewer has your resume timeline open.
- **Don't claim sole ownership of the legacy framework.** You contributed and owned specific areas (parallel stability, flakiness). "We" for the framework, "I" for your slice.
- **Every decision needs a cost.** "I used fixtures" is junior. "I used fixtures over hooks, and the cost is a steeper learning curve" is senior.
- **Keep AI honest.** Test drafting, locator refinement, maintenance support. Say the 30% only if you can state what it was measured against. Never runtime self-healing selectors in CI or production. The two agents (knowledge agent; automation agent whose healer fixes locators and waits in test code) are real and on the resume: be ready to explain how each works, what it cannot do, and what the 30% was measured against.
- **Metrics stay pinned to their track.** Flaky-test reduction and regression scenarios are legacy. 90% coverage is NielsenIQ overall.
- **TODO(verify): the 30%.** It is on the resume; the notes cannot say what it was measured against. Decide: back it with a baseline you can state, or remove it from the resume and profiles.
- **TODO(verify):** the cause of any CI speed-up (parallel execution, web-first assertions) is not in the verified metrics table. Confirm it is exactly what you did before you say it aloud. If it isn't, say only the number.

---

## Key takeaway

> **Two projects, told as decisions with costs — and the bridge sentence that says you can choose between them.** The deep-dive isn't testing whether you can list what you used; it's testing whether every layer had a reason. The one line that seals the senior title: *"I've built in both, so I know where each actually fits."*
