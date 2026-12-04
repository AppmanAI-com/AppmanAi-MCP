<div align="center">

<img src=".github/assets/cover.png" alt="AppmanAI — give your AI real App Store and Google Play data">

# AppmanAI MCP

Keyword demand, rank history, top charts, competitors, reviews, ratings, installs and revenue —
across **100+ countries**, answered inside your chat instead of a dashboard.

[![Website](https://img.shields.io/badge/website-appmanai.com-111827?style=flat-square)](https://appmanai.com)
[![Docs](https://img.shields.io/badge/docs-API_reference-111827?style=flat-square)](https://appmanai.com/docs/)
[![Tools](https://img.shields.io/badge/tools-44-111827?style=flat-square)](#tools)
[![License](https://img.shields.io/badge/license-MIT-111827?style=flat-square)](LICENSE)

<br>

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://claude.ai/directory/appmanai)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=appmanai&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcHBtYW5haS5jb20vYXBpL21jcCJ9)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-0098FF?style=for-the-badge)](https://insiders.vscode.dev/redirect/mcp/install?name=appmanai&config=%7B%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fappmanai.com%2Fapi%2Fmcp%22%7D)

</div>

---

## Without AppmanAI

Ask an assistant about your app's market and it answers from training data — a snapshot
of some stores, some countries, some year ago:

- Keyword advice with no idea what people actually search for
- "Competitors" it inferred from a name rather than the store's own graph
- Rank claims it cannot check, stated with the same confidence as facts
- Nothing at all for the 90+ countries outside the US

## With AppmanAI

Your agent calls the stores. Every number in the answer came back from a live query, and
the agent tells you what each call cost.

```txt
Which keywords do my three UK competitors rank top-10 for that I don't?
```

```txt
Profile the keyword "habit tracker" on the US App Store — is it worth chasing?
```

```txt
My rank for "meditation" dropped 12 places last week. Was that me, or the algorithm?
```

```txt
What do users actually complain about in the reviews of com.example.app?
```

```txt
Where in the world does "budget planner" have enough demand to justify a launch?
```

---

## Install

AppmanAI is a **remote MCP server**. There is nothing to download and no API key to paste —
you add one URL, sign in, and the tools appear:

```
https://appmanai.com/api/mcp
```

Authentication is OAuth 2.1: your client opens a browser, you approve once, and it stores
the token. **New accounts get 5,000 credits for their first 7 days, then 200 a month — no card.**

<table>
<tr><th align="left">Client</th><th align="left">How</th></tr>
<tr>
<td><b>Claude</b><br><sub>web · desktop · mobile</sub></td>
<td>

[**Add AppmanAI to Claude →**](https://claude.ai/directory/appmanai)

Listed in Claude's connector directory: *Customize → Connectors → Discover*, search
AppmanAI, **Connect**, **Allow**. Or add it by hand as a custom connector
(*Customize → Connectors → Add*) with the URL.

</td>
</tr>
<tr>
<td><b>Claude Code</b></td>
<td>

```bash
claude mcp add --transport http appmanai https://appmanai.com/api/mcp
```

</td>
</tr>
<tr>
<td><b>Cursor</b></td>
<td>

[**One-click install →**](https://cursor.com/en/install-mcp?name=appmanai&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcHBtYW5haS5jb20vYXBpL21jcCJ9) · or add to `mcp.json`:

```json
{ "mcpServers": { "appmanai": { "url": "https://appmanai.com/api/mcp" } } }
```

</td>
</tr>
<tr>
<td><b>VS Code</b></td>
<td>

[**One-click install →**](https://insiders.vscode.dev/redirect/mcp/install?name=appmanai&config=%7B%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fappmanai.com%2Fapi%2Fmcp%22%7D) · or add to `mcp.json`:

```json
{ "servers": { "appmanai": { "type": "http", "url": "https://appmanai.com/api/mcp" } } }
```

</td>
</tr>
<tr>
<td><b>Codex</b></td>
<td>

```bash
codex mcp add appmanai --url https://appmanai.com/api/mcp
```

</td>
</tr>
<tr>
<td><b>Gemini CLI</b></td>
<td>

```bash
gemini mcp add appmanai https://appmanai.com/api/mcp --transport http
```

</td>
</tr>
<tr>
<td><b>Anything else</b></td>
<td>

Bridge it over stdio with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{ "mcpServers": { "appmanai": { "command": "npx", "args": ["-y", "mcp-remote", "https://appmanai.com/api/mcp"] } } }
```

</td>
</tr>
</table>

<details>
<summary><b>What the three steps look like</b></summary>

<br>

**1 · Find AppmanAI under Connectors → Discover**

<img src=".github/assets/connector-directory.png" alt="Claude's Connectors → Discover tab with the AppmanAI connector in the search results" width="620">

**2 · Sign in and click Allow**

<img src=".github/assets/authorize.png" alt="The AppmanAI authorize screen" width="620">

**3 · The tools answer in chat**

<img src=".github/assets/answer-in-chat.jpg" alt="AppmanAI answering a keyword question in Claude" width="620">

</details>

---

## Tools

44 tools. Costs are in credits and are the **real** numbers the server charges —
this section is generated from the live catalogue by
[`scripts/generate-tool-table.mjs`](scripts/generate-tool-table.mjs), so what is published
here cannot drift from what you are billed.

<!-- tools:start -->

<details>
<summary><b>Apps</b> — 9 tools, 2–10 credits</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `app_search` | 2 | Search a store for apps matching a name or phrase. Returns matching apps with their package ids — the way to resolve a name into a package id for the other tools. |
| `app_similar` | 5 | List the apps the store itself considers similar to a given app (title, developer, icon). The quickest way to build a competitor set from one seed app. |
| `app_metrics_metadata` | 3 | Fetch the full store listing for one app (title, developer, ratings, category, metadata, whether it shows ads or sells in-app purchases, and their price range and the purchase items the store lists with prices) by its package id. If you only have the app name, call app_search first to resolve it. |
| `app_metrics_metadata_batch` | 8 | Fetch store listings for a list of package ids in one call — the bulk form of app_metrics_metadata. Use it when comparing apps, instead of one call per app. |
| `app_metrics_ratings_worldwide` | 6 | An app's current rating and per-star vote counts in every country it is listed in. Use it to see where an app is rated well or badly; app_metrics_ratings_history tracks one country over time. |
| `app_metrics_ratings_history` | 5 | An app's average rating and star breakdown over time in one country — a dated series for charting whether a release helped or hurt. app_metrics_ratings_worldwide gives the current picture across all countries instead. |
| `app_reviews` | 4 | Read real user reviews of an app: author, star rating, text and date, 40 per page. Use it to find out what users actually complain about or praise. On Google Play, page through in order (1, 2, 3…) while `has_more` is true, each page within about an hour of the previous one and with the same sort_type; skipping ahead fails with PAGE_EXPIRED (not charged), so start again from page 1. The App Store serves a single page: there is no page 2 on ios. |
| `app_metrics_installs_history` | 10 | An app's total installs worldwide, at most one point per day (days without data are absent), with `daily` — the gain per day since the previous point (null on a first point with no earlier data and on a day the total fell). For growth over the window, subtract the first `total` from the last. Worldwide only: there is no per-country figure. Google Play figures are Google's exact install count, and `total_bucket` is the range its store page shows. Apple publishes no install counts, so App Store figures are an estimate: approximate for any single app, most reliable as a trend over time or between similar apps, and to be presented to the user as an estimate. Pick the window with `from` / `to`; the last 30 days by default. |
| `app_metrics_revenue_worldwide` | 10 | An app's estimated revenue from store purchases over the last 30 days: worldwide `gross` (what users paid) and `net` (what the developer keeps after the store's commission), each with a `low`–`high` range and a size `bucket`, plus the split by country, largest first. Neither store publishes revenue, so these are estimates on both stores: approximate for any single app, best for sizing an app or comparing apps, and to be presented to the user as estimates. An app the store lists no purchases for reads 0. Figures are in USD unless `currency` is given. |

</details>

<details>
<summary><b>Keywords by app</b> — 7 tools, 2–12 credits</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `keyword_app_metrics_rankings` | 2 | Where one app currently ranks in search results for one keyword. The direct answer to "am I ranking for this?". A rank of 0 means the app is not in the results. |
| `keyword_app_metrics_rankings_batch` | 9 | One app's rank for a list of keywords in a single call. Use it to check a whole keyword set at once instead of calling keyword_app_metrics_rankings repeatedly. A rank of 0 means the app is not in the results. |
| `keyword_app_metrics_rankings_history` | 6 | One app's rank for a keyword over time — the series to chart when asking whether a change helped. Pick the window with `period`. A rank of 0 means the app is not in the results. |
| `keyword_app_metrics_rankings_worldwide` | 12 | One app's rank for a keyword in every country at once. Use it to find the markets where the app already ranks, before spending calls per country. A rank of 0 means the app is not in the results. |
| `keyword_app_suggestions` | 6 | List the keywords a specific app is recommended for / ranks on in a store/country, by its package id. The direct way to answer "what keywords does this app rank for?". If you only have the app name, call app_search first to resolve it. A rank of 0 means the app is not in the results. |
| `keyword_app_competitors` | 6 | List keywords that the competitors of one app rank for, with their popularity (SAP) and that app's own rank where it has one. Use it to find the gaps — keywords rivals own and this app does not. keyword_app_suggestions covers what the app itself already ranks for. |
| `keyword_app_overlap` | 7 | Given a set of apps, list the keywords they compete on, each with its popularity (SAP) and every app's rank for it. Use it to compare a whole competitor set head-to-head on one keyword list; keyword_app_competitors starts from a single app instead. |

</details>

<details>
<summary><b>Keywords</b> — 8 tools, 4–12 credits</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `keyword_metrics` | 4 | Get the ASO profile of a keyword: search-ads popularity (SAP), difficulty, and languages. Use it to judge whether a keyword is worth targeting. |
| `keyword_metrics_sap` | 4 | Get just the search-ads popularity (SAP, 0-100) of one keyword in a country, across both stores. The cheapest popularity check; keyword_metrics adds difficulty and languages. |
| `keyword_metrics_sap_batch` | 9 | Get the search-ads popularity (SAP) of many keywords in one call. Use it to rank a whole keyword list by demand before profiling the promising ones. |
| `keyword_metrics_volatility` | 8 | How much the store's ranking algorithm moved in one country over a period. High volatility means rank changes are the store's doing, not yours — check it before blaming a release. |
| `keyword_metrics_volatility_worldwide` | 12 | Ranking-algorithm volatility for one date across every country, so you can tell a global store change from a local one. |
| `keyword_top_apps` | 5 | List the apps that rank highest for a keyword in a store/country — the search results a user sees. Use it to find the incumbents / competitors for a keyword. |
| `keyword_suggestions` | 5 | Expand a seed keyword into related keyword suggestions for a store/country. Use it to grow a keyword list before profiling or checking ranks. |
| `keyword_suggestions_worldwide` | 10 | Expand a seed keyword into suggestions with their popularity (SAP), across all markets at once and without picking a store or country. The cheap first pass before narrowing down with keyword_suggestions or keyword_metrics. |

</details>

<details>
<summary><b>Charts and categories</b> — 5 tools, 2–6 credits</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `category_top_apps` | 5 | List the apps at the top of a category chart (top free, top grossing, top paid) in a country. Use it to see who leads a category; list_categories has the valid tags. |
| `app_category_rankings` | 3 | List every category chart an app currently appears in, with its rank in each. The place to start when you do not already know which chart matters. |
| `app_category_rankings_single` | 2 | An app's current position in a single category chart. Use it when you know exactly which chart you mean; app_category_rankings lists every chart the app appears in. |
| `app_category_rankings_history` | 6 | An app's position in a category chart across past days — the series to chart when asking whether an app is climbing or sliding. |
| `app_category_start_rankings` | 5 | For each app given, the rank it first held in a chart from a start date — the baseline to measure a campaign against. |

</details>

<details>
<summary><b>Generation</b> — 2 tools, 12–15 credits</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `generate_keywords` | 12 | Generate a keyword list for an app from its own store listing, each scored with its popularity (SAP) and the app's current rank where it has one. Use it to propose new keywords to target; keyword_app_suggestions reports what the app already ranks for. |
| `generate_app_metadata` | 15 | Rewrite an app store listing — title, short and long description — optimised for the keywords you pass and the store it targets. Takes the current copy directly, not a package id, so you can iterate on drafts; use app_metrics_metadata first if you want to start from a live listing. |

</details>

<details>
<summary><b>Reference (free)</b> — 3 tools, free</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `list_countries` | free | List the countries AppmanAI covers, with languages and per-store support levels. Use it to confirm coverage or resolve a country code before other calls. |
| `list_categories` | free | List a store's category tree — category tags and the charts under each (top free, top grossing, top paid). Use its tags for `category` in the category tools and `category_tag` in generate_app_metadata; they differ by store. |
| `list_features` | free | List which parts of the dataset are available for a store and country. Use it to check whether a kind of data exists for a market before spending credits looking for it. |

</details>

<details>
<summary><b>Account (free)</b> — 3 tools, free</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `user_balance` | free | Show the credit balance on the connected AppmanAI account, split into bonus credits (with their expiry), the monthly allowance and credits that never expire, plus the plan: billing interval, renewal or end date, whether a card is saved, credit pack prices and any open offer. Payment itself happens in the dashboard. |
| `user_api_usage` | free | Summarise this account's recent AppmanAI usage: credits spent, request count and a per-route breakdown over a window of days. |
| `list_tools` | free | List every AppmanAI tool with what it costs in credits, plus the current balance. Answers "what can you do?" and "what will this cost?". |

</details>

<details>
<summary><b>Your tracked apps</b> — 7 tools, free–15 credits</summary>

| Tool | Credits | What it does |
| --- | ---: | --- |
| `user_apps` | free | List the apps this AppmanAI account tracks in Apps, each in one store country, marked as the user's own or a competitor: latest rating, votes, category rank, downloads and revenue, what tracking costs a day, and the connected store accounts. Ids here feed user_app_details and user_app_reviews. |
| `user_apps_overview` | free | Summarise the user's tracked apps the way the dashboard Home does: downloads, rating and best rank this week against last, the top insights, the last 30 days of changes (ranks, ratings, releases, listing edits), reviews waiting for an answer, each market against competitors, and credits spent a day. |
| `user_app_details` | free | Show one tracked app: its latest numbers with the 7- and 30-day change, 90 days of daily history (rating, votes, category rank, downloads a day), its rank in every tracked country, the user's own downloads and proceeds when a store account covers it, and the latest reviews. When the store updates its install count once for several days, that update is split across them: those days are approximate (listed in downloads_split), and days after the last update have no downloads yet. |
| `user_app_reviews` | free | Read the reviews of every tracked app, newest first, with last week's count and average. Filter by app, store, country, stars, own apps or competitors, text, or unanswered only. Pages with the `before` cursor the previous page returned. |
| `user_app_alerts` | free | List the alerts the daily check raised on tracked apps (rating drops, rank moves, low-star reviews, downloads drops, new versions), newest first, and the rule behind each kind. |
| `user_app_track` | 15 / day | Start tracking an app in one store country, as the user's own or a competitor, or change which of the two an already tracked app is. Tracking starts a charge that repeats every day until the app is untracked in the dashboard. Call ONLY after the user explicitly asked to track this app and confirmed the price. Resolve the package with app_search first. Its first data arrives a minute or two later. An assistant can start at most 5 a day. |
| `user_app_alert_rule` | free | Change one Apps alert rule: switch it on or off, choose whether it goes out in the daily email, which apps it watches, and its threshold. Call only when the user asked for the change. rating_drop: 0.01–1 stars (default 0.05); rank_move: 1–100 places (default 5); bad_reviews: 1–4 stars (default 2); downloads_drop: 5–90 % (default 20); new_version: no threshold. |

</details>
<!-- tools:end -->

Free tools stay available at a zero balance, so an agent can always check coverage and
its own budget.

Every tool is read-only except two account tools. `user_app_track` starts tracking an app in
[Apps](https://appmanai.com/apps), which costs 15 credits a day until you untrack it, and
`user_app_alert_rule` changes an alert. The agent is told to call them only when you ask for
that change, and to confirm the price before tracking.

---

## Slash commands

The server registers 34 prompts, which appear as slash commands in clients that support
them — `/appmanai:keyword_gap` in Claude, `/keyword_gap` in Cursor. Each one runs a whole
workflow from a couple of arguments.

<details>
<summary><b>All 34 commands</b></summary>

<br>

**Apps and competitors**

| Command | What it does |
| --- | --- |
| `/find_app` | Turn an app name into the package id everything else needs |
| `/app_profile` | Full store listing for one app in one country |
| `/similar_apps` | The competitor set the store itself considers adjacent |
| `/compare_apps` | Many package ids in one call — a competitor table |
| `/draft_metadata` | AI-written title, subtitle and description options |
| `/installs_history` | How fast an app is growing worldwide |
| `/revenue_estimate` | What an app earns from store purchases, worldwide and by country |

**Keyword research**

| Command | What it does |
| --- | --- |
| `/expand_keyword` | Grow one seed into related terms real users type |
| `/keyword_profile` | Popularity, difficulty and language coverage for a term |
| `/keyword_popularity` | The raw search-ads demand number for a term |
| `/score_keywords` | SAP for a whole list — prune a brainstorm to a shortlist |
| `/keyword_worldwide` | Where in the world a term actually has demand |
| `/app_keywords` | The recommended keyword set for one app |
| `/generate_keywords` | AI keyword ideas when the obvious terms are saturated |
| `/competitor_keywords` | The terms your rivals already own |
| `/keyword_gap` | Classic gap analysis — what they rank for and you don't |

**Rank tracking**

| Command | What it does |
| --- | --- |
| `/keyword_rank` | One app, one keyword, one country |
| `/rank_history` | The dated series behind a position |
| `/rank_report` | One app across a whole keyword list |
| `/keyword_leaders` | The incumbents you would have to displace |
| `/rank_worldwide` | One keyword across every covered country |
| `/algorithm_check` | Was that move the store, or was it you? |
| `/algorithm_check_worldwide` | The same check across every country |

**Charts and categories**

| Command | What it does |
| --- | --- |
| `/top_charts` | The current leaderboard for a category and country |
| `/app_chart_ranks` | Every chart position one app holds |
| `/chart_position` | A single chart position — the cheapest check |
| `/chart_history` | Chart trajectory over time |
| `/launch_benchmark` | Where new apps actually enter the charts |

**Reviews and ratings**

| Command | What it does |
| --- | --- |
| `/app_reviews` | Raw reviews for an app |
| `/rating_breakdown` | The star histogram behind the average |
| `/rating_history` | How the average rating moved |

**Reference data**

| Command | What it does |
| --- | --- |
| `/check_coverage` | Which countries are covered, in what depth |
| `/category_ids` | The category ids the chart tools expect |
| `/feature_check` | What data exists per store and country |

</details>

Each is also listed, with its example prompts, in the
[prompt gallery](https://appmanai.com/mcp/prompts).

---

## Skills

[`skills/`](skills/) holds [Claude Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) —
multi-step ASO workflows written on top of these tools. Copy a folder into
`.claude/skills/` and the workflow becomes available by name.

| Skill | What it produces |
| --- | --- |
| [`aso-keyword-audit`](skills/aso-keyword-audit) | A scored, prioritised keyword shortlist for one app in one market |
| [`competitor-gap`](skills/competitor-gap) | The keywords rivals own and you don't, ranked by reachability |
| [`rank-drop-triage`](skills/rank-drop-triage) | A verdict on whether a rank drop was your listing or the algorithm |
| [`review-mining`](skills/review-mining) | Recurring complaints and requests, grouped and sized |

They are plain Markdown, they only call the read-only tools above, and each step carries
its credit cost — read one before you run it.

---

## Pricing

Credits, billed per call. No subscription needed to start.

| | Free | Base |
| --- | --- | --- |
| Price | $0 | **$20 / month** or $200 / year |
| Welcome bonus | **5,000 credits** for your first 7 days, no card | — |
| Every month | 200 credits | **5,000 credits** |
| Top-up packs | — | ✓ |

On Base a credit costs **$0.004**. A call costs 2–15 credits depending on how much work it
is; the tool table lists every one. Reference and account tools are always free, and so is
any call that comes back with no data.

Base subscribers can top up with packs that never expire: 2,500 credits for $15, 12,500 for
$60, or 25,000 for $110. Monthly credits refresh on your signup date and don't roll over, and
whatever expires soonest is spent first. At zero, a paid call returns an "insufficient
credits" error, never an overdraft.

Every tool result ends with your remaining balance, and `user_balance` reports it on
demand. Live numbers: [appmanai.com/pricing](https://appmanai.com/pricing).

---

## Part of AppmanAI

The same account, data and credits power every AppmanAI product. One subscription covers
all of them, and there is no plan per product.

| Product | What it does |
| --- | --- |
| [Ask](https://appmanai.com) | Ask about your app in plain words and get answers from store data as cards, charts and tables |
| [Apps](https://appmanai.com/apps) | Your app's downloads, revenue, ratings, ranks and reviews every day, with alerts. The `user_app*` tools read it from chat |
| [Keywords](https://appmanai.com/keywords) | Keyword research and daily rank tracking per country |
| [Studio](https://appmanai.com/studio) | Write your store listing and build screenshots, then publish to App Store Connect and Google Play |
| [Radar](https://appmanai.com/radar) | Validate an app idea from the gaps in its market's 1★ and 2★ reviews. Coming soon |
| [MCP and API](https://appmanai.com/mcp) | This repository: the same data in your AI assistant and your code |

---

## The HTTP API

The same data is a plain REST API, for when you would rather not go through an agent:

```bash
curl -G "https://appmanai.com/api/v1/keywords/metrics" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  --data-urlencode "store=ios" \
  --data-urlencode "country=US" \
  --data-urlencode "keyword=habit tracker"
```

[`openapi.yaml`](openapi.yaml) is the full spec, with each call's credit cost — the same one
the reference docs are built from. Runnable examples in
[`examples/`](examples/): [curl](examples/curl.sh),
[Python](examples/python/keyword_audit.py),
[TypeScript](examples/typescript/keyword-audit.ts).

[Quickstart](https://appmanai.com/docs/guide/quickstart.html) ·
[Authentication](https://appmanai.com/docs/guide/authentication.html) ·
[Rate limits](https://appmanai.com/docs/guide/rate-limits.html) ·
[Errors](https://appmanai.com/docs/guide/errors.html) ·
[Full reference](https://appmanai.com/docs/reference/)

---

## Coverage

Which countries, which stores, and how far back the history goes — published in full,
including the gaps: [appmanai.com/mcp/coverage](https://appmanai.com/mcp/coverage).

The `list_countries`, `list_categories` and `list_features` tools answer the same question
from inside a chat, for free. **Country missing?**
[Tell us](https://github.com/AppmanAI-com/AppmanAi-MCP/issues/new?template=data_request.yml) —
demand is how we pick what to crawl next.

---

## Support

- Bugs and requests: [open an issue](https://github.com/AppmanAI-com/AppmanAi-MCP/issues/new/choose)
- Anything else: [appman@appmanai.com](mailto:appman@appmanai.com)

The MCP server is hosted by us and is not open source. This repository holds the connector
manifest, the API spec, the skills and the examples — all MIT licensed. See [LICENSE](LICENSE).
