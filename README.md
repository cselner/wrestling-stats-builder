# Wrestling Stats Builder

Wrestling Stats Builder turns a season results file into printable wrestler statistics and mobile-friendly website code. It runs entirely in the browser, accepts CSV and XLSX files, and requires no installation or account.

- **Live app:** <https://cselner.github.io/wrestling-stats-builder/>
- **Offline kit:** [Download the Community Edition ZIP](downloads/Wrestling_Stats_Builder_Community_v1.0.1.zip)
- **Starter workbook:** [Download the XLSX template](templates/results-template.xlsx)

## What it creates

- A printable season summary and individual bout log
- Records by overall, dual, and tournament, with an optional ranked-opponent column
- Win totals by decision, fall, technical fall, major decision, forfeit, medical forfeit, default, and disqualification
- A mobile-friendly, JavaScript-free HTML export for SIDEARM and similar athletics websites
- School-branded output with custom colors and a resizable logo watermark

The ranked-opponent record follows the competition level selected in the app: Division I, Division II, Division III, NAIA, JUCO, or High School. Users who do not track ranked opponents can turn that record off before printing or exporting website HTML.

## Quick start

1. Open the [live app](https://cselner.github.io/wrestling-stats-builder/) or download the offline kit and open `index.html`.
2. Choose a complete season CSV or XLSX file.
3. Select the team or teams to include, the competition level, school name, colors, and optional logo.
4. Review **Data checks** and classify any event the app cannot identify.
5. Print or save the PDF, or export the mobile-friendly website HTML.

Each new import replaces the displayed data, so use a complete season file when adding results later.

## Results-file format

The app looks for these required column names. They may appear in any order in a CSV or in any worksheet/header row of an XLSX workbook.

| Required column | Meaning |
|---|---|
| Date | `M/D/YYYY`, `M/D/YY`, or `YYYY-MM-DD` |
| Weight | Actual bout weight |
| Round | Examples: `Dual`, `Champ. Prelim.`, `Quarterfinal`, `Cons. Prelim.` |
| Winner | Winning wrestler |
| WinnerSchool | Winner's school |
| Score | Source score in winner-first order |
| Type | Result code such as `DEC`, `F`, `TF`, or `MD` |
| Loser | Losing wrestler |
| LoserSchool | Loser's school |
| City | Event city |
| State | Event state |
| Event | Dual or tournament name |

Optional columns are `OpponentRank`, `WinnerRank`, `LoserRank`, and `BoutOrder`. See the [user guide](docs/USER_GUIDE.md) for ranking and ordering rules.

## Counting rules

- `BYE` and `NC` are excluded from records.
- Exact duplicate rows are counted once.
- `Dual` is recognized as a round and classifies the event as a dual.
- `Champ. Prelim.` and `Cons. Prelim.` are recognized round names.
- A positive ranking number counts only under the competition level selected by the user; the app does not infer an opponent's division.
- When both selected teams are in the same bout, use `WinnerRank` and `LoserRank` instead of `OpponentRank`.

## Privacy

Results and logo files are processed locally in the browser. The app does not upload them to a server, create an account, or include analytics. See [PRIVACY.md](PRIVACY.md).

## Community and commercial editions

This repository is the **Community Edition**. It is source-available under the [PolyForm Noncommercial License 1.0.0](LICENSE.md), which supports permitted noncommercial use while reserving commercial use for a separate license.

Future paid or private editions can be developed separately without changing the license already granted for this version. Copies of a version already released retain the license that accompanied that version.

For commercial licensing questions, contact [@Cselner](https://github.com/Cselner). This is a licensing structure, not legal advice; obtain legal review before launching a paid product.

## Development

There is no build step. `index.html` contains the full application and its embedded XLSX reader. Open it directly in a browser or serve the repository as a static site.

Pull requests and well-documented issues are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and do not attach real athlete data unless you have permission to share it publicly.

## Disclaimer

This is an independent statistics tool and is not affiliated with or endorsed by the NCAA, NAIA, NJCAA, SIDEARM Sports, or any school or conference. Users are responsible for verifying source results, rankings, and published statistics.

