# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Datetime filter respected | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | lookup unique | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | no join expansion | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | positive hours | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | fare totals reconcile | Record actual value, expected condition and evidence; pass/fail/blocked |
| T6 | five manual duration checks | Record actual value, expected condition and evidence; pass/fail/blocked |
| T7 | ≥100 trips/group | Record actual value, expected condition and evidence; pass/fail/blocked |
| T8 | cannot claim profit or driver net earning. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `pickup_zone,time_band,trip_count,sum_fare_usd,occupied_hours,fare_per_occupied_hour,avg_fare_usd` (unsupported optional values null with reason). |
| A4 | Heatmap of supported zone/time groups and ranked rate vs volume chart with counts. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three dispatch investigation candidates with sample size and fare/hour; specify empty mileage, queue time, costs and demand evidence required before operational decision. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.