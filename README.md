[![Haz · Python, applied machine learning and JavaScript. Chart of the Flowith demo’s last 28 days.](focus.svg)](https://hazfr21.github.io/flowith/demo.html)

I’m Haz. I use Python and JavaScript to build tools that work locally. I’m interested in a practical question about machine learning — **when does a model earn its complexity?**

## [Flowith](https://github.com/hazfr21/flowith) · Focus timer and forecasting

[Open the timer](https://hazfr21.github.io/flowith/) · [Explore the report](https://hazfr21.github.io/flowith/demo.html) · [Read the model](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py) · [View tests](https://github.com/hazfr21/flowith/actions/workflows/tests.yml)

Flowith keeps study sessions in the browser. Its Python package merges CSV exports, checks for conflicting records and estimates the next day’s focus time.

The chart above comes from a **synthetic nine-week log** with a weekly pattern. On the final 28 days, the weekday model missed by **18.28 minutes** on average. A rolling seven-day mean missed by **34.08 minutes**. Flowith runs that comparison on each log and uses the simpler method when it ties or wins.

I use AI to help write and review code. The [test suite](https://github.com/hazfr21/flowith/blob/main/test_analyze.py) checks the details that matter here, including whether a forecast ever sees the day it’s supposed to predict.

## [DataMedic](https://github.com/hazfr21/datamedic) · Spreadsheet quality checks

[Try the app](https://hazfr21.github.io/datamedic/) · [See the audit rules](https://github.com/hazfr21/datamedic#how-the-audit-works) · [Compare reports in Python](https://github.com/hazfr21/datamedic/blob/main/tools/compare.py) · [View tests](https://github.com/hazfr21/datamedic/actions/workflows/checks.yml)

DataMedic checks CSV and Excel files in the browser. Every flagged value has a location and a reason. You can stage edits, inspect a before-and-after preview and download a new CSV.

On [180 fictional orders](https://github.com/hazfr21/datamedic/blob/main/examples/store_orders.csv), trimming whitespace and removing six exact duplicates brings **29 findings down to 16**. The four unusual order totals stay in the file for human review. A Python command compares the two reports without needing the original spreadsheet.
