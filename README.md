![Haz. Browser apps and data tools. A waveform of study sessions leads into a record with Sonara’s logo.](haz.svg)

Hey, I’m Haz. I code as a hobby, mostly in **JavaScript** and **Python**. I build browser apps that work without an account and keep your files on your device.

## What I’m working on

**[Sonara](https://github.com/hazfr21/sonara)** — I’m fine-tuning [shuffle](https://github.com/hazfr21/sonara/blob/main/queue.js). If I turn it off mid-song, I want the original playlist order back without interrupting the track.

**[Flowith](https://github.com/hazfr21/flowith)** — I’m testing whether the day of the week helps predict how long I’ll study. The waveform in my header shows [28 days of simulated study time](https://hazfr21.github.io/flowith/demo.html).

## Projects

| Project | Try it in your browser | Built with |
| --- | --- | --- |
| [**Sonara**](https://github.com/hazfr21/sonara) | [Play your music offline](https://hazfr21.github.io/sonara/) and build playlists. | JavaScript, IndexedDB |
| [**Flowith**](https://github.com/hazfr21/flowith) | [Track study time](https://hazfr21.github.io/flowith/) by task or subject. | JavaScript, Python |
| [**Switchfile**](https://github.com/hazfr21/switchfile) | [Convert files](https://hazfr21.github.io/switchfile/) or [merge and split PDFs](https://hazfr21.github.io/switchfile/#tools). | JavaScript, PDF.js, pdf-lib |
| [**DataMedic**](https://github.com/hazfr21/datamedic) | [Check a spreadsheet](https://hazfr21.github.io/datamedic/) and preview fixes. | JavaScript, Python |

## How I test my work

<details>
<summary><strong>Sonara</strong> · Can the player open without a connection?</summary>

In my [offline test](https://github.com/hazfr21/sonara/blob/main/tests/player.test.js), any unexpected network request fails the test. I check that the player can load each of its files from the cache. Imported songs live separately in IndexedDB.

</details>

<details>
<summary><strong>Flowith</strong> · Does the day of the week beat a seven-day average?</summary>

Over 28 days of simulated study sessions, the weekday model was off by **18.28 minutes** on average. The rolling seven-day average was off by **34.08 minutes**. The [sample data](https://github.com/hazfr21/flowith/blob/main/flowith/demo.py) has a weekly pattern by design. A real study log could give a different result. [Flowith’s forecasting code](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py) keeps the simpler average when it ties or wins.

[![Logged minutes and weekday predictions over 28 simulated days](focus.svg)](https://hazfr21.github.io/flowith/demo.html)

</details>

<details>
<summary><strong>Switchfile</strong> · Does “Math, sets” stay in one cell?</summary>

A comma inside a subject name can split a spreadsheet column in two. My [conversion tests](https://github.com/hazfr21/switchfile/blob/main/tests/verify.py) reopen the Excel file and check that cell A2 still contains `Math, sets`. I also check page order and selectable text in exported PDFs.

</details>

<details>
<summary><strong>DataMedic</strong> · Should a large order count as a mistake?</summary>

One of the [180 fictional orders](https://github.com/hazfr21/datamedic/blob/main/examples/store_orders.csv) totals **RM 912**. It stands out, but a real customer could spend that much. Trimming spaces and removing six duplicates brought the [audit findings](https://github.com/hazfr21/datamedic#how-the-audit-works) down from **29 to 16**. All four unusual totals stayed in the file for review.

[Compare reports in Python](https://github.com/hazfr21/datamedic/blob/main/tools/compare.py)

</details>
