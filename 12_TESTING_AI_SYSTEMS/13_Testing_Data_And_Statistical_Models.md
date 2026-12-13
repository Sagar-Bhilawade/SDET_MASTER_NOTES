# Testing Data And Statistical Models (R / DS Pipelines)

> This note is about **classic data-science models** (statistical, forecasting, classification,
> regression) that run as code and produce a report. Not LLMs — that is notes 01–12.
> Honest framing: this is **studied knowledge, not yet hands-on**. My real base is UI/API
> automation, SQL reconciliation and CI gates. I map each idea to what I already do, and I do not
> claim model-testing experience until I have done it on a real pipeline.

## 1. What it is

A data model takes input data, runs calculations (often R or Python), and produces numbers or a
report. Testing it is different from testing a UI because there is usually **no single exact
expected output** — the result depends on data, statistics and sometimes randomness.

So I do not ask "does the button work". I ask four questions:

1. Is the **input data** valid?
2. Is the **code** doing what the author intended, repeatably?
3. Is the **model** good enough (quality metrics) and not worse than before?
4. Does the **report** show what the model actually produced?

## 2. Why it matters in interviews

Data and ML quality is a growing QA area. A candidate who says "I only test the UI" sounds
narrow here. A strong answer shows the layers below, names the oracle problem, and ties each layer
to something concrete (tolerances, golden outputs, release gates) — and is honest about what is
learned vs done.

## 3. 30-second answer

"I test a data model in layers. First validate the input data — schema, nulls, ranges, drift.
Then unit-test the transformation code and keep golden input/output pairs with a numeric
tolerance and a fixed seed. Then check model quality with the right metrics and compare against
the previous version as a release gate. Finally reconcile the report numbers against the source
data. The oracle problem — no exact expected value — is solved with tolerances, properties and
baselines, not exact equality."

## 4. 2-minute answer

**The oracle problem.** For a UI test the expected value is obvious. For a model it is not.
The ways around it:

| Technique | Idea |
|---|---|
| **Golden / regression output** | Run a fixed input, save the output once a human has accepted it, compare future runs with a tolerance |
| **Reference implementation** | Recompute the same number a second, independent way (SQL, Python, spreadsheet) and compare |
| **Properties / invariants** | Things that must always hold: shares sum to 100%, no negative counts, totals equal the sum of parts |
| **Metamorphic testing** | Change the input in a way where the direction of change is known; check the output moves that way |
| **Baseline comparison** | New model must not be worse than the previous version or a simple baseline |

**Layer 1 — input data validation.** Schema and types, null rate, value ranges, duplicates,
referential integrity, row counts versus the previous load, and distribution shift. In R:
`pointblank`, `validate`, `assertr`. In Python: Great Expectations, pandera. This is the same
mindset as my SQL reconciliation and orphan-row checks, applied before the model runs.

**Layer 2 — code and pipeline tests.** Unit tests on each transformation function. In R this is
`testthat` (`test_that`, `expect_equal` with `tolerance`). Randomness is pinned with `set.seed`
so a run is repeatable. Dependencies are pinned (`renv`) so a package update does not silently
change numbers.

**Layer 3 — model quality.** The metric depends on the model type:

| Model type | Typical checks |
|---|---|
| Classification | accuracy, precision, recall, F1, ROC-AUC, confusion matrix |
| Regression | MAE, RMSE, R², MAPE |
| Forecasting | backtesting on past periods, error by horizon |
| Any | performance **per segment**, not only the overall average |

Traps: **data leakage** (test data leaked into training makes scores look great), **overfitting**
(good on train, poor on new data), and **imbalanced classes** (95% accuracy that predicts only the
majority class).

**Layer 4 — behaviour and robustness.** Edge inputs (empty, single row, all-null column, extreme
values), invariance (irrelevant change must not move the output), and slice testing.

**Layer 5 — drift and monitoring.** Input drift and concept drift over time, measured with
PSI or the KS test. A model that was right last quarter can be wrong now with no code change.

**Layer 6 — the report.** Reconcile every headline number against source data, check totals and
rounding, and check labels, units and filters. A correct model with a wrong report is still a
wrong deliverable.

**What I must not do:** assert exact floating-point equality (`==`) on model output, or accept a
golden file without a human confirming the numbers were right the first time.

## 5. Where RStudio fits (and where it does not)

- **RStudio is the editor and runner, not the test method.** It is where I explore the code and run
  things by hand. In a Kubernetes pod it is usually RStudio Server in the browser.
- **Real tests run without RStudio.** If the repo is an R package, tests live in `tests/testthat/`
  and run with `devtools::test()` or `testthat::test_dir()`. From a terminal or CI:
  `Rscript -e "testthat::test_dir('tests/testthat')"`.
- **Automation can also be language-neutral.** A pytest or Playwright-style runner can call
  `Rscript`, then compare the output CSV against a golden file with a tolerance. That fits my
  existing SDET stack and runs in the same CI as everything else.
- **Order I would work in:** explore in RStudio → write `testthat` tests and data validations →
  run them headless with `Rscript` → wire into CI with a threshold gate.

## 6. Real project example (honest)

- **What I have done that transfers:** SQL reconciliation and orphan checks, API and DB validation,
  CI feedback gates, and large regression suites. Those are Layers 1, 2 and 6 in a different
  language.
- **What I have not done:** evaluating a statistical model's quality metrics or drift on a
  production pipeline. I would say so, then explain how I would start: validate inputs, build a
  golden regression set, add tolerance-based comparison, and gate on the previous version.
- No metrics from this area go on a resume until I have run it for real.

## 7. Common interview Q&A

**Q1. How do you test a data model when there is no exact expected output?**
Tolerance-based golden outputs, an independent recomputation, invariants such as totals and ranges,
and a comparison with the previous version. Exact equality is the wrong tool.

**Q2. What is data leakage?**
Information from the test set getting into training, so scores look better than real performance.
I check how the split was done, especially for time-based data.

**Q3. Accuracy is 95%. Is the model good?**
Not necessarily. If one class is 95% of the data, a model that always predicts it scores 95%.
I look at precision, recall and the confusion matrix per class.

**Q4. How do you make a run repeatable?**
Fixed seed (`set.seed`), pinned package versions (`renv`), pinned input snapshot, and tolerance on
comparisons.

**Q5. What is metamorphic testing?**
When I cannot predict the exact output, I change the input in a known way and check the output
changes in the expected direction, for example raising a quantity must not lower a total.

**Q6. How would you automate this in CI?**
Data validations and `testthat` tests run headless with `Rscript`; model metrics are compared with
the last accepted version; the build fails if a metric drops past an agreed threshold.

**Q7. Have you done this?**
Honest answer: "I'm building this skill on an R-based model pipeline. I have the validation and
reconciliation side from SQL and API testing, and I'm adding model-quality checks."

## 8. Weak areas to watch

- Using `==` on floating-point numbers instead of a tolerance.
- Blessing a golden file without checking the numbers were correct.
- Looking only at the overall average and missing a bad segment.
- Treating "tests pass" as "model is right" — tests only prove what they check.
- Overclaiming: do not say "I tested ML models" until it is true.

## 9. Key takeaway

> There is no exact expected value, so I use tolerances, invariants, baselines and reconciliation,
> and I put the checks in a headless CI gate. RStudio is where I explore; `Rscript` and CI are where
> I test.

## 10. Quick revision

- Four questions: input valid? code repeatable? model good enough? report matches?
- Oracle problem answers: golden + tolerance, second implementation, invariants, metamorphic, baseline.
- R tools: `testthat`, `pointblank` / `validate` / `assertr`, `renv`, `set.seed`.
- Metrics by type: classification (precision/recall/F1/AUC), regression (MAE/RMSE), forecasting (backtest).
- Traps: leakage, overfitting, imbalance, floating-point equality.
- Drift: PSI and KS test.
- Recall drill: read → close → say the 30-second answer, then the six layers out loud.
