# Bloom Company Valuation

Function 06 of Bloom, a set of separate tools for Indian markets. This one works entirely on its own.

Ratios, peer comparison and a cash flow model for Indian companies, with a separate method for banks and lenders.

## What it does

- P/E, P/B, EV/EBITDA, price to sales and return on equity from the last four quarters
- Comparison with the middle ratio of other companies
- A two-stage discounted cash flow model in which growth has to be paid for
- An excess return model for banks and finance companies
- Works backwards from the price to the growth it assumes
- Sensitivity grid, three versions, and a year-by-year table

## Use it

**On a phone, tablet or computer.** Serve this folder from any web host, GitHub Pages included, and open `index.html`. Your browser can install it to the home screen, and it keeps working offline. Files you load stay on your device.

**On your own computer.** With Node 22.13 or newer and nothing to install:

```sh
npm start        # opens a local server and prints its address
npm test
node cli.js src/sample.json
```

Opening `index.html` by double-clicking does not work, because browsers block script modules on `file://` pages. Use `npm start`.

**From code.**

```js
import { run } from "./src/index.js";
const { summary, records, notes } = run(input);
```

`input` is `{ quotes, statements, instrument, shares, basis, companies, assumptions }`. With `assumptions` the result includes `model`. The model functions (`dcf`, `excessReturn`, `impliedGrowth`, `grid`, `peers`) can be imported on their own.

## Data

The page opens with sample data: invented companies, prices and events, always labelled. Load prices and quarterly results as CSV.

## Rules and rates

`src/rules.js` holds the starting bond yield (7.3%, the 10-year government bond at the end of 2026) and company tax rate (25.168%). Both can be changed on the page.

## Files

| Path | Holds |
|---|---|
| `src/index.js` | The calculations. No network, storage or clock |
| `src/rules.js` | Dated rates and contract terms, each with its source |
| `src/page.js` | The page |
| `src/lib.js`, `src/kit.js`, `src/kit.css` | File reading, statistics, forms and charts |
| `shared/` | Unmodified copies of the Bloom contract files |
| `server.js` | Optional server for the Bloom dashboard (`POST /v2/run`) |
| `test/` | Tests, including published worked examples where there are any |

For study and record keeping. Not investment or tax advice. It places no orders.
