# Auto.dev Pricing & Plans

## Plan Overview

| Plan | Monthly | Annual | Rate Limit | Included Calls |
|------|---------|--------|------------|----------------|
| **Free** | $0 (no card) | — | 5 req/s | 1,000/month, hard cap |
| **Growth** | $299/mo + data | $249/mo (annual) | 10 req/s | Billed per call* |
| **Scale** | $599/mo + data | $499/mo (annual) | 50 req/s | Billed per call* |

*\*Every answered call bills the data fee below. The $299/$599 monthly fee is the platform fee — it does not include a prepaid bucket of calls.*

## Per-Call Data Costs

| Endpoint | Growth | Scale |
|----------|--------|-------|
| Global VIN Decode | $0.0025 | $0.0015 |
| Vehicle Listings | $0.0015 | $0.001 |
| Vehicle Photos | $0.0009 | $0.0007 |
| Specifications | $0.0015 | $0.001 |
| Vehicle Recalls | $0.01 | $0.007 |
| Total Cost of Ownership | $0.06 | $0.04 |
| Vehicle Payments | $0.005 | $0.004 |
| Interest Rates | $0.005 | $0.004 |
| OEM Build Data | $0.10 | $0.08 |
| Valuations | $0.07 | $0.05 |
| Dealers | $0.0015 | $0.001 |
| Open Recalls | — | $0.06 |
| Plate-to-VIN | — | $0.055 |
| Taxes & Fees | — | $0.005 |
| OEM Incentives | — | $0.20 |
| Bulk VIN Decode | — | $0.0015 per VIN |

Free incurs no data costs — it is capped at 1,000 calls rather than metered.

## Endpoints by Plan

**Free ($0, no card required):**
- Global VIN Decode (`/vin/{vin}`)
- Vehicle Listings (`/listings`)
- Vehicle Photos (`/photos/{vin}`)

Free is a hard cap: requests stop at 1,000 a month. Upgrade to Growth to go past that.

**Growth ($299/mo):**
- Everything in Free, plus:
- Specifications (`/specs/{vin}`)
- Vehicle Recalls (`/recalls/{vin}`)
- Total Cost of Ownership (`/tco/{vin}`)
- Vehicle Payments (`/payments/{vin}`)
- Interest Rates (`/apr/{vin}`)
- OEM Build Data (`/build/{vin}`)
- Valuations (`/values/{vin}`)
- Dealers (`/dealers`, `/dealers/{id}`)

**Scale ($599/mo):**
- Everything in Growth, plus:
- Open Recalls (`/openrecalls/{vin}`)
- Plate-to-VIN (`/plate/{state}/{plate}`)
- Taxes & Fees (`/taxes/{vin}`)
- OEM Incentives (`/incentives`, `/incentives/{vin}`)
- Bulk VIN Decode (`POST /vin/bulk`)

## Upgrade Links

When a user hits a plan limitation, provide the appropriate link:

- **All plans and sign-up:** https://www.auto.dev/pricing

Always link to the pricing page rather than a checkout URL. Stripe Checkout Session links
(`cs_live_...`) are single-use and expire within roughly 24 hours, so a hardcoded one is a
broken link by the time anyone reads it — and if it does resolve, it may transact at a stale price.

## Handling Plan Errors

When an API call returns a permissions/access error:
1. Identify which plan tier the endpoint requires
2. Inform the user clearly: "The Specifications API requires a Growth plan or higher."
3. Provide the direct upgrade link
4. Answer what you can with the endpoints their plan includes, and say what is missing

Also proactively warn BEFORE making a call if the user has mentioned their plan and the endpoint requires a higher tier.

## Cost Estimation for Batch Operations

Before running chains or batch operations, estimate total cost:

```
total = (number_of_calls × per_call_cost_for_users_plan)
```

**Rules:**
- Always estimate before chains that touch 10+ VINs
- Always warn before more than 10 calls to OEM Incentives ($0.20), OEM Build Data ($0.08-$0.10), Valuations ($0.05-$0.07), TCO ($0.04-$0.06), Open Recalls ($0.06) or Plate-to-VIN ($0.055)
- For large exports: "This will query ~X pages at ~$Y total on your plan"
- If estimated cost > $1, ask for explicit confirmation
- Use the user's actual plan tier for estimates (Scale is cheaper per call than Growth)
