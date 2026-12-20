![Haz. Python, JavaScript and applied machine learning. A train crosses the city at dusk.](assets/after-hours.svg)

I’m **Haz**. I build browser tools for studying and cleaning up spreadsheets. Your data stays on your device.

<p align="center">
  <a href="https://hazfr21.github.io/flowith/"><img width="49%" src="assets/flowith.svg" alt="Open Flowith, a study planner with a focus timer"></a>
  <a href="https://hazfr21.github.io/datamedic/"><img width="49%" src="assets/datamedic.svg" alt="Open DataMedic, a spreadsheet toolkit with a colour-coded row map"></a>
</p>

### [Flowith](https://github.com/hazfr21/flowith) &nbsp; [![Flowith checks](https://github.com/hazfr21/flowith/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/hazfr21/flowith/actions/workflows/tests.yml)

Open **Calendar** or press **C** to plan study sessions and breaks. The timer switches between rounds automatically and rings until you dismiss it. You choose which study rounds to log.

[Open the timer](https://hazfr21.github.io/flowith/) · [Sample forecast](https://hazfr21.github.io/flowith/demo.html) · [Python model](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py)

<details>
<summary><b>Does the weekday help predict study time?</b></summary>

It did on a synthetic nine-week log with a built-in weekly pattern. For each of the last 28 days, Flowith used only earlier days to predict that day’s study time.

| Method | Average absolute error |
| --- | ---: |
| Weekday model | **18.28 min** |
| Seven-day average | 34.08 min |

A different study routine could change the result. Flowith repeats the comparison on each log and keeps the simpler average if it ties or wins.

[Explore the original chart](focus.svg) · [See the forecasting tests](https://github.com/hazfr21/flowith/blob/main/test_analyze.py)

</details>

### [DataMedic](https://github.com/hazfr21/datamedic) &nbsp; [![DataMedic checks](https://github.com/hazfr21/datamedic/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/hazfr21/datamedic/actions/workflows/checks.yml)

Find missing values, duplicate rows and unusual totals in CSV and Excel files. Use the row map to inspect a finding, then preview your edits before downloading a copy.

[Open the tools](https://hazfr21.github.io/datamedic/) · [Sample CSV](https://github.com/hazfr21/datamedic/blob/main/examples/store_orders.csv) · [Compare reports](https://github.com/hazfr21/datamedic/blob/main/tools/compare.py)

<details>
<summary><b>Would you remove this RM912 order?</b></summary>

Open DataMedic, choose **Try a sample**, then select **Outlier**. Row 13 shows an order from Ipoh for **RM912**. It stands out, but it could be a real sale.

Try **Trim whitespace** and **Remove duplicates** on the 180 sample orders. Six duplicate rows disappear, and all four unusual totals stay in the file for review.

| Finding | Before | After |
| --- | ---: | ---: |
| Missing values | 9 | 9 |
| Duplicate rows | 6 | 0 |
| Formatting issues | 10 | 3 |
| Unusual totals | 4 | 4 |
| **Total** | **29** | **16** |

[See the audit rules](https://github.com/hazfr21/datamedic#how-the-audit-works) · [Inspect the row map](https://github.com/hazfr21/datamedic/blob/main/docs/sample-audit.svg)

</details>

---

<sub>I use AI to help write and review code. The checks above link to the test runs for each project.</sub>
