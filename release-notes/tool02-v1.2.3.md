# Tool 2: Greeks Cheatsheet v1.2.3

A fix release for v1.2.2 and earlier. Please use this file instead: two results could be wrong or misleading.

**Open:** [thespreadshed.github.io/small-options-tools-releases/greeks-cheatsheet](https://thespreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/)

**Download:** [tool02-greeks-cheatsheet-v1.2.3.html](https://github.com/thespreadshed/small-options-tools-releases/releases/download/tool02-v1.2.3/tool02-greeks-cheatsheet-v1.2.3.html)

**Fixed**
- **A stock move to $0 or below:** with the stock at $100 and a −$100 move, the summary said a short call loses about $17,468 on a $166 premium. It showed the Greeks' estimate. Such a move is now rejected with a warning, and the estimate never stands in for an exact value.
- **GR4 said PASS next to a large percentage** (for example 34.8%). At expiration it now shows "n/a", and a pass on a gap under a cent says "PASS (gap < $0.01)".
- **Check boxes:** at some window widths the PASS, WARN and FAIL labels stuck out of their boxes.

**How to open:** in any modern browser, online or as a downloaded file (double-click it). It runs entirely in your browser: no account, no data sent anywhere, no internet connection needed. To get the poster, print in landscape.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `9fc0e85b9df30ac36727469d2172d210f26e7d701c5b8774534b234d20d93b56`
