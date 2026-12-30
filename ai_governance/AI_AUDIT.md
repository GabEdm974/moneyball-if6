# AI_AUDIT – "Catch & Correct" report (at least 4 real flaws, at least 1 per student)

Only flaws we actually found and fixed. Owners to confirm / complete the "found by" field.

## Flaw 1 – Tree models systematically under-priced the newest season
- **Found by:** _name_
- **AI output:** the first XGBoost / gradient-boosting models used `season` as a plain feature with log10(value) as target.
- **Problem (root cause):** market values inflate over time (median ×2.3 since 2012). Trees cannot extrapolate beyond
  the training seasons, so every prediction for the test season was too low: mean bias −0.047 log10 (≈ −10 %).
- **Fix:** `Detrended` wrapper (`src/features.py`) – a linear trend of log-value on season is learned on the training
  seasons only, the model is fit on the detrended target, and the trend is added back at prediction time.
  Same XGBoost settings on the test season: bias −0.047 → −0.008, RMSE 0.237 → 0.233
  (0.219 after tuning, notebook 03).
- **Version update:** v0.1 → v0.2 (notebook 03, sections 1–2)

## Flaw 2 – Back-test conclusion confounded by age
- **Found by:** _name_
- **AI output:** a quintile chart of next-year value change by undervaluation ratio, read as a test of the model.
- **Problem (root cause):** the "undervalued" players are on average older, and older players lose value every year
  regardless of performance (age alone: correlation −0.49 with next-year change). The chart mixed the two effects.
- **Fix:** OLS regression of the 1-year log change on the log ratio, controlling for age, age², current value and
  league. Result: coefficient 0.007, p = 0.69 → no evidence that the ratio predicts price moves. We changed the
  conclusion and the app text accordingly (price reference, not a trading signal).
- **Version update:** v0.2 → v0.3 (notebook 03, section 7)

## Flaw 3 – App compared current performance with stale market values
- **Found by:** _name_
- **AI output:** the app used each player's latest known valuation as "market value now".
- **Problem (root cause):** for some players the latest valuation dated from 2022, so the "undervalued" verdict compared
  2025/26 performance with a 3-year-old price.
- **Fix:** only players whose latest valuation was published on or after 1 Sept 2025 are scored (`src/train.py`).
- **Version update:** app v1.1

## Flaw 4 – EDA conclusion on age contradicted the data
- **Found by:** _name_
- **AI output:** the EDA notebook stated that "value peaks around 24-27, then falls".
- **Problem (root cause):** the text was written from general football knowledge, not from our numbers. The median
  value by age is flat (≈2.5 M€) from 19 to 27, falls from 28, and is highest at 17-18 (4 M€ at 18, only 267
  player-seasons): a selection effect, because only exceptional teenagers get 450+ league minutes.
- **Fix:** conclusion rewritten from the table of medians by age (notebook 01, section 5).
- **Version update:** EDA v1.1

## Flaw 5 – Value breakdown in the app did not add up to the predicted value
- **Found by:** Gabriel Edmond
- **AI output:** the "Why this value?" chart (TreeSHAP contributions grouped by feature family) generated for `app/app.py`.
- **Problem (root cause):** multiplying the displayed factors for Aaron Ramsdale gave about €17.9M instead of the €19.7M
  predicted. The AI-written grouping left out the `season` feature, so its contribution (about ×1.13 for this player,
  close to ×1 for Kylian Mbappé, which is why the first check looked right) was silently dropped. The same function also
  rebuilt the row with `to_dict()`, which turned a missing categorical value into a float column and made the
  encoder crash for players with a missing field (e.g. preferred foot).
- **Fix:** the season contribution is now part of the baseline ("typical player 2025/26"), and the row is passed as a
  one-row slice of the original DataFrame so column types are kept. Checked on all 4,671 players: baseline × factors
  equals the prediction (maximum relative gap 7e-6). The remaining gap a reader sees comes only from rounding the
  factors to 2 decimals, which is now stated under the chart.
