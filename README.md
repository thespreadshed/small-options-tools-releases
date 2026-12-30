# SpreadShed small options tools

Free, small tools for options traders by [@TheSpreadShed](https://x.com/TheSpreadShed), built with Claude Code.

Every tool answers one question, runs without accounts or servers, and uses only the numbers you type in from your broker. Educational tools, not financial advice.

## Downloads

| # | Tool | Format | Latest | Download |
| --- | --- | --- | --- | --- |
| 1 | Covered Call Evaluator & Log | Spreadsheet (Excel, Google Sheets, LibreOffice) | v1.2.2 | [tool01-covered-call-evaluator-log-v1.2.2.xlsx](https://github.com/thespreadshed/small-options-tools-releases/releases/download/tool01-v1.2.2/tool01-covered-call-evaluator-log-v1.2.2.xlsx) |
| 2 | Greeks Cheatsheet | Browser app (one HTML file, prints as a one-page poster) | v1.3 | [Open in your browser](https://thespreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/) · [tool02-greeks-cheatsheet-v1.3.html](https://github.com/thespreadshed/small-options-tools-releases/releases/download/tool02-v1.3/tool02-greeks-cheatsheet-v1.3.html) |

The latest version of each tool is listed under [Latest release notes](#latest-release-notes) below. All files are also on the [Releases page](https://github.com/thespreadshed/small-options-tools-releases/releases).

## Opening a spreadsheet

- **Excel:** open the `.xlsx` file.
- **Google Sheets:** in Google Drive, choose **New → File upload**, then open the file with Google Sheets.
- **LibreOffice Calc:** open the `.xlsx` file.

The spreadsheets use formulas only: no macros, no add-ons, no internet connection. Your trades stay in your own file.

## Opening a browser app

- **Online:** click **Open in your browser**. The page runs entirely in your browser and sends nothing anywhere.
- **Offline:** download the `.html` file and double-click it. It opens in any modern browser and needs no internet connection.
- **Print:** print the page (Ctrl+P or Cmd+P). It fits on one Letter or A4 page (the Greeks Cheatsheet poster in landscape); save it as a PDF to keep a copy.

## Tool 1: Covered Call Evaluator & Log

Checks a covered call before you sell it, then logs every leg and adds up your profit and loss.

- **Evaluator:** two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO), plus the expected move and Black-Scholes probabilities
- **Trade Log:** one row per leg, with automatic position IDs, P/L and status
- **Summary:** total, realized and open P/L, win rate and activity
- **Positions:** one row per position with P/L, return on capital and days held
- **Rules:** every threshold the checks use, plus the market holidays, all editable
- **Example:** a filled-in log with two made-up trades

## Tool 2: Greeks Cheatsheet

What each option Greek measures, and what it does to your option's price. Move a slider and watch the numbers change.

- **Your position:** sell or buy a call or a put; set the option (stock, strike, days to expiry, IV, rate) and Black-Scholes (no dividends) works out the premium and every Greek
- **What if:** the stock moves, days pass, IV or rates change; your P/L per contract (the exact Black-Scholes reprice), with the Greeks' estimate and each Greek's share of it
- **Edit greeks:** type the Greeks your broker quotes instead
- **One Greek at a time:** what it measures, what it does to you, a chart, its sign for long and short calls and puts, the rule of thumb and the formula
- **P/L by stock price:** your P/L across stock prices after the what-if and at expiry
- **Four checks (PASS / WARN / FAIL):** GR1 theta/gamma balance, GR2 delta after a move against you, GR3 a 5-point IV move against you, GR4 the Greeks' estimate vs the exact price
- **Friendly or Poster:** switch to the classic poster page (every Greek card at once) and back; your inputs come along
- **Your example:** your option in words, with every Greek in dollars per contract (poster view and printouts)
- **One-page poster:** either view prints on a single landscape page (Letter or A4)

## Latest release notes

| Tool | Version | Released | Notes |
| --- | --- | --- | --- |
| 2 | v1.3 | 2026-12-30 | [Tool 2 v1.3](release-notes/tool02-v1.3.md) |
| 1 | v1.2.2 | 2026-12-03 | [Tool 1 v1.2.2](release-notes/tool01-v1.2.2.md) |

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md). You can use, change and share these tools for any noncommercial purpose. You may not sell them or use them in a commercial product.

This repository holds the released files only.
