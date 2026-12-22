<h2 align="center">Hey, I’m Haz 👋</h2>

<p align="center">I code as a hobby and build little tools I’d use myself.</p>

I like making apps that run in your browser and keep your data on your device. I build them with **JavaScript** and use **Python** for data analysis and testing.

## What I’m working on

- [**Sonara**](https://github.com/hazfr21/sonara) — Building an offline music player that reads album covers straight from your audio files. [Try it in your browser](https://hazfr21.github.io/sonara/).
- [**Flowith**](https://github.com/hazfr21/flowith) — Testing whether my study timer can use past sessions to predict how long I’ll study tomorrow.
- [**Switchfile**](https://github.com/hazfr21/switchfile) — Fine-tuning spacing and image borders so Word documents look right when converted to PDF.
- [**DataMedic**](https://github.com/hazfr21/datamedic) — Making it easier to preview spreadsheet changes before applying them.

## Selected projects

| Project | What it is | Built with |
| --- | --- | --- |
| [**Flowith**](https://github.com/hazfr21/flowith) · [Live&nbsp;site](https://hazfr21.github.io/flowith/) | A study planner with a focus timer, a calendar, and forecasts based on past sessions. | JavaScript, Python |
| [**Switchfile**](https://github.com/hazfr21/switchfile) · [Live&nbsp;site](https://hazfr21.github.io/switchfile/) | A file converter that lets you preview Word documents as PDFs, merge PDFs, and split them into pages. | JavaScript, PDF.js, pdf-lib |
| [**DataMedic**](https://github.com/hazfr21/datamedic) · [Live&nbsp;site](https://hazfr21.github.io/datamedic/) | A spreadsheet checker that flags duplicates, missing values, and outliers in CSV and Excel files. | JavaScript, Python |

<details>
<summary>Project notes and test results</summary>

### Flowith

[![Haz · Python, applied machine learning and JavaScript. Flowith demo comparing logged minutes and weekday forecasts over 28 days.](focus.svg)](https://hazfr21.github.io/flowith/demo.html)

In a 28-day test on synthetic data, the weekday model’s mean absolute error was **18.28 minutes**, compared with **34.08 minutes** for the seven-day average. Flowith uses the simpler forecast when it ties or wins.

[Sample report](https://hazfr21.github.io/flowith/demo.html) · [Forecasting code](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py)

### Switchfile

Switchfile supports **81 conversions** across documents, spreadsheets, images and audio. I test the web and offline versions by reopening converted files and checking page order, selectable text and spreadsheet values.

[PDF tools](https://hazfr21.github.io/switchfile/#tools) · [Output checks](https://github.com/hazfr21/switchfile/blob/main/tests/verify.py)

### DataMedic

On a sample of [180 fictional orders](https://github.com/hazfr21/datamedic/blob/main/examples/store_orders.csv), trimming whitespace and removing six duplicates reduced the findings **from 29 to 16**. The four flagged order totals stayed in the file for review.

[Audit rules](https://github.com/hazfr21/datamedic#how-the-audit-works) · [Report comparison](https://github.com/hazfr21/datamedic/blob/main/tools/compare.py)

</details>
