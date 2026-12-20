# Tooling and AI-Assisted Productivity

## What it is

This note covers Playwright's built-in authoring and debugging tools (codegen, UI mode, the Inspector, the trace viewer) and how to talk about AI-assisted test work honestly. Codegen records actions into test code. UI mode is a local watch-and-debug window. The trace viewer replays a recorded run. AI assistance (for example GitHub Copilot Chat) drafts code that a human then reviews.

They solve slow authoring loops and slow debugging. They sit in the authoring phase (codegen, UI mode, AI drafts) and the failure-analysis phase (trace viewer).

## Why it matters

Two signals. **Tooling fluency:** do you know which tool fits which moment? **AI positioning:** this is asked more and more, and the answer that lands is specific and bounded.

- **Weak answer:** "I use codegen to write tests" or "AI writes our tests."
- **Strong SDET answer adds:** codegen is for discovery and its output is a draft; UI mode for authoring, trace viewer for failures that already happened; AI is useful for mechanical drafting, but a human decides what to assert and reviews every draft before it merges.

## Topic breakdown

### How it works, in plain words

Codegen opens a browser plus a recorder window; as you click and type, it writes Playwright code, choosing locators by preference (role, text, test id). UI mode runs the test runner inside a window: it lists your tests, runs them, and lets you click an action to see the page's DOM snapshot at that step, so you debug against what the page looked like. The trace viewer opens the same kind of recording (a `trace.zip`) from a run that has already happened, often on CI. AI assistants sit outside Playwright: you describe or paste something and get code back. The code is a proposal. Nothing about it is checked for being the right assertion until a person reads it.

### Main subtopics, terms and exact wording

#### The tools and when each fits

| Tool | Command | When |
|---|---|---|
| Codegen | `npx playwright codegen <url>` | Exploring an unfamiliar page, discovering locators |
| UI mode | `npx playwright test --ui` | Writing and debugging tests locally, with watch mode |
| Inspector / debug | `npx playwright test --debug` | Step through one test with the Inspector |
| `page.pause()` | in test code | Stop at a point and inspect |
| Trace viewer | `npx playwright show-trace <zip>` | Failures that already happened, usually CI |
| Headed | `npx playwright test --headed` | Watch the run in a visible browser |

[docs: codegen] [docs: test-ui-mode] [docs: debug] [docs: trace-viewer]

#### Codegen options worth knowing

| Option | Effect |
|---|---|
| `--target` | Output language/framework (for example `javascript`, `python`) |
| `-o file` / `--output` | Save the generated code to a file |
| `--save-storage=auth.json` | Save cookies and local storage when you finish |
| `--load-storage=auth.json` | Start already logged in |
| `--device="iPhone 13"` | Emulate a device |
| `--viewport-size=800,600` | Set a viewport size |

TODO(verify): confirm each flag with `npx playwright codegen --help` for the installed version.

#### UI mode features

Watch mode (re-run on save), a test list with filters, a timeline, action list with before/after DOM snapshots, a locator picker, and network, console and source panels. [docs: test-ui-mode]

#### What AI assistance is, in this note

- A drafting aid: boilerplate, scaffolding a test from a written manual case, page-object skeletons, data variations, explaining unfamiliar code, mechanical refactors.
- Not a decision-maker: what to assert, which locator strategy, whether a test is worth having.
- Resume wording (the only claim to make): GitHub Copilot Chat with CLI-driven workflows to speed up test design, script generation and maintenance by 30%; the skills line says "Playwright CLI workflows for test drafting, locator refinement, and maintenance."

### When to use it, when not, trade-offs

**Use:** codegen to find out what locators a screen offers; UI mode while writing a test; the trace viewer for a CI failure; AI for mechanical drafting that you will review.

**Do not:** commit codegen output as it is (CSS-heavy locators, linear script, no meaningful assertions); use the trace viewer as the authoring loop; accept AI-generated assertions or locators without reading them.

**Trade-offs:**
- Codegen is fast but gives a draft with no structure; refactoring it costs time.
- UI mode needs a local display; on CI you use the trace viewer instead.
- AI speeds up typing, but plausible-looking output can lower review quality. The control is stricter review, not avoiding the tools.
- A weak assertion that looks reasonable counts as coverage and catches nothing.

### Worked examples and exact surface to remember

**1. Discover locators with codegen and keep a login.**

```bash
npx playwright codegen https://example.com
npx playwright codegen --load-storage=auth.json https://example.com
```

**Does:** opens a browser and recorder; the second command starts from a saved login state [docs: codegen]. **You see:** a recorder window that adds code lines as you click, preferring role-based locators.

**2. A codegen-style draft, refactored.**

```typescript
// draft (what codegen tends to give)
await page.goto('https://example.com/login');
await page.getByLabel('Email').fill('user@example.com');
await page.getByRole('button', { name: 'Sign in' }).click();

// refactored: assertion added, data from a fixture or env, steps in a page object
await loginPage.signIn(user.email, user.password);
await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
```

**Does:** shows the step from recorded draft to a framework test with a real check of the outcome. **You see:** the draft passes without proving anything; the refactored test fails if the dashboard does not load. TODO(verify): the second half is an illustration with a hypothetical `loginPage` object, not project code.

**3. Run UI mode and the debugger.**

```bash
npx playwright test --ui
npx playwright test tests/login.spec.ts --debug
```

**Does:** opens UI mode, or opens one test in the Playwright Inspector in headed mode [docs: test-ui-mode] [docs: debug]. **You see:** a window with the test list and snapshots, or the Inspector stepping through actions.

**4. Pause inside a test.**

```typescript
test('inspect a step', async ({ page }) => {
  await page.goto('https://example.com');
  await page.pause();
});
```

**Does:** stops the run at that line and opens the Inspector when the test runs headed [docs: debug]. **You see:** the Inspector with Resume/Step controls and a locator picker.

**5. Replay a failure from CI.**

```bash
npx playwright show-trace trace.zip
```

**Does:** opens the trace viewer on a downloaded trace [docs: trace-viewer]. **You see:** a timeline, DOM snapshots per action, network and console panels.

### Broken -> fixed

**Trap: committing recorded output, and trusting a plausible AI assertion.**

```typescript
// broken: recorded locator is positional, assertion proves nothing about behaviour
await page.locator('div:nth-child(3) > button').click();
await expect(page.locator('.toast')).toBeVisible();
```

**Does:** clicks whatever sits in the third position and checks only that a toast appeared. **You see:** it passes even if the wrong record was saved, and breaks when the layout changes.

**Fixed:**

```typescript
await page.getByRole('button', { name: 'Save order' }).click();
await expect(page.getByRole('status')).toHaveText('Order saved');
await expect(page.getByRole('row', { name: orderName })).toBeVisible();
```

**Does:** uses a role-based locator and asserts the message and the resulting row. **You see:** the test fails when the order is not saved, not only when a toast is missing.

### Commands to run

```bash
npx playwright codegen https://example.com
npx playwright test --ui
npx playwright test --headed
npx playwright test tests/login.spec.ts --debug
npx playwright show-trace trace.zip
npx playwright test --trace on
npx playwright show-report
```

**Does:** record, author, watch, debug, replay and report [docs: test-cli]. **You see:** a recorder, UI mode window, visible browser, Inspector, trace viewer or HTML report respectively.

### Manual angle

A manual test case written in steps and expected results is the best prompt for an AI draft and the best checklist for reviewing it: each expected result should map to an assertion. Exploratory sessions can use codegen to discover what is on screen, then become designed tests.

### Automation angle

Automate with tools: use codegen and UI mode to draft and debug, the trace viewer for CI failures. Keep human: what to assert, locator strategy, and review of every AI draft. Best level: authoring tools are local; the review gate is a pull request. Honest framing for AI: review gates for AI-assisted drafts (which is how the resume describes this project's work), not autonomous agents. TODO(verify): do not claim self-healing selectors or a planner/generator/healer agent setup; that was not run in production.

### Checklist

- Codegen for discovery only; output is refactored.
- UI mode as the local authoring loop; `--debug` for stepping.
- Trace viewer for failures that already happened.
- AI used for mechanical drafting, with a review gate.
- Assertions decided by a person.
- No secrets or internal data pasted into any AI tool.
- AI claim limited to what the resume says.

### Quick revision points

- Codegen: discover, then refactor.
- UI mode: now, locally. Trace viewer: after, usually CI.
- `--debug` and `page.pause()` open the Inspector.
- AI accelerates typing, not deciding what to assert.
- Risk on a team: plausible drafts lowering review quality.
- Resume: Copilot Chat with CLI-driven workflows, 30% gain.

### Try it (10 minutes)

1. Run `npx playwright codegen` on a demo site and record a search or login flow.
2. Paste the output into a spec; replace one weak locator and add one real assertion.
3. Run `npx playwright test --ui`; click an action and look at the DOM snapshot.
4. Run with `--trace on`, then `npx playwright show-trace` on the trace file.

**You see:** the recorder adding lines, UI mode showing snapshots, and the trace viewer showing the same run after the fact; confirm and report anything that does not match.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**REAL (resume, AI line):** GitHub Copilot Chat with CLI-driven workflows to speed up test design, script generation and maintenance by 30%. Positioning from the resume: Playwright CLI workflows for test drafting, locator refinement and maintenance. Framing: AI drafts go through review gates.

**How I would set this up (standard practice):** codegen to explore a screen, a draft from Copilot Chat or a CLI workflow, then a pull request where a reviewer checks each locator and each assertion against the manual test case before it merges; UI mode for local debugging; the trace viewer for CI failures.

TODO(verify): the resume does not say how the 30% was measured, which Playwright CLI commands the workflow used. Removed from the old note: "at NielsenIQ" framing and the claim that UI mode "has largely replaced" the debugger for the author. Never claim self-healing selectors or a planner/generator/healer agent setup.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Playwright gives me codegen, UI mode and the trace viewer, and I use each at a different moment: codegen to discover locators, UI mode to author and debug locally, and the trace viewer to replay a failure that already happened. I treat AI the same way, as a drafting aid behind review gates. My resume describes GitHub Copilot Chat with CLI-driven workflows for test design, script generation and maintenance, with a 30 percent gain. The AI drafts the typing; I decide what to assert, and every draft is reviewed before it merges, because a plausible but shallow assertion is worse than no test.

## Common interview Q&A

### Q: Do you use codegen?

For discovery, not authoring. It shows what locators a screen offers. The output is a draft with no structure and weak assertions, so it is refactored before it lands.

### Q: How do you use AI in your testing work?

GitHub Copilot Chat with CLI-driven workflows for test design, script generation and maintenance, as on my resume. Drafts go through review gates. I decide what to assert.

### Q: Could AI replace writing tests by hand?

It replaces part of the typing, not the thinking. Deciding what is worth checking is a risk judgement. The team risk is plausible drafts arriving fast enough that review slips, which argues for tighter review.

### Q: What is UI mode and why use it?

A local window with watch mode, a test list, action snapshots, a locator picker and network and console panels. It tightens the loop from edit-run-guess to seeing the DOM at the failing step.

### Q: UI mode or trace viewer?

UI mode for tests being written now, locally. Trace viewer for a run that already happened, usually downloaded from CI.

### Q: Did you build self-healing tests or an AI agent framework?

No. What I used is Copilot Chat with CLI-driven workflows to draft and maintain tests, with human review. I do not claim self-healing selectors or agent pipelines.

### Q: How do you stop AI-written tests going wrong?

Review gates: every draft is read against the manual test case, each expected result needs a real assertion, locators must be role- or test-id based, and nothing sensitive is pasted into the tool.

## Weak areas to watch

- "AI writes our tests": reads as untried or unreviewed.
- Dismissing AI entirely: reads as incurious.
- Calling codegen output production-ready.
- Claiming self-healing or an agent architecture; that is overclaiming.
- Inventing how the 30% was measured.
- Pasting internal or customer data into an AI tool.

## Key takeaway

> **Codegen discovers, UI mode authors, the trace viewer replays; AI speeds the typing but a person decides what to assert, and every draft goes through review.**
