# SpreadShed small options tools

Free, small tools for options traders by [@TheSpreadShed](https://x.com/TheSpreadShed), built with Claude Code.

Every tool is one web page: nothing to install, no account, no server. It uses only the numbers you type in from your broker. Educational tools, not financial advice.

## Tools

| # | Tool | Open | Download | Latest |
| --- | --- | --- | --- | --- |
| 1 | Covered Call Evaluator & Log | [Open in your browser](https://thespreadshed.github.io/small-options-tools-releases/covered-call/) | [HTML file](https://github.com/thespreadshed/small-options-tools-releases/releases/download/tool01-v2.1/tool01-covered-call-evaluator-log-v2.1.html) | v2.1 |
| 2 | Greeks Cheatsheet | [Open in your browser](https://thespreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/) | [HTML file](https://github.com/thespreadshed/small-options-tools-releases/releases/download/tool02-v1.3/tool02-greeks-cheatsheet-v1.3.html) | v1.3 |
| 3 | Vertical Spread Checker & Log | [Open in your browser](https://thespreadshed.github.io/small-options-tools-releases/vertical-spread/) | [HTML file](https://github.com/thespreadshed/small-options-tools-releases/releases/download/tool03-v1.0/tool03-vertical-spread-checker-log-v1.0.html) | v1.0 |

The latest version of each tool is listed under [Latest release notes](#latest-release-notes) below. All files are also on the [Releases page](https://github.com/thespreadshed/small-options-tools-releases/releases).

## Opening a tool

- **Online:** click **Open in your browser**. The page runs entirely in your browser and sends nothing anywhere.
- **Offline:** download the HTML file and double-click it. It opens in any current browser and needs no internet connection.
- **Print:** print the page (Ctrl+P or Cmd+P); save it as a PDF to keep a copy. The Greeks Cheatsheet prints in landscape.

## Tool 1: Covered Call Evaluator & Log

Checks a covered call before you sell it, then logs every leg and tells you when an open position needs a decision.

- **Check a trade:** nine checks and two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO), plus the expected move and Black-Scholes probabilities
- **Positions:** a plan for every open call, with the price to buy back at, the stock price at which rolling is worth considering, and a warning when the stock is close to the strike before expiration
- **Trade log:** every leg, from the sale to the buy-back, roll, expiration or assignment
- **Summary:** total, closed and open profit, win rate, fees and results by ticker
- **Rules:** every limit the checks use, all editable
- **Save and open:** the page keeps nothing by itself; your trade log is a file on your computer, and there is a CSV export for spreadsheets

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

## Tool 3: Vertical Spread Checker & Log

Checks a spread of two options before you trade it, then logs it and tells you when it needs a decision.

- **Check a trade:** bull put, bear call, bull call or bear put, with two verdicts, risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO)
- **The numbers:** maximum profit and loss, break-even, chance of a profit, and a chart of profit and loss at expiration
- **Positions:** the price to take profit at, the price to cut the loss at, and a warning when the stock is close to the short strike before expiration
- **Trade log and summary:** closed, expired, settled or rolled, with results by ticker
- **Rules:** every limit the checks use, all editable
- **Save and open:** the same kind of file as Tool 1; one file can hold covered calls and spreads

## Latest release notes

| Tool | Version | Released | Notes |
| --- | --- | --- | --- |
| 3 | v1.0 | 2027-01-01 | [Tool 3 v1.0](release-notes/tool03-v1.0.md) |
| 1 | v2.1 | 2027-01-01 | [Tool 1 v2.1](release-notes/tool01-v2.1.md) |
| 1 | v2.0 | 2027-01-01 | [Tool 1 v2.0](release-notes/tool01-v2.0.md) |
| 2 | v1.3 | 2026-12-30 | [Tool 2 v1.3](release-notes/tool02-v1.3.md) |

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md). You can use, change and share these tools for any noncommercial purpose. You may not sell them or use them in a commercial product.

This repository holds the released files only.
