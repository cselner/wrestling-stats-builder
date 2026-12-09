# Wrestling Stats Builder User Guide

## 1. Prepare the season file

Use a CSV file or Excel Workbook (`.xlsx`). The easiest starting point is [results-template.xlsx](../templates/results-template.xlsx).

Keep one bout per row. The 12 required headers are:

`Date, Weight, Round, Winner, WinnerSchool, Score, Type, Loser, LoserSchool, City, State, Event`

With named headers, the columns can be in any order. In an XLSX workbook, the app searches every readable worksheet and the first 100 rows for a complete header row. This allows instructions or notes to appear above the results table.

## 2. Use consistent team names

The team selector is built from every distinct value in `WinnerSchool` and `LoserSchool`. Use one spelling for each school throughout the file.

After import, open **Teams included from results file** and select every team whose wrestlers should appear. You can select more than one team.

## 3. Enter result types and rounds

Supported result types:

| Code | Meaning | Counted? |
|---|---|---:|
| `DEC` | Decision | Yes |
| `F` | Fall | Yes |
| `FOR` | Forfeit | Yes |
| `TF` | Technical fall | Yes |
| `MD` | Major decision | Yes |
| `M FOR` | Medical forfeit | Yes |
| `DEF` | Default | Yes |
| `DQ` | Disqualification | Yes |
| `BYE` | Bye | No |
| `NC` | No contest | No |

Recognized round names include:

- `Dual`
- `Champ. Prelim.` or `Championship Prelim.`
- `Round 1`, `Round 2`, and later numbered rounds
- `Champ. Round 1`, `Champ. Round 2`, and later numbered rounds
- `Quarterfinal`, `Semifinal`, `Final`, or `1st Place Match`
- `Cons. Prelim.` or `Consolation Prelim.`
- `Cons. Round 1`, `Cons. Round 2`, and later numbered rounds
- `Cons. Semi` or `Cons. Semifinal`
- Numbered placement matches such as `3rd Place Match` or `5th Place Match`

If a tournament uses another round name, add a positive number in `BoutOrder` for every counted bout in that event.

## 4. Add ranked-opponent information

First choose the correct competition level in the app. The printed label will state that the ranked record includes opponents from that selected level only.

For a normal bout involving one selected team:

- Put the opponent's ranking at the time of the bout in `OpponentRank`.
- Use a positive whole number such as `4` or `#4`.
- Leave the cell blank when the opponent is unranked or outside the selected competition level.

When both schools in the bout are selected:

- Leave `OpponentRank` blank.
- Put each wrestler's rank in `WinnerRank` and `LoserRank`.

The app does not look up rankings or infer divisions. Use one ranking source consistently throughout the season.

## 5. Customize the report

Set the school name, competition level, primary and accent colors, season label, report type, wrestler filter, and layout.

Leave **Show record vs. ranked opponents** checked to include the ranked record in the season-summary table, wrestler headings, PDF notes, and website export. Uncheck it to remove all of those ranked-record references. The ranking data stays in the imported results and will reappear if the option is turned back on.

An optional PNG, JPG, WebP, or SVG logo can appear in the top-right corner of every printed page. Use the watermark size and opacity sliders to prevent overlap with the report text.

## 6. Review data checks

Do not publish while **PUBLISHING BLOCKED** appears. Expand **Data checks** and correct the listed source rows. Common causes are:

- Missing required values
- An invalid date
- An unsupported result code
- An unknown round without `BoutOrder`
- An event that needs to be classified as Dual, Tournament, or Other
- A ranking that is not a positive whole number
- Conflicting ranking columns

Byes, no contests, and exact duplicates appear in the status line but do not count toward records.

## 7. Create the PDF

Choose **Print / Save PDF**. In the browser print window:

- Select Letter paper
- Use 100% scale
- Turn off browser headers and footers
- Turn on background graphics so the colors and logo appear
- Choose **Save as PDF** when a file is needed

## 8. Create website HTML

Choose **Copy SIDEARM embed code** for code that can be pasted into a page's source/HTML editor. Choose **Download SIDEARM HTML** for a complete standalone HTML file.

The export contains no JavaScript. On smaller screens, summary tables become labeled cards and individual wrestler sections are collapsible.

Some content-management systems filter `<style>` tags. If the page removes the mobile styling, ask the website administrator where custom page styles are permitted.

## 9. Update during the season

Add the new results to the same season CSV or XLSX file, save it, and import the complete file again. Reapply the desired team selection, branding, event classifications, and logo before producing the next public version.

