# PROMPT_LOG – High-stakes AI interactions (4–6 entries, at least 1 per student)

For each entry: the decision area, the prompt and its constraints, what the AI produced, and how we verified or changed it.

---

## Entry 1 – Topic and target definition (Gabriel Edmond)
- **Date:** 2026-12-09 – **Tool:** Claude
- **Decision area:** problem definition, leakage prevention
- **Prompt (summary):** our first topic (credit default) was judged too classic; asked for more original finance-related
  topics with public data and an app deliverable by Friday; chose "Moneyball" (performance-based player valuation).
- **Constraints given or accepted:** one row per player-season; features only from the season's own matches and the
  previous season; target = market value published *after* the season; **no market-value feature**; temporal split.
- **AI output (summary):** `src/build_dataset.py`, `src/features.py`, three notebooks, `app/app.py`.
- **Our verification / changes:** checked that the 2025/26 season has no post-season valuation yet and is excluded from
  training; checked the bias column per model, which revealed the inflation problem (AI_AUDIT flaw 1).
- **Weakness of this entry:** the first request was under-specified ("give me other ideas"); the constraints above were
  added afterwards.

## Entry 2 – Data preparation and split (Ayyoub Benqasim)
- **No entry submitted** by Ayyoub Benqasim by the submission date.

## Entry 3 – Model selection and tuning (Hugo Dussart)
- **Date:** 2026-12-30 – **Tool:** ChatGPT
- **Author:** Hugo Dussart (module owner). The review was run from Arthur Vanlaeres's ChatGPT account.
- **Decision area:** XGBoost hyperparameters, temporal validation, detrending and interpretation of the back-test.
- **Prompt:** "Review notebook 03 and the final training script. Compare the validation results of standard and detrended XGBoost, check the selected hyperparameters and the temporal split, and assess whether the undervaluation ratio predicts next-year market-value changes once age, current value and league are controlled for. Identify any misleading conclusions and support the review with the actual notebook outputs and data, without inventing results."
- **Constraints applied:** use only the submitted code, executed notebook outputs and dataset; no retraining or tuning on the held-out test season; distinguish association from causation and a price reference from a predictive trading signal.
- **AI output:** the validation table shows log10 RMSE improving from 0.223 to 0.221 and mean bias from −0.034 to −0.011 with detrending at the initial XGBoost settings. The validation grid favors max_depth = 8, learning_rate = 0.03 and n_estimators = 800 (RMSE 0.220). The saved age-adjusted back-test reports a log-ratio coefficient of 0.0072 (p = 0.69, n = 2,908); it does not establish a predictive effect.
- **Verification / changes:** checked the selected parameters against `src/train.py` and independently counted 47,536 labeled training, 4,382 validation and 4,458 test records (56,376 in total). Rebuilt the 2023/24 to 2024/25 player join from the submitted CSV: 2,908 matched players, with Pearson correlation −0.492 between age and next-year log-value change. The saved regression output matches this sample size. The existing detrended XGBoost and OLS correction were reviewed, not changed (see AI_AUDIT flaws 1 and 2). The final saved test results are RMSE 0.219, R² 0.894 and median absolute percentage error 31.37%.
- **Limits:** the regression and model fitting were not rerun for this follow-up; their numerical outputs were read from the executed notebook and saved metrics file. The review also found that notebook 03 picked the model for the error analysis by its test RMSE; this was fixed (see AI_AUDIT flaw 7). A non-significant coefficient is not proof of no effect.

## Entry 4 – Application and interpretation (Arthur Vanlaeres)
- **Date:** 2026-12-30 (follow-up review of an earlier project discussion) – **Tool:** ChatGPT
- **Decision area:** what the app claims, data freshness, and robustness of user inputs.
- **Prompt (summary of actual interactions):** I asked whether Moneyball really used current player values and current-season statistics rather than an older season snapshot. I then requested both live statistics and regularly recalculated Moneyball estimates, with an architecture for the two data flows. On 30 December I asked ChatGPT to inspect the submitted archive and help document a technical application review.
- **Constraints applied in the review:** distinguish the existing 2025/26 snapshot from a live-data architecture; keep the trained model and its predictions unchanged; verify findings against the actual code and processed data.
- **AI output (follow-up review):** identified the static 2025/26 data snapshot, verified the market-value date filter, and found that the simulator permitted European-cup minutes to exceed total minutes.
- **Verification / changes:** the input table contains 4,695 eligible season records before the date filter; 24 have valuations before 1 September 2025. All 4,671 scored players pass the date filter. The simulator was corrected to cap European-cup minutes at the smaller of 1,500 and the total minutes, rounded down to the 30-minute input step. The correction was tested against all 4300 possible combinations of the two sliders (see AI_AUDIT flaw 6).
- **Limits:** no live data integration has been implemented in this submitted version. The reported valuations are model estimates from the available season snapshot, not real-time prices or guaranteed transfer fees. The original request did not define a data provider or refresh frequency.

## Entry 5 – Checking the app's value explanation (Gabriel Edmond)
- **Date:** 2026-12-11 – **Tool:** Claude
- **Decision area:** whether the explanation shown to the app user is correct (interpretation of the model)
- **Prompt:** "In 'Why this value' we don't find the estimated value when we do the calculation: for Aaron Ramsdale we get
  €17.86M, why?" (asked after multiplying the factors shown in the app by hand), followed by "I don't understand what
  you fixed, the values in the app are the same."
- **AI output:** traced the gap to the `season` feature, whose TreeSHAP contribution was missing from the feature groups,
  and to a type problem when rebuilding the player row; rewrote the baseline and checked the decomposition on all
  4,671 players.
- **Our verification / changes:** recomputed Ramsdale by hand on the live app after the fix (€3.0M × factors ≈ €19.9M vs
  €19.7M predicted; the gap is rounding); asked for the reboot of the deployed app because the first fix was not yet
  online; the remaining rounding gap is now stated under the chart (AI_AUDIT flaw 5).
- **Weakness of this entry:** the first explanation of the fix was too technical; the check only became convincing once
  it was redone on the deployed app with the displayed numbers.

