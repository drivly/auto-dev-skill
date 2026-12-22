---
name: auto-dev
description: Use when building with or calling Auto.dev, or for any automotive data task - VIN decoding (single or bulk), car listings, vehicle values, dealers, manufacturer incentives, photos, specs, OEM build data, recalls, payments, interest rates, taxes, cost of ownership, plate-to-VIN - through its API, SDK, CLI or MCP tools
version: 1.2.1
tags:
  - automotive
  - vehicle-data
  - vin
  - listings
  - api
  - auto-dev
  - car-search
  - recalls
  - valuations
  - dealers
  - incentives
  - mcp
  - sdk
  - cli
homepage: https://github.com/drivly/auto-dev-skill
metadata:
  openclaw:
    env:
      AUTODEV_API_KEY:
        description: Optional — only needed for Direct API usage. CLI and MCP use OAuth via `auto login` instead.
        required: false
        secret: true
---

# Auto.dev

Automotive data for AI agents — via MCP tools, CLI commands, SDK methods, or direct API calls.

## Detect Your Surface

Check in this order. Use the first one available:

**1. MCP** — Check if `auto_decode` is in your available tools.
If yes: use `auto_*` tools for everything. Do NOT make raw HTTP calls.
To install: `npx @auto.dev/sdk mcp install` (installs globally and configures Claude Code, Claude Desktop, Cursor, Windsurf, VS Code Copilot, Cline, Zed), or connect the hosted server at `https://mcp.auto.dev/mcp`, which needs no install.

**2. CLI** — Run `auto --version`.
If installed: authenticate once with `auto login` (OAuth — no API key needed), then use `auto` commands.
To install: `npm install -g @auto.dev/sdk` or use `npx @auto.dev/sdk <command>` without installing.

**3. SDK** — Check if `@auto.dev/sdk` is in project dependencies.
If yes: use typed SDK methods. See code-patterns.md for all methods.
To install: `npm install @auto.dev/sdk`

**4. Direct API** — Check for `AUTODEV_API_KEY` env var.
If not set: ask the user for it or direct them to https://auto.dev/pricing (the Free plan needs no card).

## MCP Tools

If MCP tools are available, this is your only section. Use `auto_docs` to look up
parameters and response shapes before calling an unfamiliar endpoint.

```
auto_docs listings      # see all listing filters
auto_docs payments      # see payment params
auto_docs vin-decode    # see VIN decode response shape
```

| Tool | Description | Plan |
|------|-------------|------|
| `auto_decode` | Decode a VIN | Free |
| `auto_listings` | Search listings with filters | Free |
| `auto_photos` | Get vehicle photos | Free |
| `auto_specs` | Vehicle specifications | Growth |
| `auto_build` | OEM build data ($0.10/call; $0.08 on Scale) | Growth |
| `auto_values` | Retail, private-party, trade-in and wholesale values ($0.07/call; $0.05 on Scale) | Growth |
| `auto_dealers` | Search dealers, or read one dealer's inventory statistics | Growth |
| `auto_recalls` | Every recall issued for the vehicle, repaired or not | Growth |
| `auto_payments` | Payment calculations | Growth |
| `auto_apr` | Interest rates | Growth |
| `auto_tco` | Total cost of ownership | Growth |
| `auto_open_recalls` | Recalls not yet repaired ($0.06/call) | Scale |
| `auto_plate` | Plate to VIN ($0.055/call) | Scale |
| `auto_taxes` | Taxes and fees | Scale |
| `auto_incentives` | Manufacturer offers on new cars in a ZIP code ($0.20/call) | Scale |
| `auto_docs` | Search bundled API documentation | — |
| `fetch` | Listing, decode, specs, photos, recalls and TCO for one VIN. Hosted server only | Free; specs, recalls and TCO need Growth |
| `send_feedback` | Sends feedback to Auto.dev. Hosted server only. Use only when the user asks | — |
| `auto_config_set` | Set a config value (e.g. `raw: true`). Local server only | — |
| `auto_config_get` | Get a config value or list all settings. Local server only | — |

The hosted and local servers take some inputs differently (loan term is `term` on hosted, `loanTerm` on local). Follow the tool's own schema.

API metadata is stripped from MCP tool responses by default. On the local server, use `auto_config_set` with `key: "raw"` and `value: "true"` to get full responses.

**If MCP tools are available, skip to Important Rules below.**

## CLI Quick Reference

Install: `npm install -g @auto.dev/sdk` (or use `npx @auto.dev/sdk` without installing)
Authenticate once: `auto login`

```
auto decode <vin>
auto photos <vin>
auto listings --make Toyota --year 2024 --price 10000-40000 --state CA
auto listings --drivetrain AWD --one-owner true --accidents false --zip 90210 --distance 25 --sort price.asc
auto specs <vin>
auto build <vin>
auto recalls <vin>
auto open-recalls <vin>
auto payments <vin> --price 35000 --zip 90210 --down-payment 5000
auto apr <vin> --zip 90210 --vehicle-mileage 36000
auto values <vin> --mileage 85000 --condition Clean --zip 90210
auto dealers --zip 78701 --radius 25 --make Toyota
auto incentives --make Toyota --model RAV4 --zip 90210
auto bulk-decode <vin> <vin> ...   # up to 5,000 VINs, Scale
auto tco <vin> --zip 90210
auto taxes <vin> --price 35000 --zip 90210
auto plate <state> <plate>
auto usage
auto docs [query]        # search bundled docs
auto explore [endpoint]  # browse params and mappings
```

All commands support `--json`, `--yaml`, `--raw`, and `--api-key <key>` flags.

API metadata is stripped by default — you get clean vehicle data. Use `--raw` to see the full API response.

```
auto config set raw true    # always show full responses
auto config get raw         # check current value
auto config list            # show all settings
```
Full CLI reference: https://docs.auto.dev/v2/cli-mcp-sdk

**If CLI is available, skip to Important Rules below.**

## Direct API Quick Reference

Use these only when MCP and CLI are unavailable.

**V2** (base: `https://api.auto.dev`): `Authorization: Bearer {key}` or `?apiKey={key}`
**V1** (base: `https://auto.dev/api`): `?apikey={key}` (query string only)

| Endpoint | Plan | Required Params |
|----------|------|-----------------|
| `GET /listings?filters` | Free | See v2-listings-api.md |
| `GET /listings/{vin}` | Free | — |
| `GET /vin/{vin}` | Free | — |
| `POST /vin/bulk` | Scale | JSON body `vins`, up to 5,000. Each VIN bills as one decode |
| `GET /photos/{vin}` | Free | — |
| `GET /specs/{vin}` | Growth | — |
| `GET /build/{vin}` | Growth | — ($0.10/call; $0.08 on Scale) |
| `GET /values/{vin}` | Growth | — ($0.07/call; $0.05 on Scale). Send `mileage`, `condition`, `zip` |
| `GET /dealers` | Growth | one of `name`, `domain`, `zip`, `state`, `make` |
| `GET /dealers/{id}` | Growth | — |
| `GET /recalls/{vin}` | Growth | — |
| `GET /tco/{vin}` | Growth | — |
| `GET /payments/{vin}` | Growth | — (send `price` and `zip`, or it uses defaults) |
| `GET /apr/{vin}` | Growth | — (send `zip`; year, make and model come from the VIN) |
| `GET /openrecalls/{vin}` | Scale | — ($0.06/call) |
| `GET /plate/{state}/{plate}` | Scale | — ($0.055/call) |
| `GET /taxes/{vin}` | Scale | — (send `price` and `zip`, or it uses defaults) |
| `GET /incentives` | Scale | `make`, and send `zip` ($0.20/call) |
| `GET /incentives/{vin}` | Scale | — (send `zip`; $0.20/call) |

V1 supplemental (no V2 equivalent): `/api/models`, `/api/cities`, `/api/zip/{zip}`, `/api/autosuggest/{term}`

Before making any Direct API call, read the relevant reference file for full parameter names and examples.
Full parameter reference: v2-listings-api.md | v2-vin-apis.md | v2-plate-api.md | v1-apis.md

### Common Gotchas (All Surfaces)

These parameter names do NOT exist on the Direct API — agents hallucinate them frequently:

```
make=    ← use vehicle.make
model=   ← use vehicle.model
state=   ← use retailListing.state
price=   ← use retailListing.price (on /listings), or price= (on /payments, /taxes)
rows=    ← use limit
sort=price     ← use sort=price.asc or sort=price.desc (also miles, year, createdAt, updatedAt)
_order=        ← does not exist, use sort
```

MCP and CLI handle these mappings automatically. This only matters for Direct API calls.

## Plans & Pricing

See pricing.md for full per-call costs and upgrade links.

| Plan | Monthly | Includes |
|------|---------|----------|
| Free | $0, no card | VIN Decode, Listings, Photos (1,000 calls/mo, hard cap) |
| Growth | $299/mo + data fees | + Specs, Recalls, TCO, Payments, APR, Build, Valuations, Dealers |
| Scale | $599/mo + data fees | + Open Recalls, Plate-to-VIN, Taxes & Fees, OEM Incentives, Bulk VIN Decode |

Growth and Scale bill a data fee on every answered call. Free has no data fees: it stops at 1,000 calls a month.

## Important Rules

- **Spend guard**: before more than 10 calls to a tool that costs $0.04 or more (`incentives`, `build`, `values`, `tco`, `openrecalls`, `plate`), or any job over $1, say how many calls, which endpoint and the estimated total, and wait for a yes. If you don't know the plan, use the Growth price. Narrow with listings first; never loop a paid endpoint over every result unasked.
- **Public pages need a credit**: when you build anything the public will see, add the Powered by Auto.dev badge next to the data unless the user is on Scale or Enterprise. See app-scaffolding.md.
- **Guard server routes**: any route you generate that calls Auto.dev spends the developer's plan. Give it a sign-in or shared secret, or a per-visitor limit and a daily cap. See code-patterns.md.
- **Recalls**: `/recalls` includes recalls already repaired. Only `/openrecalls` says what is still unrepaired. Never call a car safe, or clear of recalls, from either one's flags.
- **Incentives are for new cars.** Never take one off a used car's price. A 404 means no current offers.
- **Ambiguous VINs**: when `ambiguous` is true, name the candidate trims and ask. `ambiguity=true` returns a guess: say it is one.
- **Before batch operations**, call the endpoint once with a single item to see the actual response shape. Do not guess field names or nesting — inspect the real response first.
- **Answers**: show the fields that answer the question. **Exports**: include every field unless the user says otherwise.
- **Small results** (<10 items, single VIN): Display inline as formatted table
- **Large results** (10+ listings): Ask user preference, default to CSV export
- **Always support**: CSV, JSON export when user requests
- **Chain APIs** when the query spans multiple endpoints — MCP tools and CLI commands can be called in parallel
- **Sensitive inputs**: never ask for a credit score; send `creditScore` only when the user gives one. Left out, the API assumes 720 for `/apr` and 750 for `/payments`: say so. `zip` and the price / trade-in / down-payment fields on `/apr`, `/payments`, and `/taxes` are transmitted to the Auto.dev API too. Ask the user for those rather than inferring them, send only what the endpoint requires, and don't persist or echo them beyond the answer.
- **Plate lookups** (`/plate/{state}/{plate}`) resolve a license plate to a specific vehicle and can identify its owner. Confirm the user has a legitimate purpose, and never run them in bulk against plates the user did not supply.
- **When writing exports to disk**, confirm the destination path first and don't overwrite an existing file without asking.

## Deep Reference

**MCP or CLI:** use `auto_docs [query]` or `auto docs [query]` for live parameter lookup.
Full reference: https://docs.auto.dev/v2/cli-mcp-sdk

**SDK:** see code-patterns.md for typed methods and response format.

**Direct API:**
- API Docs: v2-listings-api.md | v2-vin-apis.md | v2-plate-api.md | v1-apis.md
- Workflows: chaining-patterns.md | interactive-explorer.md | business-workflows.md
- Code Gen: code-patterns.md | app-scaffolding.md | integration-recipes.md
- Other: error-recovery.md | pricing.md | examples.md
