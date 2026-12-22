![Pixel-art skyline at dusk with a moving train, twinkling stars and a little cat.](assets/after-hours.svg)

<h2 align="center">Hey, I’m Haz 👋</h2>

<p align="center">I code as a hobby and build little tools I’d use myself.</p>

I like making apps that run in your browser and keep your data on your device. I build them with **JavaScript** and use **Python** for data analysis and testing.

Lately, I’ve been playing around with a question in [Flowith](https://github.com/hazfr21/flowith), my study timer. *Can it use my past study sessions to guess how long I’ll study tomorrow?*

## Selected projects

### [Flowith](https://github.com/hazfr21/flowith) · Study planner

[![Haz · Python, applied machine learning and JavaScript. Flowith demo comparing logged minutes and weekday forecasts over 28 days.](focus.svg)](https://hazfr21.github.io/flowith/demo.html)

Flowith combines a study calendar and a focus timer. Its Python package uses session logs to test whether a weekday model can predict tomorrow’s focus time more accurately than a rolling average.

In the 28-day test on synthetic data shown above, the weekday model’s mean absolute error was **18.28 minutes**, compared with **34.08 minutes** for the seven-day average. Flowith uses the simpler forecast when it ties or wins.

[Open Flowith](https://hazfr21.github.io/flowith/) · [Sample report](https://hazfr21.github.io/flowith/demo.html) · [Forecasting code](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py)

### [Switchfile](https://github.com/hazfr21/switchfile) · File converter

Switchfile supports **81 conversions** across documents, spreadsheets, images and audio. Its Word-to-PDF preview lets you adjust spacing and picture borders before saving.

I test the web and offline versions by reopening converted files and checking page order, selectable text and spreadsheet values.

[Open Switchfile](https://hazfr21.github.io/switchfile/) · [PDF tools](https://hazfr21.github.io/switchfile/#tools) · [Output checks](https://github.com/hazfr21/switchfile/blob/main/tests/verify.py)

### [DataMedic](https://github.com/hazfr21/datamedic) · Spreadsheet audits

DataMedic flags missing values, duplicates, inconsistent formats and outliers in CSV and Excel files. You can inspect each finding and preview edits before exporting a clean copy.

On a sample of [180 fictional orders](https://github.com/hazfr21/datamedic/blob/main/examples/store_orders.csv), trimming whitespace and removing six duplicates reduced the findings **from 29 to 16**. The four flagged order totals stayed in the file for review.

[Open DataMedic](https://hazfr21.github.io/datamedic/) · [Audit rules](https://github.com/hazfr21/datamedic#how-the-audit-works) · [Report comparison](https://github.com/hazfr21/datamedic/blob/main/tools/compare.py)
