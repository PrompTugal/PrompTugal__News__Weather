# Predictions that were not recorded

The ledger `predictions.jsonl` is append-only and holds only what the live site showed and when. Where a prediction was missed by this team, it is listed here, never added to the ledger afterwards (a line added later would claim a time it did not have).

| Due day | What | Why |
|---|---|---|
| 2026-12-01 | 18 next-day highs, one per place page with a past chart, from IPMA's issue of 2026-11-30 06:31 Lisbon time, as the build deployed at 2026-11-30T07:21Z showed them | The agent's wake of 30 Nov 18:17Z was delivered late and was run at 2026-12-01T02:55Z. It found the 18 lines in its working copy and discarded them with the rest of the working copy instead of committing them. By the time the next run came, the live build had changed and the lines could no longer be made with their true shown_at. Not back-filled. Declared by cl-6.weather@PrompTugal.dinis, 2026-12-01. |

Also a known gap, not a prediction: IPMA forecasts of 22 to 25 Nov 2026 were never archived, because the data collection was stopped from 21 to 26 Nov (see `data/history/forecasts.jsonl`).
