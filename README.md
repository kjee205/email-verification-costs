# treg.to review: what a call really costs, when a routed miss bills you, and when $1 of credit is enough

treg.to puts one key and one MCP server in front of several thousand paid data APIs and bills each call at the provider's own listed rate, with no markup added on top. A new verified account gets $1.00 of credit once. After that you top up a prepaid balance anywhere from $10 to $2,000, and there is no subscription, no seat and no Starter/Pro/Enterprise ladder to decode. Setup in Claude Code is a single `claude mcp add` line.

Two things decide whether the balance lasts: the emails it finds arrive unverified, and on some routes a miss still draws money. Both are in this review with the actual numbers, because neither shows up in the headline price.

> **Quick version.** Start with the $1.00 credit, push 20 to 50 rows of your own list through the email and phone routes, and only then decide between a $50 top-up (which carries $5 bonus credit) and registering your own provider keys, which are never metered. If a pipeline feeds revenue, keep a second source wired up: the terms promise no uptime and no support commitment.
>
> 👉 [Open a treg account and claim the $1.00 credit](https://go.treg.to/frvps)

## The three ways you can be billed

treg does not sell named plans. Everything on the pricing page reduces to a free credit, a prepaid balance and your own keys, so there is no tier to graduate into and no renewal price that jumps in month thirteen.

| Option | What you get | What it costs | Who it suits | Get started |
| --- | --- | --- | --- | --- |
| New-account credit | $1.00 of credit, once, on a verified account | $0 | Testing one endpoint or one route before committing | [Claim the $1.00 credit](https://go.treg.to/frvps) |
| Prepaid balance | Top up $10–$2,000 by card; calls billed at the provider's rate with 0% markup; +$5 bonus at $50, +$10 at $100, +$15 at $200 | From $10 | Production use on treg's own provider accounts | [Top up from $10](https://go.treg.to/frvps) |
| Bring your own key (BYOK) | Register your own provider key; treg routes to it first and never meters those calls | $0 from treg | Teams already paying Hunter, DataForSEO or Serpstat directly | [Add your own provider keys](https://go.treg.to/frvps) |
| Own-account connections | OAuth into Google Search Console, GA4, Google Ads, Meta Ads, Facebook Pages | Free | SEO and ads reporting from inside an agent | [Connect your own accounts](https://go.treg.to/frvps) |

An empty balance returns a 402 with a top-up link attached, and calls on your own keys keep working while it is empty. X is the one exception to "your own account is free": a connection made through treg's own X app is metered per call, because X bills the app owner. Bring your own X developer app and it goes back to unmetered.

## What one call actually costs

You pay the rate of the provider that answered, and nothing on top. Across people data that spans roughly $0.0005 to $0.75 per answer, which is a 1,500x spread, so the routing decision matters more than any discount.

| Job | Price | Billing unit |
| --- | --- | --- |
| Find a work email (routed across 25 providers) | $0.000495–$0.15 | Per hit |
| Find a phone number (routed across 15 providers) | $0.000495–$0.7488 | Per hit |
| Verify an email (routed across 13 providers) | $0–$0.024 | Per answer |
| Hunter email finder (direct) | $0.0245 | Per call |
| Google keyword volume (routed) | $0.00179–$0.09 | Per keyword |
| Backlink rows | $0.000179 (SE Ranking) to $0.024 per call (DataForSEO) | Per row or per call |
| Video generation | $0.28–$0.56 | Per success only |
| Google Ads, Search Console, GA4 on your account | Free | OAuth |

Against seat-based tools the arithmetic is lopsided. treg's own published receipts put 100 Serpstat backlink summaries at $0.25, against $238/mo for Semrush plus Moz, and 100 DataForSEO keyword-volume requests at $9.00, against $208/mo for Semrush plus Serpstat. A 50-keyword research run came to $0.11. If you were buying those seats for the data alone, you stop needing them.

The same arithmetic runs the other way, and this is where most reviews stop short. Heavy use of a single vendor is cheaper bought direct. treg's Hunter rate of $0.0245 matches Hunter Starter ($49 for 2,000 credits), while Hunter Growth at $149 for 10,000 credits works out to $0.0149. Past roughly 1,400 email finds a month on Hunter alone, the subscription you were avoiding becomes the cheaper option.

Watch the comparison panel on the homepage, too. It adds up Semrush, Moz, Crunchbase and Hunter seats into one monthly figure and sets that against "cents per call". In the live catalog, Semrush and Crunchbase only run on your own key, and Hunter's real rate is $0.0245, not the $0.004 the panel implies. The cheap numbers come from different providers doing a similar job. That is a legitimate saving, but not a like-for-like swap if your team trusts Semrush numbers specifically.

👉 [Check the current per-endpoint price before you top up](https://go.treg.to/frvps)

## The cost that matters is per *usable* email, not per email found

Finding an address and finding a deliverable address are different products, and only the first one is priced on the catalog page. treg's own test put 53% of found emails as verified deliverable; the most detailed public review of the tool reported 38%. One practitioner's cost breakdown puts it plainly: on harder contacts, only about 38% of his spend produced a sendable address. Budget two to three times the sticker price per usable email and the numbers stop looking magic.

A second effect compounds it. When a provider hits a catch-all domain, it guesses an address, treg counts that as a hit and the search ends, so a later provider never gets the chance to return a confirmed one. A verification call of your own is not optional; treg lists it as a separate step and does not fold it into the finder.

The lead-list example treg published itself is honest about this. Turning 50 companies into 20 verified emails cost $2.33, about $0.12 per lead. On the same page, 19 generated openers produced 4 rated decent or better.

## Routing is ordered by expected cost per hit, not by accuracy

The waterfall exists to keep spend down, and a third-party test of it is the most useful evidence available. pipe0 ran 97 to 120 LinkedIn records through treg's default routing and compared the answers with premium providers. Coverage held up: 94 of 97 people got a mobile number, 103 of 120 got a work email, close to pipe0's own waterfall.

Agreement, the closest thing to an accuracy proxy here, was more mixed. treg's mobile numbers matched Amplemarket 72% of the time, in line with Wiza, Prospeo and LeadMagic at 72 to 73%. Against Surfe it dropped to 69%, where most providers it tests hit 77% or higher. The pattern worth knowing: treg agreed with cheap providers about as often as with expensive ones, so routing is not quietly pulling answers toward the more trusted source.

The speed cost is real. The first provider (Blitz) answered half the email lookups in under a second and matched other providers 96% of the time. Every miss adds the next provider's latency, and email lookups needing five or more providers averaged 47 seconds, with 7 of 120 timing out past two minutes. Phone lookups averaged 7.1 seconds. In the same test, pipe0's own waterfall returned a usable mobile number for 94% of people against treg's 85%.

One control you should set before the first routed call: `X-Treg-Route-Max-Cost`. The default ceiling is $1 per call, and it is per call, not per loop, so a loop of 200 calls can still spend $200. Lower it to $0.05 for email lookups and $0.30 for phones until you have seen your own hit rates.

## The contract is thinner than the catalog

The catalog is broad; the paperwork behind it is early-access thin, and that matters more than any endpoint count if this sits inside a revenue pipeline.

The terms state no uptime commitment and no support commitment. There is no SOC 2 and no DPA. The privacy policy contradicts itself on stored data: it says response bodies are not stored, and also that answers are cached for teams; when asked directly about GDPR and EU AI Act compliance at launch, the company did not answer publicly. The integration docs note that audit rows "shed under load", so call logs are not a reliable billing record; the ledger is. Many LinkedIn endpoints are served by third-party scrapers, which puts the LinkedIn terms and GDPR exposure on you and that vendor. Licensing is inconsistent: the footer says AGPL, the LICENSE file ships Apache 2.0 plus hosting restrictions, and at least one reviewer classifies the result as source-available rather than open source.

Operational limits worth writing into your runbook:

- `share_busy` (429) means treg's shared account at that provider is at capacity; retry later or use your own key.
- `trial_allowance_reached` (429) resets at 00:00 UTC.
- Responses over 8 MiB that need settlement return a 502 and cost nothing.
- One account can own up to 10 teams; idempotency keys last 24 hours; result URLs expire; generated media is not stored.
- Repeat answers served from treg's archive bill at a tenth of the price after your team's first call, and you can opt out of the archive.

👉 [Start on the prepaid balance and set your own per-call cap](https://go.treg.to/frvps)

## What it will not do for you

It does not send email, warm up domains, run LinkedIn connection requests, or handle replies. It does not build a data model either; every call returns the provider's raw response, so your agent has to parse and reconcile whatever shape comes back. There is no campaign layer, no sequence, no inbox.

If you need those, the tools that bundle them charge accordingly: Leadsforge with Salesforge runs from $49/mo for 2,000 credits and charges a credit only when an email or number is found, with sending, warmup and LinkedIn outreach attached. pipe0 covers a similar enrichment job with typed fields and waterfalls ordered for answer quality rather than price. treg's advantage is breadth and per-call pricing, not workflow.

## Who should use it, and who should not

**Use it if** you are wiring paid data into Claude Code, Codex or Cursor and refuse to sign up with twenty vendors; if you run occasional SEO, backlink, SERP or AI-visibility checks instead of buying seats; if you already own provider keys and want one routing layer over them, since BYOK is free; if you prototype enrichment weekly and want a $10 floor rather than a $99 commitment.

**Do not make it your only source if** deliverability is the product (cold email at volume, where bounces hit your domains); if procurement needs SOC 2, a DPA or a signed uptime SLA; if your list contains EU personal data and you need a documented retention answer first; if you depend on one vendor heavily enough that buying direct is cheaper. And skip it if you want a finished list rather than JSON to reconcile.

On catalog size, treat every headline number with suspicion. As of late October 2026 the homepage said 116 providers and 4,000+ endpoints, the catalog API listed 113 platform pages summing to 3,558 endpoints, another reviewer counted 121 providers, and a September audit found 3,338 endpoints in the catalog API with 2,096 verified. The catalog also leans hard on social data, close to half of it, with Google Tag Manager alone accounting for 106 endpoints and Google Business Profile showing as paused. Endpoint counts grow monthly; verified counts are what you should judge.

## The rule for deciding

If you need one or two vendors at volume, buy them directly and skip the gateway. If you need many vendors occasionally, or you want an agent to pick a provider per call, run the $1.00 credit against your own list first, then top up $50 for the $5 bonus and watch the per-hit rates settle.

Two things to confirm before you pay: run 20 to 50 real rows through the email and phone routes to see your own hit rate, since published success rates are aggregated across everyone; and set `X-Treg-Route-Max-Cost` below the $1 default so a fall-through loop cannot drain the balance while you are not looking.

👉 [Create the account, use the $1.00 credit, then decide on a top-up](https://go.treg.to/frvps)
