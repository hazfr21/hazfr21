<h1 align="center">Sup, I’m Haz 👋</h1>

<p align="center"><strong>I code as a hobby and build tools I’d use myself.</strong></p>

<p align="center">
  I built <a href="https://hazfr21.github.io/sonara/"><strong>Sonara</strong></a> to play my music offline and <a href="https://hazfr21.github.io/flowith/"><strong>Flowith</strong></a> to plan study sessions and track my focus time.<br>
  <a href="https://hazfr21.github.io/switchfile/"><strong>Switchfile</strong></a> converts files in the browser, and <a href="https://hazfr21.github.io/datamedic/"><strong>DataMedic</strong></a> finds duplicates and missing values in spreadsheets.
</p>

<p align="center">
  I use <strong>JavaScript</strong> for everything from audio playback to live PDF previews.<br>
  With <strong>Python</strong>, I forecast study time and check that file conversions preserve text, page order and cell values.
</p>

<p align="center">
  <a href="https://github.com/hazfr21/sonara/blob/main/queue.js" title="Playlist and shuffle logic in Sonara"><img src="skills/javascript.svg" alt="JavaScript" height="28"></a>
  <a href="https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py" title="Study time forecasts in Flowith"><img src="skills/python.svg" alt="Python" height="28"></a>
  <a href="https://github.com/hazfr21/sonara/blob/main/tests/player.test.js" title="Player tests in Sonara"><img src="skills/node.svg" alt="Node.js" height="28"></a>
  <a href="https://github.com/hazfr21/switchfile/blob/main/tests/test.mjs" title="Browser tests in Switchfile"><img src="skills/playwright.svg" alt="Playwright" height="28"></a>
  <a href="https://github.com/hazfr21/flowith/blob/main/.github/workflows/tests.yml" title="Automated checks in Flowith"><img src="skills/actions.svg" alt="GitHub Actions" height="28"></a>
</p>

<p align="center">
  <a href="#projects">Projects</a> &nbsp;·&nbsp; <a href="#inside-the-projects">Walkthroughs</a> &nbsp;·&nbsp; <a href="#tools-i-use">Tools I use</a>
</p>

## About me

I like tools I can open in a tab and use straight away. All four apps here work without an account, and your music, documents and spreadsheets stay on your device.

I use **JavaScript** to build the apps and **Python** to explore the data behind them. I’m especially interested in the patterns hiding in everyday routines. With a few weeks of study logs, I can see which subjects get the most time and whether some weekdays are consistently busier.

## What I’m working on

- [**Sonara**](https://github.com/hazfr21/sonara/blob/main/library.js) — Reading album art from MP3, FLAC and M4A files and using the filename when a song has no artist or title tags.
- [**Flowith**](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py) — Comparing weekday patterns with a seven-day average to estimate tomorrow’s focus time. [See the sample report](https://hazfr21.github.io/flowith/demo.html).
- [**Switchfile**](https://github.com/hazfr21/switchfile/blob/main/src/word-layout.js) — Improving Word-to-PDF previews so you can fix uneven spacing, large page gaps and unwanted picture borders before downloading.
- [**DataMedic**](https://github.com/hazfr21/datamedic/blob/main/tools/compare.py) — Comparing audit reports to see how cleanup affects the row count, the number of duplicates and the share of rows without issues.

## Projects

| Project | What you can do | Built with |
| --- | --- | --- |
| [**Sonara**](#sonara)<br>[App](https://hazfr21.github.io/sonara/) · [Code](https://github.com/hazfr21/sonara) | **Offline music player**<br>Import your own songs, search by artist, build playlists, reorder the queue and set a sleep timer. | JavaScript, IndexedDB, Media Session API |
| [**Flowith**](#flowith)<br>[App](https://hazfr21.github.io/flowith/) · [Code](https://github.com/hazfr21/flowith) | **Study planner and focus timer**<br>Schedule recurring sessions, mix ambient sounds and compare time spent on each subject over 7 or 30 days. | JavaScript, Python, Web Audio API |
| [**Switchfile**](#switchfile)<br>[App](https://hazfr21.github.io/switchfile/) · [Code](https://github.com/hazfr21/switchfile) | **File conversion and PDF editing**<br>Convert documents, spreadsheets, images and audio. [Merge, split or rotate PDFs](https://hazfr21.github.io/switchfile/#tools) and extract page ranges. | JavaScript, Ream, PDF.js, pdf-lib |
| [**DataMedic**](#datamedic)<br>[App](https://hazfr21.github.io/datamedic/) · [Code](https://github.com/hazfr21/datamedic) | **Eight CSV and Excel tools**<br>Find duplicate rows, missing values and outliers. Preview edits, convert between formats and export a clean copy. | JavaScript, Python, [XLSX reader](https://github.com/hazfr21/datamedic/blob/main/src/xlsx.js) |

## Inside the projects

### Sonara

**Shuffle without losing your place.** Start with a queue of `A → B → C → D` and turn on shuffle during track B. Choose **Play next** for track E. When E starts, switching shuffle off restores `A → B → E → C → D` and keeps E playing. That’s one of the cases I [test in the queue](https://github.com/hazfr21/sonara/blob/main/tests/player.test.js#L23-L31).

- **Offline playback** — A service worker saves the player files. IndexedDB stores imported audio in the browser, and removing a song leaves the original file alone.
- **Try it** — Wait for **Offline ready**, import a few songs and pause midway through a track. Disconnect, reload and resume. The [player tests](https://github.com/hazfr21/sonara/blob/main/tests/player.test.js) also cover missing tracks, saved playlists and offline loading.

### Flowith

**Planned time and actual study time.** Two 25-minute study rounds with two 5-minute breaks fill an hour on the calendar. Logging both rounds adds **50 minutes** to the daily goal. You can export the schedule to a calendar or download completed sessions as a [CSV for analysis](https://github.com/hazfr21/flowith#analyze-your-own-log).

- **Forecasting** — The [Python model](https://github.com/hazfr21/flowith/blob/main/flowith/forecast.py) uses only earlier days to predict each day. It keeps the seven-day average whenever that method ties or wins.
- **Demo result** — I compared both methods over the final 28 days of a [nine-week simulation with 127 sessions](https://github.com/hazfr21/flowith/blob/main/flowith/demo.py). The weekday model’s mean absolute error was **18.28 minutes**, compared with **34.08 minutes** for the seven-day average. The sample has a deliberate weekly pattern, so real study logs can give different results.

### Switchfile

**A mixed batch in one download.** I can convert a Word report to PDF, an Excel sheet to CSV and a photo to WebP in the same batch. Choose an output for each file, then save the results together as a ZIP.

- **Formats** — [81 conversion options](https://github.com/hazfr21/switchfile/blob/main/src/files.js) across 28 input extensions, with up to 20 files per batch (100 MB each, 250 MB total). The [offline edition](https://hazfr21.github.io/switchfile/Switchfile.zip) includes the conversion engines and fonts.
- **Output checks** — My [Python tests](https://github.com/hazfr21/switchfile/blob/main/tests/verify.py) reopen downloads to check PDF page order, selectable text and spreadsheet values. One test makes sure `Math, sets` stays in one Excel cell even though it contains a comma.

### DataMedic

**A spreadsheet cleanup you can inspect.** In the [sample of 180 fictional orders](https://github.com/hazfr21/datamedic/blob/main/examples/store_orders.csv), order `MY-4907` appears twice. Another order totals **RM 912**. The duplicate is easy to confirm, but the large order could be genuine.

- **Before and after** — Trimming extra spaces and removing six duplicates reduced the [audit findings](https://github.com/hazfr21/datamedic#how-the-audit-works) from **29 to 16**. All four unusual totals stayed in the file for review.
- **Try it** — Open [Check spreadsheet](https://hazfr21.github.io/datamedic/#check), choose the sample and preview the changes. The [outlier tool](https://hazfr21.github.io/datamedic/#outliers) can export just the rows that need a closer look.

## Tools I use

| Tool | How I use it |
| --- | --- |
| **JavaScript** | Handle audio playback, timers, [file conversion](https://github.com/hazfr21/switchfile/blob/main/src/engine.js) and [spreadsheet checks](https://github.com/hazfr21/datamedic/blob/main/src/core.js) in the browser. |
| **Python** | Turn session logs into [study reports](https://github.com/hazfr21/flowith/blob/main/flowith/analysis.py), compare data quality reports and check exported files. |
| **Node.js** | Run [music player tests](https://github.com/hazfr21/sonara/blob/main/tests/player.test.js) and build [Switchfile’s web and offline editions](https://github.com/hazfr21/switchfile/blob/main/build.mjs). |
| **Playwright** | [Test file selection and downloads](https://github.com/hazfr21/switchfile/blob/main/tests/test.mjs) in a browser, check phone layouts and repeat conversions with networking turned off. |
| **GitHub Actions** | Run [Flowith’s tests](https://github.com/hazfr21/flowith/actions/workflows/tests.yml) on multiple Python versions and [publish Switchfile](https://github.com/hazfr21/switchfile/actions/workflows/pages.yml) after its checks pass. |
