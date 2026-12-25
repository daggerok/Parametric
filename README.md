# Parametric

One of the app's features lets you select Parametric ETFs in the Watchlist and aggregate their holdings to see how often each ticker appears across the selected funds. Repeated holdings make overlapping exposure visible: the more selected funds include a ticker, the greater its potential influence on the portfolio; gains in that holding may help, while declines may hurt, and actual impact also depends on each fund's position size. Another feature makes it faster and easier to find funds with stronger growth over different periods, higher dividend yields or distributions, greater Total Return (price performance plus dividends), and other key performance metrics. A single-file client-side tool that reads the generated `./api/parametric` static feed (the eatonvance.com ETF catalog and per-fund Parametric product pages - official NAV and market price, premium/discount, expenses, published month-end returns and the full distribution schedule - with SEC EDGAR N-PORT-P holdings and the Yahoo Finance chart API for complete daily NAV history and dividends as fallbacks) into a searchable ETF/asset-class catalog with per-fund tabs, watchlist aggregation, ticker copy and CSV/TXT export - the same look, feel, columns and business logic as the sibling applications.

## Using Bun

```bash
bunx degit daggerok/Parametric#main ./12345 && cd $_
bun install
bun run serve
open http://localhost:1234
```

Application URL: <https://daggerok.github.io/Parametric/>

### Column types and filters

Every column of the ETF catalog and of the Watchlist, Holdings, History and Distributions tabs has a type: text (`ABC`), number (`123`), percentage (`%`), money (`$`), date (`D`), date and time (`DT`) or time of day (`T`). The type is detected from the texts the column shows (80% of the filled cells must agree, otherwise text) and is written in the badge next to the column title: click it to cycle the type, Shift+click to return to auto-detection. Dates are read as `2024-06-15`, `6/15/2024`, `15.06.2024`, `Jun 15, 2024` or `15-Jun-2024`, date and time as `2024-06-15T09:30:00Z` or `2024-06-15 09:30`, time as `09:30`, `16:00:00` or `9:30 PM`

A row of filter inputs sits under the column headers (the `Filters` button hides it; `Clear Filters`, a button above the table while something narrows it, empties these filters and the search). Filters of different columns are combined with AND, the search box applies on top, and Copy Tickers and the exports use the filtered rows. Filters and type overrides are remembered in the browser. `Sticky #` (next to `Filters`, off by default, remembered in the browser) numbers the rows by their rank in the table sorted by the current column before the column filters, so a filtered fund keeps its rank and the numbers keep gaps; the sort, the search and the category and blacklist choices rank again. The catalog starts sorted by Net Assets, largest first, unavailable values sort last in both directions, and every export starts with the `#` column. The action buttons (Copy Tickers, Upload / Drop N-PORT XML, Export .csv, Export .txt, Clear, Blacklist) sit in the `☰ Actions` menu at the right end of the toolbar: `Enter`, `Space` or the down arrow opens it, the arrows move between the items, `Esc` or a click outside closes it. The 📖 button right before ☰ opens the Guide: how the page works and a reference of every column with its type badge and header tooltip, found by one search; ✕, `Esc` or a click on the dim page closes it. The red `Clear` item opens a dialog that lists what can be reset (the selection, searches, sort order, open tab, shown columns, column filters, remembered table views and the blacklist), all ticked the first time and afterwards as they were left at the last OK; `Enter` confirms, `Esc` or a click outside cancels, the theme is always kept, so the page looks like a first visit (also after a reload)

Inside one filter: a space means AND, a comma means OR, a leading `!` means NOT, `?` matches an empty or unavailable value and `!?` a value that is there; a value that is unavailable matches only `?` and negated conditions. An unquoted space ends the value, so quote values that contain one (`>="2024-06-15 09:30"`)

| Type | Examples |
| --- | --- |
| Text | `bank` contains, `"two words"`, `!bank`, `=exact`, `^starts`, `ends$`, `/regex/`, `tech, health` |
| Number, percentage, money | `>10`, `>=10 <50`, `=22` (matches what rounds to 22), `!=22`, `10..50`, `..50`, `10..`, `>1B` and `K` `M` `B` `T` suffixes, an optional `$` or `%` |
| Date, date and time | `>2024-06-01`, `2024` (the whole year), `2024-06` (the whole month), `2024-01..2024-06`, `today`, `yesterday`, `-7d..` (the last 7 days), `+2w`, `-3m`, `-1y` |
| Time | `>09:30`, `09:30..16:00`, `=12:00` (the whole minute) |

The `Columns` menu next to `Filters` lists every column of the ETF table from the first to the last, all of them shown by default, with a search box and the `All`, `Clear`, `Toggle` and `Reset` buttons. `Use` and `Ticker` are listed but locked. Hiding a column only removes it from the table: the filters, the sorting, the exports and Copy Tickers still use it. The choice is remembered in the browser (localStorage, never the data) and the menu is shown on the ETF catalog only

The asset classes are one `Asset classes` multi-select next to the `All ETFs` pill instead of one tab per class: every class is selected by default (= all ETFs), `Only` or unchecking narrows the table, and the `All ETFs` pill is lit only while nothing narrows it (all or none of the classes checked); clicking the pill clears the selection. The choice is remembered in the browser (localStorage, never the data)

## Updating the static Parametric data

```bash
./scripts/update-data.ts
```

The script is directly executable (`#!/usr/bin/env bun`); `bun scripts/update-data.ts` is equivalent. Run `./scripts/update-data.ts --help` to print every control, its default and examples. Defaults are versioned in [`scripts/update-data.config.json`](scripts/update-data.config.json) and every control is an UPPER_CASE environment variable.

Precedence, later wins: file defaults < advanced JSON < nonblank inputs < protected Actions variable/env. In a local run the environment is the last layer, and an explicitly set variable wins even when empty (it clears the control). `PARAMETRIC_<NAME>` takes precedence over `<NAME>`, and the legacy `PARAMETRIC_LIMIT` (`MAX_FETCHES`) and `HISTORICAL_PAGE_SIZE` (`HISTORY_PAGE_SIZE`) aliases still work. Unknown keys, non-scalar values, multiline values and invalid values are rejected before any request or write.

The **Update Parametric ETF data** workflow runs weekly and on demand. It exposes the most common controls as manual inputs and accepts every other control through the `advanced` JSON input (for example `{"STORE_RAW_DOWNLOADS":"true","CATALOG_URL":"https://..."}`); a blank input inherits the file value. the repository secret `SEC_UA`, when set, overrides the SEC User-Agent. The workflow resolves controls with the same `resolveControls` the command line uses and only ever commits `api/parametric`.

### Data sources

| Field | Primary source (reachable from GitHub runners) | Best effort (issuer, may be blocked for datacenter IPs) |
| --- | --- | --- |
| Catalog (the Parametric ETF suite) | the published `api/parametric/index.json`; the tickers resolve to SEC series ids through the [SEC fund ticker table](https://www.sec.gov/files/company_tickers_mf.json) | [eatonvance.com ETFs](https://www.eatonvance.com/products/etfs.html) (client rendered, so read through the rendering proxy); a new fund is discovered only when this read works |
| Name, benchmark | [SEC Form N-PORT-P](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=S000082252&type=NPORT-P&output=atom) (series name, designated index), series feed per fund | issuer JSON `detail` file |
| Inception date | SEC Form 497K summary prospectus ("commenced operations on ..."), series feed + registrant submissions JSON on `data.sec.gov` | issuer `detail` file |
| Expense ratio, gross and net | SEC Form 497K fee table: total annual fund operating expenses (gross) and after fee waiver (net); dated with the prospectus | issuer `detail` file |
| Market price and its date | Yahoo Finance chart API (`regularMarketPrice`, `regularMarketTime`) | issuer `en-pricing` file |
| NAV per share, premium/discount, bid/ask spread, 30-day SEC yield, ISIN, CUSIP | not published in any SEC filing or Yahoo endpoint reachable without a cookie: `null` (ISIN and CUSIP keep an earlier published value, they never change) | issuer `en-pricing`, `en-yield`, `detail` files |
| Net assets (AUM) | SEC Form N-PORT-P net assets, quarter-end, dated with the report period (`aumAsOfDate`) | issuer: shares outstanding x NAV, dated with the NAV |
| Returns, month-end | derived from the Yahoo adjusted daily series, labelled as such | issuer `en-returns` month-end NAV returns (official) |
| Returns, quarter-end | SEC Form N-PORT-P monthly NAV total returns, compounded (year-to-date, one year); the block says so in `quarterEndBasis` | issuer `en-returns` quarter-end row (official) |
| Distributions | Yahoo dividends | issuer `en-distribution` schedule |
| Holdings per fund | SEC Form N-PORT-P for Morgan Stanley ETF Trust (CIK `0001676326`), resolved through the fund's own series id | the issuer's full-holdings download when the page links one |
| Daily history | [Yahoo Finance chart API](https://query1.finance.yahoo.com/v8/finance/chart/PAPI) (`period1`/`period2`, daily bars, dividends) | - |

The issuer (eatonvance.com, product ids in `PARAMETRIC_PRODUCT_IDS`) sits behind an Akamai bot manager: it answers 403 to browser-like and unknown User-Agents and has been seen to answer 403 to GitHub runners, so it is a best-effort source. Issuer reads (the imwebdata JSON files and the catalog) send the User-Agent `curl/8.7.1`, the constant `ISSUER_UA` in `scripts/update-data.ts`: the issuer's rule answers 403 to browser-like and unknown agents and 200 to plain HTTP-library agents (probed 2026-10-03). It is a client string only (no cookies, tokens or other disguise), a deliberate choice of the owner, and the one place to change it; SEC reads keep the contact agent and Yahoo its own. After one denial the request is repeated once through the read-only r.jina.ai rendering proxy (one global gate, at least 3.2 s between starts, a proxy request is retried at most once), and when that is denied too the issuer is skipped for the rest of the run with one notice. SEC EDGAR is requested directly with the contact User-Agent and falls back to the same proxy only after a denial; Yahoo is fetched directly. Each run prints one `[ edgar ]`/`[ issuer ]` line per switch and the fund line shows `updated` or `failed`.

### Metrics and caveats

Each fund carries a derived `metrics` object that powers the catalog columns shared with the sibling sites:

- `ytd` / `tr1y` - official YTD and 1-year NAV returns -> *YTD Return*, *TR 1Y*
- `cagr3y` / `cagr5y` / `cagr10y` - published annualized 3Y/5Y/10Y figures -> *CAGR 3Y/5Y/10Y*
- `tr3y` / `tr5y` / `tr10y` - cumulative 3Y/5Y/10Y figures `(1 + CAGR)^n - 1` -> *TR 3Y/5Y/10Y*
- `siAnn` - since-inception annualized -> *SI Ann.*
- `dividendYield` - indicated yield (regular distributions of a year / last close), an estimate
- `dividendYieldBasis` - short code of the definition behind `dividendYield`, `null` exactly when the yield is `null`; it is stored in `meta.yields.dividendYieldBasis` next to the yield, so a retained fund never pairs a new yield with an old code:

  | Code | Meaning for Parametric |
  | --- | --- |
  | `indicated` | regular distributions of a year / last close; the only code produced today, the issuer publishes no dividend yield |
  | `official-other` | a yield published by the issuer (not published today); its definition is not documented |
  | `official-trailing-12m`, `official-distribution-rate`, `computed-trailing-12m` | part of the shared vocabulary, not used by this brand |

- `secYield` - 30-day SEC yield when the catalog publishes it
- Swing metrics (shared `swing` block, the formulas of the Stocks feed) from the split-adjusted, not dividend-adjusted daily `Close` column of the published history, with the last close as the price; `null` (never `0`) when the history is too short:
  - `pctFrom52wHigh` - last close against the highest close of the last 52 weeks, in percent
  - `athPrice`, `athDate`, `athBasis` - highest close of the whole history, its date and the history it covers (`daily closes since <first date>`)
  - `pctFromAth` - last close against `athPrice`, in percent
  - `volatility1y` - annualized volatility of the last 252 daily log returns, in percent (needs 253 closes)
  - `sigmaFromMean60d` - distance of the last close from the mean of the last 60 closes, in sample standard deviations
  - `high60d`, `low60d` - highest and lowest of the last 60 closes
- Dividend metrics (shared `dividends` block, the formulas of the Stocks feed) from the Yahoo Finance dividend events of the daily chart since listing (split adjusted; the published distribution table is not), one request per fund the run updates; a failed or truncated chart keeps the published values; `null` (never `0`) when unknown:
  - `dividendRate` - the last N regular distributions (N 52, 12, 4, 2, 1 by `payFrequency`) counted back from the newest while it is within 1.5 periods of the last bar, else the regular ones of the last 12 calendar months; a special distribution (more than 3 times the usual one) is left out, a cut of a quarterly or slower payer counts at its new level
  - `dividendGrowth`, `dividendGrowth3y`, `dividendGrowth5y` - last complete calendar year against 1, 3, 5 years earlier (3 and 5 as a yearly rate), the listing year is never a base
  - `dividendStreak` - complete calendar years in a row with a higher sum
  - `dividendCut10y` - `true` when a year of the last 10 paid more than 20% less than its base year and the next year did not come back
  - `paymentsPerYear` - the regular distributions summed in `dividendRate`
  - `payFrequency` - `weekly`, `monthly`, `quarterly`, `semiannual`, `annual` or `irregular` from the calendar months of the distributions with ex-dates in the last 12 months; `null` for a fund under a year old that is not visibly monthly
- Benchmark metrics (shared `benchmark` block) against SPY and QQQ from the same Yahoo daily chart (`close` for price metrics, `adjclose` for total-return metrics), read from the same Yahoo request as the dividend metrics, plus one SPY and one QQQ chart per run; horizons start on the calendar date 1, 3, 5 or 10 years before the last bar; a failed or incomplete chart keeps the published values; `null` (never `0`) for a fund younger than the horizon:
  - `perf1y`, `perf3y`, `perf5y`, `perf10y`, `perfSi` - price return over the horizon and since listing (split adjusted, dividends not included), in percent
  - `maxDrawdown1y`, `maxDrawdown3y`, `maxDrawdown5y`, `maxDrawdown10y` - deepest fall from a running peak of the adjusted close, in percent
  - `vsSpy1y` ... `vsSpy10y`, `vsQqq1y` ... `vsQqq10y` - total-return CAGR minus the benchmark's over the same dates, in percentage points a year
  - `beta1ySpy`, `corr1ySpy`, `beta1yQqq`, `corr1yQqq` - beta and correlation of the last 252 daily log returns against the benchmark
  - `upCapture3ySpy`, `downCapture3ySpy`, `upCapture3yQqq`, `downCapture3yQqq` - upside and downside capture over the last 36 complete months, in percent
  - `relStrength3mSpy`, `relStrength3mQqq` - 3-month price return minus the benchmark's, in percentage points
  - `stressReturnSpy`, `stressBasisSpy`, `stressReturnQqq`, `stressBasisQqq` - total return during the benchmark's latest fall of 10% or more in the last 5 years, and that episode (`SPY -19% 2025-02-19 to 2025-04-08`)
  - `benchmarkAsOf` - last date the fund and SPY (else QQQ) have in common
- Price ranges (shared `price-ranges` block, the rules of the Stocks feed and of the workspace pattern `price-ranges-feed`) in `api/parametric/ranges.json`, not in `index.json`: per fund the lowest and highest daily close (split adjusted, not dividend adjusted) of nine windows `1W`, `1M`, `1Q`, `6M`, `1Y`, `2Y`, `3Y`, `5Y`, `10Y`, with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A window starts 7 days (1W) or 1 to 120 calendar months before the last close and includes that day; a window the fund is too young for is `null` in `low` and `high` (never a range since listing). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a range moved
- Candles (shared `candles` block, the rules of the Stocks feed and of the workspace pattern `candles-feed`) in `api/parametric/candles.json`, not in `index.json`: per fund the last three candles (the one before the previous, the previous, the current) of `D`, `W`, `M`, `Q`, `Y` by daily closes (split adjusted, not dividend adjusted; a candle is `[start, low, high, close]`, a week starts on Monday, `null` for a period without bars) and the highest close before the previous and before the current month (`ath`), with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a candle moved
- `returnsBasis` - mandatory non-empty label of how the returns were computed: `official Eaton Vance / MSIM month-end NAV returns (fund detail page)`, `derived from the Yahoo Finance adjusted daily series, not official NAV returns`, or a `mixed: ...` text when official figures are completed with Yahoo-derived estimates for the periods the issuer does not publish
- `performanceAsOf` - mandatory ISO `YYYY-MM-DD` date the returns are as of: the "As of" date of the issuer's Returns table when the figures are official (not the NAV date), or the last Yahoo close date when they are derived; `null` only when truly unknown. Both fields are the last two keys of `metrics` and are repeated in `returns` of each fund's `meta.json`

Caveats:

- Official figures win: when the issuer answers in the same run, returns, expense ratios, NAV and market price come from its data service; otherwise the fee table and inception date come from the SEC 497K summary prospectus (dated, `expense.source` names the accession) and the market price from Yahoo. `terValue` is the net expense ratio, `terGrossValue` the gross one. Without the issuer there is no per-share NAV in any runner-reachable source, so `navValue`, `premiumDiscountValue` and `secYield` are `null` (never a stale published value presented as current) and `meta.nav.source` says why. `aumValue` is the issuer's shares outstanding x NAV, dated with the NAV, or else the SEC N-PORT-P net assets labelled with the older report date (`aumAsOfDate`, `meta.aum.source`). Where the issuer publishes no return (or is blocked), `metrics` are derived from the Yahoo adjusted series and labelled as estimates in `returnsBasis`, with `performanceAsOf` the last Yahoo day; the SEC quarter-end figures live only in `returns.quarterEnd` (as of the report quarter, basis in `quarterEndBasis`), never mixed into the month-end block. Derived values never replace a published official one. The market-price returns row is parsed separately and is not used for the NAV metrics
- The page publishes the premium/discount in dollars; the percentage is computed from the page's own NAV and market price, and the dollar figure is kept alongside
- As-of dates and sources are recorded per block in each fund's `meta.json` (`nav.asOfDate`, `aum.asOfDate`, `holdings.asOfDate`, `*.source`)
- Partial issuer answers: each of the five issuer JSON files (detail, pricing, returns, yield, distribution) counts as loaded only when its own container is present; an empty object, an error page or a cut file is a failed read of that section, and the section published before (pricing with its dates, SEC yield, month-end returns with `returnsBasis`/`performanceAsOf`, distributions, identity and fees) is kept as one unit with one `[ kept ]` line per fund. Only a fully loaded file that lacks a field gives `null`
- Funds with a `funds/<T>/meta.json` that are neither in the previous index nor in the current catalog keep a row in `index.json`, rebuilt from their `meta.json`
- An unavailable value is `null` or `—`, never `0`; an honest null from a successful read stays null. A fund is refreshed when at least one official source (issuer or SEC EDGAR) answered for it; when none did, the published fund is kept exactly as it was and the fund line says `failed`, so a derived return is never relabelled official and `returnsBasis`/`performanceAsOf` always travel with the returns they describe. An active filter range excludes funds whose value is unavailable
- Holdings tickers: issuer and N-PORT-P rows of bonds, repos, futures, options, money-market funds and other non-equity securities keep an empty ticker, because issuer codes would collide across funds in the Watchlist. N-PORT-P positions carry no ticker, so an equity traded in USD with a U.S. ISIN (or none) gets one from the SEC company ticker table by issuer name; a ticker that would land on two different securities (two share classes filed under one name) and every non-U.S. listing stay `-`. N-PORT identifiers are the position's own (a derivative never takes its reference security's CUSIP), CUSIP `000000000` is missing, and a missing weight or value stays empty, never `0`
- Holdings layout: the product page lists only the top ten positions, so the full sheet is the issuer's CSV when the page links one, otherwise the fund's own N-PORT-P filing (series ids `S000082252` PAPI, `S000082250` PHEQ, `S000088098` PEPS), read from the trust's own EDGAR folder; a filing of another series is rejected. The filing with the newest report period decides (an amendment of an older period filed later does not), and it replaces the published holdings only when its report period is strictly newer than theirs; otherwise the published sheet is kept, also when the newest document fails to load. N-PORT-P weights are already percent of net assets and are kept as filed, without forcing them to sum to 100%
- Dates: published history dates (`Oct 01 2026`), month-name and U.S. dates are read as plain calendar text, never through the machine's timezone, so a run gives the same output in any timezone
- A fund younger than one year (calendar anniversary of its inception, inclusive) publishes no 1-year or since-inception return, and no 3, 5 or 10-year one before those anniversaries, official or derived
- `NEW FUNDS: ...` is printed (and added to the step summary) when a fund is published for the first time, also when its first read failed and a later run succeeds; `NEW FUNDS (not published yet): ...` names new catalog funds whose first read failed. A catalog-only row that the live catalog no longer lists (for example an old mistyped `TICKERS` entry) is dropped
- Distributions: the issuer's published schedule (net investment income plus capital gains) wins; Yahoo dividends fill the gaps; zero or blank rows are skipped
- A bounded run (`MAX_FETCHES` above 0) resumes after the cursor saved in `api/parametric/update-state.json` (only funds that pass the filters count, it wraps around and is valid only for the filter set it was saved under); an unfiltered full pass clears it, a filtered run never touches it. The run stops taking new funds after 25 minutes and still writes the index; the exit code is non-zero only when every selected fund failed and no source answered a single request, so a partial outage that kept the published funds does not turn the weekly job red. Funds that are not selected or fail keep their previously published data

### Update controls

| Environment variable | Default | Meaning |
| --- | --: | --- |
| `MAX_FETCHES` | `0` | Batch size: a positive value continues after the saved cursor, `0` or empty is a full pass over every fund |
| `REQUEST_SLEEP` | `3` | Minimum delay in seconds between direct request starts within each worker lane, including retries. Proxy requests ignore it and use the global 3.2 s proxy gate |
| `CONCURRENCY` | `1` | Fund workers (integer >= 1). Direct requests are paced per worker, so N workers give about N times the throughput. Once issuer or SEC traffic switches to the r.jina.ai rendering proxy, all proxy request starts share one global gate (minimum 3.2 s apart, whatever REQUEST_SLEEP or CONCURRENCY say) and a proxy request is retried at most once |
| `TICKERS` | all | Space-, comma- or semicolon-separated ticker allowlist, applied before `MAX_FETCHES`; a ticker that is neither in the live catalog nor a published fund is an error before any fund request (nothing is written) |
| `AUM` | `:` | Net assets range `min:max`; bounds are USD amounts with optional `K`/`M`/`B`/`T`, or a preset `nano`, `micro`, `small`, `mid`, `large`; a bad bound or more than one colon is an error |
| `TER` | `:` | Expense ratio range in percent, strict `min:max` |
| `DIVIDEND_YIELD` | `:` | Indicated dividend yield range in percent |
| `SEC_YIELD` | `:` | Published 30-day SEC yield range in percent |
| `PERFORMANCE_YTD`, `PERFORMANCE_1Y`, `PERFORMANCE_3Y`, `PERFORMANCE_5Y`, `PERFORMANCE_10Y` | `:` | NAV return ranges; 3Y/5Y/10Y are annualized |
| `TOTAL_RETURN_YTD`, `TOTAL_RETURN_1Y`, `TOTAL_RETURN_3Y`, `TOTAL_RETURN_5Y`, `TOTAL_RETURN_10Y` | `:` | Cumulative total-return ranges |
| `HOLDINGS_PAGE_SIZE` | `250` | Rows in each generated holdings JSON page (integer >= 1) |
| `HISTORY_PAGE_SIZE` | `1000` | Rows in each generated daily-history JSON page (integer >= 1) |
| `MAX_RETRIES` | `2` | Retries after the initial request (integer >= 1); 403/408/425/429/5xx are retried with backoff, other HTTP errors fail promptly |
| `HISTORY_RANGE` | `max` | Yahoo history window: `max` or `Ny`, for example `5y`; it sets the request's `period1`; a window keeps the older published history and distributions (rescaled by the overlapping days), and a window that does not join them keeps the published history |
| `SEC_UA` | the line of `~/.config/daggerok/sec-ua` | SEC User-Agent with your contact (`<your name> <your email>`); SEC policy requires automated tools to declare one. Never in a repo file. Order: the environment variable `SEC_UA` (your shell; in the workflow the repository secret `SEC_UA`, masked, passed only to the updater step, never a workflow input), else the one line of `~/.config/daggerok/sec-ua` (outside every repo: the first run of `investments/scripts/update-data.sh` asks for it once and saves it there), else blank: no request reaches SEC EDGAR, the EDGAR fallback is skipped with one `[ notice    ]` line and the published data is kept. Redacted in logs |
| `SKIP_YAHOO` | `false` | Keep previous history and dividends |
| `SKIP_ISSUER` | `false` | Never contact the issuer (catalog and product data); SEC EDGAR and Yahoo carry the fund; cached data is never deleted |
| `EDGAR_FALLBACK` | `true` | Read SEC EDGAR for the fund: N-PORT-P holdings, net assets and monthly returns, and the 497K fees and inception date. `false` disables every SEC read (then only the issuer and Yahoo can refresh a fund) |
| `STORE_RAW_DOWNLOADS` | `false` | Keep the fetched product page and holdings sheet under each fund's `raw/`; never cookies or auth headers |
| `CATALOG_URL` | official catalog URL | Optional catalog mirror URL |
| `USE_SYSTEM_CA` | `auto` | TLS trust store: `auto` restarts the updater once with Bun's `--use-system-ca` when a request fails with an untrusted-certificate error; `true` always uses the system CA store; `false` never restarts. Not an individual workflow input: use `advanced`, the config file or the CLI environment |
| `VERBOSE` | `false` | Show per-provider fallback and retry diagnostics |

Filters combine with AND logic, and `TICKERS` does not override them.

The data commit of the workflow (and of `investments/scripts/update-data.sh`) is the shared `scripts/data-commit.ts`: a run whose values did not change commits nothing (our own `generatedAt`-like stamps are ignored, issuer dates such as `asOf` are data), every data commit is `chore(data): update data`, and 10 or more data commits in a row at the tip of `main` become one commit (`--force-with-lease`, the files stay the same and no other commit is rewritten; repository variable `SQUASH_AFTER`, `0` = never).

The data schedule of the workflow: it starts every workday at 8:13, 12:14, 16:24 and 22:18, and on Saturday at 8:13 New York time, minutes computed for this repo from measured run times so that the data apps sharing a source start one after another instead of all at once. `scripts/slot-guard.ts` lets one successful run serve a slot (from one planned start to the next, read from the workflow's own cron lines): a late or second automatic start (the schedule, or a dispatch with `advanced` `{"starter":"..."}`) ends green in seconds, a manual run always runs. When every fund failed (the provider refused the runner), the workflow starts itself once more on a fresh runner (`advanced` `{"attempt":2}`), never more than once.

### Examples

```bash
./scripts/update-data.ts -l 3   # for tests: 3 funds, same as MAX_FETCHES=3
TICKERS="PAPI PHEQ PEPS" ./scripts/update-data.ts
CONCURRENCY=15 REQUEST_SLEEP=3 ./scripts/update-data.ts
MAX_FETCHES=3 ./scripts/update-data.ts
AUM="100M:" TER=":0.5" ./scripts/update-data.ts
PERFORMANCE_1Y="5:" HISTORY_RANGE=5y ./scripts/update-data.ts
```

## TypeScript and verification

The browser app is built with Parcel and Tailwind CSS v4: `src/index.html` carries the markup and the theme init, `src/main.tsx` is the TypeScript app and `src/index.css` holds the Tailwind import and the component styles. `bun run build` writes `dist/` (the `api/` feed is copied to `dist/api`), `bun run build-github-pages` does the same with the `/Parametric/` public URL, and `.github/workflows/github-pages.yml` deploys `dist/` to GitHub Pages. `bun run serve` starts the Parcel dev server. No `tsconfig.json` is needed: Bun runs the updater TypeScript out of the box, and the updater has no runtime dependencies.

Verification before every publish:

```bash
bun install --frozen-lockfile
bun test
bun build --target=bun scripts/update-data.ts --outfile=/dev/null
git diff --check
```

## Brands table

| Brand | Where to get the data |
| --- | --- |
| **AAM** | [aamlive.com](https://www.aamlive.com/ETF) \| [AAM](https://daggerok.github.io/AAM/) |
| **abrdn (Aberdeen)** | [aberdeeninvestments.com](https://www.aberdeeninvestments.com/en-us/investor/funds/etfs) \| [aberdeen](https://daggerok.github.io/aberdeen/) |
| **Amplify** | [amplifyetfs.com](https://amplifyetfs.com/) \| [Amplify](https://daggerok.github.io/Amplify/) |
| **ARK Invest** | [ark-funds.com](https://www.ark-funds.com/our-etfs/) \| [ARK](https://daggerok.github.io/ARK/) |
| **Capital Group** | [capitalgroup.com](https://www.capitalgroup.com/advisor/investments/exchange-traded-funds.html) \| [Capital-Group](https://daggerok.github.io/Capital-Group/) |
| **Fidelity** | [fidelity.com](https://www.fidelity.com/etfs) \| [Fidelity](https://daggerok.github.io/Fidelity/) |
| **First Trust** | [ftportfolios.com](https://www.ftportfolios.com/Retail/etf/etflist.aspx) \| [First-Trust](https://daggerok.github.io/First-Trust/) |
| **Franklin Templeton** | [franklintempleton.com](https://www.franklintempleton.com/investments/options/exchange-traded-funds) \| [Franklin](https://daggerok.github.io/Franklin/) |
| **Global X** | [globalxetfs.com/explore](https://www.globalxetfs.com/explore) \| [Global-X](https://daggerok.github.io/Global-X/) |
| **Goldman Sachs** | [am.gs.com](https://am.gs.com/en-us/individual/funds?locale=en-us&audience=individual&sf=funds&filters=funds%7CETF&limit=100) \| [Goldman-Sachs](https://daggerok.github.io/Goldman-Sachs/) |
| **Invesco** | [invesco.com](https://www.invesco.com/us/en/financial-products/etfs.html) \| [Invesco](https://daggerok.github.io/Invesco/) |
| **iShares** | [ishares.com](https://www.ishares.com/) \| [iShares](https://daggerok.github.io/iShares/) |
| **JPMorgan** | [am.jpmorgan.com](https://am.jpmorgan.com/us/en/asset-management/adv/products/fund-explorer/etf) \| [JPMorgan](https://daggerok.github.io/JPMorgan/) |
| **NEOS** | [neosfunds.com](https://neosfunds.com/#explore-etfs) \| [Neos](https://daggerok.github.io/Neos/) |
| **Northern Trust** | [etfs.ntam.northerntrust.com](https://etfs.ntam.northerntrust.com/us/en/individual/funds) \| [Northern-Trust](https://daggerok.github.io/Northern-Trust/) |
| **Pacer ETFs** | [paceretfs.com](https://www.paceretfs.com/products/) \| [Pacer](https://daggerok.github.io/Pacer/) |
| **Parametric** | [eatonvance.com](https://www.eatonvance.com/products/etfs.html) \| [Parametric](https://daggerok.github.io/Parametric/) |
| **ProShares** | [proshares.com](https://www.proshares.com/our-etfs/find-proshares-etfs) \| [ProShares](https://daggerok.github.io/ProShares/) |
| **Schwab** | [schwabassetmanagement.com](https://www.schwabassetmanagement.com/products) \| [Schwab](https://daggerok.github.io/Schwab/) |
| **SP Funds** | [sp-funds.com](https://www.sp-funds.com/) \| [SP-Funds](https://daggerok.github.io/SP-Funds/) |
| **SPDR** | [ssga.com](https://www.ssga.com/us/en/intermediary/etfs/fund-finder) \| [SPDR](https://daggerok.github.io/SPDR/) |
| **Sprott ETFs** | [sprottetfs.com](https://sprottetfs.com/) \| [Sprott](https://daggerok.github.io/Sprott/) |
| **Tema ETFs** | [temaetfs.com](https://temaetfs.com/funds) \| [Tema](https://daggerok.github.io/Tema/) |
| **Themes ETFs** | [themesetfs.com/etfs](https://themesetfs.com/etfs) \| [Themes](https://daggerok.github.io/Themes/) |
| **VanEck** | [vaneck.com](https://www.vaneck.com/us/en/etf-mutual-fund-finder/) \| [VanEck](https://daggerok.github.io/VanEck/) |
| **Vanguard** | [investor.vanguard.com](https://investor.vanguard.com/etf/list) \| [Vanguard](https://daggerok.github.io/Vanguard/) |
| **VictoryShares** | [vcm.com VictoryShares ETFs](https://www.vcm.com/products/victoryshares-etfs/victoryshares-etfs-list) \| [VictoryShares](https://daggerok.github.io/VictoryShares/) |
| **WisdomTree** | [wisdomtree.com](https://www.wisdomtree.com/investments) \| [WisdomTree](https://daggerok.github.io/WisdomTree/) |
| **Xtrackers** | [etf.dws.com](https://etf.dws.com/en-us/etf-products/) \| [Xtrackers](https://daggerok.github.io/Xtrackers/) |

## Sibling applications

| Application | Data provider | Repository |
| --- | --- | --- |
| AAM | Official AAM catalog/detail HTML + full holdings XLS + SEC N-PORT holdings fallback + Yahoo market history/dividends | [AAM](https://github.com/daggerok/AAM) |
| abrdn (Aberdeen) | Official Aberdeen gateway + SEC N-PORT holdings fallback + Yahoo history/dividends | [aberdeen](https://github.com/daggerok/aberdeen) |
| Amplify | Amplify ETFs Firestore data feed + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Amplify](https://github.com/daggerok/Amplify) |
| ARK Invest | ark-funds.com fund pages + overview/NAV-history/performance JSON + official daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance distributions/history fallback | [ARK](https://github.com/daggerok/ARK) |
| Capital Group | Official Capital Group fund data + SEC N-PORT holdings fallback + Yahoo history fallback | [Capital-Group](https://github.com/daggerok/Capital-Group) |
| Fidelity | SEC EDGAR N-PORT-P + Yahoo Finance | [Fidelity](https://github.com/daggerok/Fidelity) |
| First Trust | ftportfolios.com official ETF list + fund summary, holdings, distribution and price-history export pages + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history fallback | [First-Trust](https://github.com/daggerok/First-Trust) |
| Franklin Templeton | franklintempleton.com ETF listings + product pages + SEC EDGAR N-PORT-P | [Franklin](https://github.com/daggerok/Franklin) |
| Global X | globalxetfs.com Next.js catalog and fund pages + dated full-holdings CSV | [Global-X](https://github.com/daggerok/Global-X) |
| Goldman Sachs | am.gs.com fund data API (catalog, fund details, daily full holdings) + SEC EDGAR N-PORT-P holdings fallback | [Goldman-Sachs](https://github.com/daggerok/Goldman-Sachs) |
| Invesco | invesco.com fund pages and sitemap + official Invesco fund API (monthly returns, NAV, AUM, yields, daily holdings, expense ratio) + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Invesco](https://github.com/daggerok/Invesco) |
| iShares | iShares (BlackRock) product workbooks | [iShares](https://github.com/daggerok/iShares) |
| JPMorgan | am.jpmorgan.com fund explorer + product-data JSON | [JPMorgan](https://github.com/daggerok/JPMorgan) |
| NEOS | neosfunds.com lineup table + official fund pages + daily holdings CSV | [Neos](https://github.com/daggerok/Neos) |
| Northern Trust | etfs.ntam.northerntrust.com funds list + per-fund CSV/JSON downloads | [Northern-Trust](https://github.com/daggerok/Northern-Trust) |
| Pacer ETFs | paceretfs.com product catalog and fund pages (Cloudflare WAF; r.jina.ai proxy fallback) + SEC EDGAR N-PORT-P (Pacer Funds Trust) + Yahoo Finance history/dividends | [Pacer](https://github.com/daggerok/Pacer) |
| Parametric | eatonvance.com ETF catalog and Parametric product pages + SEC EDGAR N-PORT-P holdings + Yahoo Finance history/dividends | [Parametric](https://github.com/daggerok/Parametric) |
| ProShares | proshares.com ETF finder + fund pages + official data host | [ProShares](https://github.com/daggerok/ProShares) |
| Schwab | schwabassetmanagement.com product pages + CSV exports | [Schwab](https://github.com/daggerok/Schwab) |
| SP Funds | sp-funds.com homepage catalog, fund pages and daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [SP-Funds](https://github.com/daggerok/SP-Funds) |
| SPDR | SSGA / State Street public feeds | [SPDR](https://github.com/daggerok/SPDR) |
| Sprott ETFs | sprottetfs.com fund pages + SEC EDGAR N-PORT-P (Sprott Funds Trust) + Yahoo Finance history/dividends | [Sprott](https://github.com/daggerok/Sprott) |
| Tema ETFs | Tema official fund pages + dated daily holdings CSV; SEC EDGAR N-PORT-P holdings fallback only + Yahoo Finance price/history/dividend fallback | [Tema](https://github.com/daggerok/Tema) |
| Themes ETFs | themesetfs.com catalog + daily holdings CSV + Yahoo Finance history/dividends + SEC N-PORT-P holdings fallback | [Themes](https://github.com/daggerok/Themes) |
| VanEck | vaneck.com ETF finder + product pages | [VanEck](https://github.com/daggerok/VanEck) |
| Vanguard | Vanguard product pages + SEC EDGAR N-PORT-P | [Vanguard](https://github.com/daggerok/Vanguard) |
| VictoryShares | VCM VictoryShares catalog and product JSON + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance adjusted-market-price history | [VictoryShares](https://github.com/daggerok/VictoryShares) |
| WisdomTree | WisdomTree product table + SEC EDGAR N-PORT-P + Yahoo Finance | [WisdomTree](https://github.com/daggerok/WisdomTree) |
| Xtrackers | Official DWS catalog/US sitemap + PDP/XLSX + SEC N-PORT-P holdings fallback + Yahoo Finance daily prices/history/dividends | [Xtrackers](https://github.com/daggerok/Xtrackers) |

## License

[MIT - same as all sibling ETF repositories.](./LICENSE)

Parametric® and the fund names/tickers referenced here are trademarks of Morgan Stanley / Parametric Portfolio Associates LLC. This is an independent, unofficial tool; it is not affiliated with, endorsed by, or sponsored by Morgan Stanley, Parametric Portfolio Associates LLC, Eaton Vance or Morgan Stanley Investment Management. All data is reproduced from the issuers' own public fund pages, public SEC EDGAR filings and Yahoo Finance for research purposes. All other trademarks, including index names, are the property of their respective owners.
