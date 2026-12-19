# Two reproducible tests for planning teams

Can a change in travel-time precision make a delivery late? How much does a holiday adjustment change a simple electricity demand forecast? Each archive contains Python code, instructions and expected outputs. Both tests were rerun locally. Independent replication is welcome.

[Propose a joint test](https://github.com/frontier-by-barbier/.github/issues/new?template=collaboration.yml) · [Verify the downloads](SHA256SUMS)

## Travel time at a delivery deadline

[Download Routing-review.zip](Routing-review.zip) · [Source instances](https://www.sintef.no/globalassets/project/top/vrptw/solomon/solomon-100.zip)

Run `python3 -I -B check.py solomon-100.zip` after extraction. Compare the first stop where the two clocks disagree on feasibility.

| Modified receiving route | Stop | Inclusive deadline | Truncated per arc | Euclidean, displayed to six decimals |
| --- | ---: | ---: | ---: | ---: |
| R111 | 70 | 198 | 197.7 | 198.026868 |
| R205 | 38 | 474 | 474.0 | 474.007936 |
| RC101 | 91 | 197 | 197.0 | 197.170527 |

The test deliberately changes three [reference plans](https://www.sintef.no/projectweb/top/vrptw/100-customers/). It covers only the receiving routes. The two clocks model different rules. These examples establish neither a routing record nor a defect in a solver.

## German grid load on holidays

[Download Energy-review.zip](Energy-review.zip) · [Open Power System Data, 2020-10-06](https://data.open-power-system-data.org/time_series/2020-10-06)

Save the [hourly CSV](https://data.open-power-system-data.org/time_series/2020-10-06/time_series_60min_singleindex.csv) as `opsd.csv` beside `test.py`. Run `python3 -I -B test.py` and compare the input hash and output with the archived report. Both packages require Python 3.10+ and use the standard library.

| Predictor trained on 2015–2018 | Mean absolute error in MW across 8,760 hours in 2019 |
| --- | ---: |
| Load one week earlier | 2,558.00 |
| Weekly lag with month, weekday and hour correction | 2,510.08 |
| Additional calendar adjustment | 1,894.26 |

This retrospective test uses archived data that may include revisions. It does not establish live forecasting performance. The bridge-day subset covers just three days. A useful next test would freeze the method before evaluating a different series.

## Work with FRONTIER

For a scoped pilot, specify one public instance, a reference method and the decision the comparison should inform. We can discuss an independent rerun, a discrepancy report and a walkthrough. Please keep private data and commercial terms out of public issues.

Developed with assistance from OpenAI Codex. The source datasets remain with their providers.
