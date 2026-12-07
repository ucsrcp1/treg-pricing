# treg.to coupon: is there a promo code, what the $1.00 free credit actually covers, and how to cut the per-call bill (with the real price list)

There is no treg.to coupon code to paste into a box at checkout. What the service offers instead is **$1.00 of free credit on a new verified account, once, with no card required**, and every call after that is billed at the provider's own rate with **$0.000 markup**. Nothing on treg.to's own pages, catalog or operator docs lists a promo code, and no public coupon listing for the brand turned up while checking for this article. That doesn't prove codes are never issued; it does mean there is nothing to type in today.

So the useful questions become: what does $1.00 actually buy, what does a call cost, and which parts of the billing model let you pay less than a discount code would save you. All three have concrete answers below.

> **Quick version**
> - Testing the catalog: create a verified account, take the $1.00 credit, spend it on the cheapest endpoints first.
> - Running volume: top up a prepaid balance, register any provider keys you already pay for, and put a max-cost ceiling on every call.
> - There is no subscription, no seat fee and no monthly plan to cancel.
>
> 👉 [Claim the $1.00 free credit and check current pricing](https://go.treg.to/frvps)

## Does treg.to have plans, or a field for a coupon code?

No plans, and no coupon field. treg.to bills tool calls from a prepaid balance, per call, with no seats and no monthly minimum. You are not choosing between tiers; you are choosing how you fund the balance and whether calls run on treg.to's provider accounts or your own keys.

That changes how the usual "which plan should I buy" table reads. Here is the equivalent for this product:

| Billing route | What a call costs | Free allowance | Commitment | Start here |
| --- | --- | --- | --- | --- |
| New verified account | Provider's catalog price, $0.000 markup | $1.00 credit, once, no card | None | [Take the $1.00 credit](https://go.treg.to/frvps) |
| Prepaid balance | Same catalog price, deducted per call or per row | Top-up bonuses reported on larger top-ups (see below) | None, pay as you go | [Open a prepaid balance](https://go.treg.to/frvps) |
| Your own provider keys | Not metered at all | n/a | You already pay that provider | [Register your existing keys](https://go.treg.to/frvps) |
| Connected accounts (GA4, Google Ads, Meta Ads, Search Console) | Free, runs on your own quota | Free | OAuth approval in the browser | [Connect your own accounts](https://go.treg.to/frvps) |

Two details that matter more than they look. First, a failed provider call costs nothing when the error is relayed from the provider, and a retry sent with the same idempotency key returns the stored answer without a second charge. Second, answers served from treg.to's shared archive after your team's first call on the same question are billed at a tenth of the price, which you can opt out of if you would rather always hit the source.

The billing unit varies by tool: per call, per returned row, per successful answer, or per target such as a domain or keyword. A per-row price scales with the limit you send, so `pageSize` is a spend setting as much as a data setting.

## What $1.00 buys, converted into calls

The catalog spans **3,700+ ready-to-call APIs across 117 platforms** by the count on treg.to's own agent pages, a figure that moves as the directory grows. Prices start at $0.00015 and top out around $0.04 per call for the heaviest enrichment endpoints.

The arithmetic below is mine, done against published catalog prices. It is not an official promise of call counts, and per-row tools will land lower than the estimate if you request more rows per call.

| Endpoint or price band | Catalog price | Calls covered by $1.00 |
| --- | --- | --- |
| Cheapest catalog band (web, search, e-commerce, local, finance) | from $0.00015 | ~6,600 |
| `spyfu.google.domain.competitors` | ~$0.0002 / row | ~5,000 |
| `serpstat.google.domain.competitors` via SerpApi | ~$0.0005 / result | ~2,000 |
| Find professional emails (37 providers behind it) | from $0.00095 | ~1,050 |
| `seranking.google.domain.competitors` | ~$0.0179 / call | ~55 |
| Rank a company's decision makers | $0.04 | 25 |

The practical read: $1.00 is a real trial for search, scraping and email-finding workflows, and a thin one for the $0.04 tier. A documented AI SEO workflow run through Claude Code, steps 1 to 9, cost $0.42, which is a fair picture of what a small agent project consumes.

## Three mechanisms that save more than a coupon would

A discount code takes a percentage off one purchase. These change what you pay on every purchase, which is why they matter more here.

**1. The markup is zero, permanently.** Calls routed through treg.to's own provider accounts are charged at the price the catalog shows before you run them. There is no platform percentage stacked on top, no monthly platform fee, and no seat license. If a provider charges $0.00095 for an email lookup, that is what leaves your balance.

**2. Keys you already pay for are never metered.** If you have a subscription to a data provider, register that API key with treg.to and calls through it use your own quota instead of your balance. The same applies to tools and connected accounts you own. For a team already paying for two or three data sources, routing through those first is usually worth more than any first-order discount.

👉 [See how the free credit and bring-your-own-key billing work](https://go.treg.to/frvps)

**3. Cost ceilings refuse the call instead of overspending.** The `X-Treg-Route-Max-Cost` request header sets a per-call cap. If the reserved cost would exceed it, the call is rejected upfront with HTTP 402 and nothing is deducted. Convex component examples use `maxCostUsd: 0.05`. Three related controls:

- A fresh `crypto.randomUUID()` idempotency key per call means upstream retries or network replays never bill twice.
- `X-Treg-Route-Waterfall: 0` stops after the first miss instead of walking down the provider list burning credit on each attempt.
- Response headers `X-Treg-Call-Id`, `X-Treg-Cost-Micro` and `X-Treg-Served-Via` let you reconcile every call against your ledger.

Teams also report a default daily ceiling of $5 per team, plus per-member daily limits a team admin can set. Both are described in treg.to's own support and operating docs rather than on the public pricing page, so check the numbers in your account before you rely on them.

One reported discount worth knowing about: larger top-ups are said to carry bonus credit, quoted as $5 at $50, $10 at $100 and $15 at $200, paid as promotional credit that isn't refundable. That structure comes from the open-source billing code and third-party write-ups rather than a published pricing page, and the minimum top-up isn't stated publicly either (reports put it at $10). Confirm both on the billing screen before you fund an account.

## Where a small balance disappears fast

Four traps, all visible in the docs:

**4xx errors don't fail over, and on per-call tools they can still bill.** The official guidance is to switch providers only on 429, 503 or timeout. A 400 caused by your own bad parameters will fail on the next provider too, and on per-call tools the attempt can be charged. Validate inputs before retrying.

**The $0.04 tier eats a dollar in 25 calls.** Listing a company's employees runs $0.0295, while products and plans, brand assets and website field extraction sit at $0.0253. Useful endpoints, wrong place to experiment with free credit.

**Free data needs your own account connected.** Performance data from GA4, Google Ads and Meta Ads, plus buying and intent signals, is free only when calls run against your connected accounts. Route those through treg.to's keys and you pay.

**Waterfalls multiply attempts.** A single Google Maps lookup can chain seven providers. Ordering is "your own keys first, then the cheapest provider per hit", and it stops on the first hit, but a loose waterfall on an expensive target is where budgets leak.

## treg.to vs Clay, Freckle and Deepline on cost per correct email

treg.to's own benchmark, run on the same 292 people on 16 September 2026, compares aggregators rather than single providers. Cost per correct work email:

| Aggregator | Cost per correct work email | Exact match rate |
| --- | --- | --- |
| treg.to | $0.0056 | 90.4% |
| Clay | $0.0395 | 89.7% |
| Freckle | $0.0427 | 90.1% |
| Deepline | $0.0924 | 86.6% |

Read it as a cost-per-result comparison at similar accuracy, not as a feature comparison. The method and every row are published on treg.to's benchmark page. Where the others still win: they wrap results in a fixed data model with typed fields, which is easier for a team that wants to store and join records without modelling each provider's raw JSON. treg.to returns each provider's own response, so your agent keeps the results and does the joining.

## FAQ

**Is there a treg.to coupon code?** None is published on treg.to's pages, catalog or docs, and no public promo listing for the brand surfaced. The $1.00 new-account credit is the only confirmed free allowance.

**Does the $1.00 expire?** No expiry rule is stated on the public pages. Treat it as something to spend early rather than a balance to park.

**Do I need a credit card to get it?** No. The credit is granted to a new verified account without a card.

**Am I charged for calls made with my own provider key?** No. Calls through keys you already pay for are not metered against your balance.

**How long will $1.00 last?** At the cheapest band, roughly 6,600 calls. At the decision-maker tier, 25. The cap you set per call decides which of those two you get.

**Is there a subscription I might forget to cancel?** No subscription, no seats, no monthly minimum for tool calls. Your balance stops metered calls when it runs out, and calls on your own keys keep working.

## Which route fits you

- **Curious whether the catalog covers your use case:** take the $1.00 credit, run the cheap search and scraping endpoints, and skip anything at $0.02 and above until you know the data is right.
- **Already paying for two or more data providers:** register those keys before topping up. Unmetered calls on keys you own beat any promo percentage.
- **Running bulk enrichment or an agent loop:** set `X-Treg-Route-Max-Cost` on every call and a daily team ceiling, then work out the real per-lead cost from your ledger rather than the catalog estimate.

Before you fund an account, check two things on the billing screen: the current minimum top-up, and whether the top-up bonus applies at your amount. Neither figure is published on the public pricing page, so the number you see there is the one that counts.

👉 [Start with the $1.00 free credit on treg.to](https://go.treg.to/frvps)
