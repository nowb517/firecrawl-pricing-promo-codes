# Firecrawl Promo Code: Which Codes Still Work, What Each Plan Really Costs, and Is Annual Billing Worth It? (Full Price Table + Credit Math)

Three Firecrawl promo codes are live right now. **NATE10** takes 10% off a first purchase and is entered at checkout, **NATE** adds 1,000 free credits that you redeem under Settings → Billing, and **STUDENTEDU** gives verified students 10,000 credits. Every new account also starts with 1,000 free credits a month, no card required.

If you've already decided to pay, the cheapest sensible entry point is Hobby on annual billing: **$190 for the year**, which works out to $16 a month for 5,000 credits a month. The same plan billed monthly is $19.

The rest of this page covers which codes are real, which ones coupon sites invented, what a credit actually buys once JSON and search enter the picture, and the two billing rules that decide whether the 10% is worth typing in.

> **Quick pick:** Test the API on the free 1,000 credits first. If you already know you'll pay, Hobby annual is the least expensive plan Firecrawl sells to individuals, and the first-purchase code is the only discount you'll see on it. 👉 [See current Firecrawl plans and open a free account](https://firecrawl.link/frvps)

Firecrawl is a web data API: you send it a URL, it returns clean Markdown, structured JSON or a screenshot that an LLM or agent can read. The cloud version renders JavaScript, follows links across a site, searches the live web and can drive a browser (clicks, form fills, waiting on elements). An open-source Docker build exists, but anti-bot routing, browser actions and the hosted endpoints only run on the managed platform.

## Firecrawl promo codes: what each one gives you and where to enter it

All three working codes are documented on Firecrawl's own domain.

**NATE10**: 10% off your first purchase, applied at checkout on any plan. "First purchase" is the phrase that matters. A partner page tracking the same offer states the discount applies once to the first paid invoice and later renewals bill at the regular rate, which is what the offer wording implies.

**NATE**: 1,000 free credits, redeemed in Settings → Billing instead of at checkout. Handy if you want to try the API without spending your monthly free allowance.

**STUDENTEDU**: 10,000 free credits through Firecrawl's student program, for anyone with a valid academic email enrolled in a college, university or accredited program, used for educational or personal projects. Sign up with the edu address, enter the code in Settings → Billing, and the credits land immediately. that.promo recorded the shift to a public code on November 14, 2026 and re-checked it against the official program page on December 3.

One practical wrinkle with NATE10: Firecrawl's checkout doesn't reliably show a coupon field. A referral-tracking partner page describes its own 10% as applying automatically with no code entry, which suggests the discount can be attached to the session rather than typed in. If you reach a checkout with no box, read the total before confirming instead of assuming the 10% came off.

### The coupon-site codes to ignore

Aggregators list several Firecrawl codes that appear nowhere on Firecrawl's site. A December 2026 check of CouponSolver showed HERK10 and FLOWFUL10 (both "10% off, members only"), plus BUILD04 and LAUNCH39, which promise a cheat sheet or an agent template rather than money off. None has official backing, and the two gift codes describe a checkout mechanism Firecrawl doesn't visibly have.

HERK10 is the one to watch for, since it reads like a mangled version of the real NATE10. It isn't the same code and there's no evidence it works. SimplyCodes' December 2026 summary offers only a vague "10% off select items" with no code attached. The 50%-off codes circulating on coupon pages are marked expired at the source.

## Every Firecrawl plan and current price

Five self-serve plans plus a quoted Enterprise tier. Everything bills in US dollars, whatever your billing address or payment method.

| Plan | Monthly | Annual (per month) | Credits/month | Concurrency / rollover | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 | 2 / none | [Start on the free plan](https://firecrawl.link/frvps) |
| Hobby | $19 | $16 ($190/yr) | 5,000 | 5 / none | [Pick Hobby](https://firecrawl.link/frvps) |
| Standard | $99 | $83 ($990/yr) | 100,000 | 25 / none | [Pick Standard](https://firecrawl.link/frvps) |
| Growth | $399 | $333 ($3,990/yr) | 500,000 | 50 / none | [Pick Growth](https://firecrawl.link/frvps) |
| Scale | $749 | $599 ($7,190/yr) | 1,000,000 | 100 / 1 month, annual only | [Pick Scale](https://firecrawl.link/frvps) |
| Enterprise | Quoted | Quoted | Quoted | Custom / by contract | [Ask about Enterprise terms](https://firecrawl.link/frvps) |

Two features separate the tiers more than the credit count does. Concurrency is how many pages render at once, from 2 on Free to 100 on Scale. Rollover is nearly absent: only Scale carries unused credits into the next month, and Firecrawl's billing docs limit that to annual Scale, even though the pricing FAQ phrases it more loosely.

Free also throttles hard: 10 requests a minute for scrape, search and map, and 2 a minute for crawl or the agent endpoint.

The number worth comparing across tiers is the price of 1,000 credits, not the sticker price.

| Plan | Per 1,000 credits (monthly) | Per 1,000 (annual) | Annual total vs 12 monthly payments | Extra credits per $5 top-up |
| --- | --- | --- | --- | --- |
| Free | free | free | $0 | not offered |
| Hobby | $3.80 | $3.17 | $190 vs $228 (saves $38) | 1,000 |
| Standard | $0.99 | $0.83 | $990 vs $1,188 (saves $198) | 2,000 |
| Growth | $0.80 | $0.67 | $3,990 vs $4,788 (saves $798) | 2,500 |
| Scale | $0.75 | $0.60 | $7,190 vs $8,988 (saves $1,798) | 5,000 |

A Hobby credit costs almost four times what a Standard credit costs. Annual billing cuts 16.7% on Hobby, Standard and Growth, and 20% on Scale.

What the 10% code is actually worth: about $19 off a $190 Hobby annual invoice, $99 off Standard's $990, $719 off Scale's $7,190. On Hobby, choosing annual saves you twice as much as the promo code does.

## What one Firecrawl credit buys

The base rate is 1 credit per page on a simple scrape or crawl, and 1 credit per map call. Most useful work costs more, and the surcharges stack.

- **JSON output, question-answering or highlights:** +4 credits per page, so a JSON scrape is 5 credits. The free month covers 1,000 Markdown pages or 200 JSON pages.
- **Zero data retention:** +1 per page. Audio, video, PII redaction and the optional prompt-injection check: +4 each.
- **Search:** 2 credits per 10 results, rounded up, so 11 results cost 4. Scraping the results adds per-page charges on top; 100 searches that each return and scrape 10 pages cost 1,200 credits, not 200.
- **PDFs:** the billing docs say 1 credit plus 1 per PDF page, making a 10-page file 11 credits. A November 2026 teardown by Ryan Kowalski, published on dev.to, scraped a 6-page IRS form and was billed 6. Test one of your own files before budgeting a batch.
- **Browser sessions (Interact):** 2 credits per minute when you send code, 7 per minute with a natural-language prompt, one-minute minimum.
- **Agent endpoint:** 5 free runs a day, then usage billing. The default cap is 2,500 credits per run, roughly two and a half free months in one go, and the docs say most runs spend "a few hundred."
- **Special sources:** x.com costs 30 credits (34 with JSON), LinkedIn data through partners runs 5 to 40 credits per profile, and monitoring costs 1 credit per page per check.

Here's what 1,000 credits covers in practice: 1,000 Markdown pages, 200 JSON pages, around 90 to 100 ten-page PDFs, 500 searches of 10 results without opening them, 83 searches that return and scrape 10 pages each, 500 minutes of code-driven browsing, 142 minutes of prompt-driven browsing, or 33 x.com requests.

Errors aren't free. A page that returns 403 or 404 still costs 1 credit. Firecrawl's billing docs are explicit that the charge depends on whether Firecrawl returned a document, not whether the target site returned a success code. A request that returns no document at all costs nothing.

Two more quirks from that same November teardown: cached pages were billed at full price, and a map call that returned 30 URLs was charged 1 credit. The pricing table's API section says "1 per page" for map; the billing docs say 1 per call. The charge followed the docs, so budget map as per-call.

## The billing quirks that make your dashboard look broken

Between November 1 and 19, 2026, that dev.to account's Usage page reported 2,351 credits of work while the balance panel read 1,000 granted, 1,000 used, 0 remaining. The gap comes from hosted MCP calls. When Firecrawl is called from ChatGPT, Claude, Codex and similar apps, those requests draw on a daily MCP credit allowance before touching your team's credits, and the allowance resets at 07:12 UTC.

Firecrawl doesn't publish the size of that allowance. It isn't on the pricing page, the billing docs, the rate-limit page or the MCP documentation. Daily totals in that account ran from 47 to 383 credits with no visible ceiling. If you plan to use Firecrawl mostly through an AI assistant, expect the balance panel to understate what you actually consumed.

Then there's pay-as-you-go. Paid plans let you add credits in $5 increments once the monthly allowance is spent. You set a monthly cap in whole multiples of $5, enter 0 to stop dead at the plan limit without charging your card, or leave the field blank. A blank field means no cap at all, which is the single most expensive default in the whole system.

Top-up pricing is worse than plan pricing: on Hobby, $5 buys 1,000 extra credits, against the $3.80 per 1,000 you pay inside the plan. Each tier also has an overage allowance that keeps requests flowing while a top-up clears, from 1,500 credits on Hobby to 600,000 on Scale. Firecrawl describes it plainly as headroom, not credits you keep.

One more: Hobby is also sold on AWS Marketplace at $192.00 for a 12-month contract, which is $2 more than buying direct.

## Renewals, upgrades and refunds

The 10% comes off one invoice. Renewals run at list price unless you switch plans or cancel.

Refunds aren't part of the deal. Firecrawl's terms of service say, in as many words, "We do not provide refunds for any reason on our Services." There's no trial period on paid plans either; the free tier is the trial.

Upgrades take effect the moment you pay. You're charged the new plan's full price that day, with no proration, and the billing cycle restarts. Unused credits from the old plan carry over even if that plan had no rollover. Moving from monthly to annual on the same or a higher tier counts as an upgrade, so timing matters: switching to annual a week after paying monthly means paying twice for that stretch. Downgrades wait for the renewal date.

On Free, running out is a hard stop. Billed requests return HTTP 402, "Payment Required: Insufficient credits," until the monthly reset, and pay-as-you-go isn't available on that tier at all.

If you're going to buy, buy the year on the plan you actually need and apply the code to that first invoice. 👉 [Compare plans and apply a first-purchase code](https://firecrawl.link/frvps)

## Which plan fits your workload

The credit table settles most of this, because JSON changes the arithmetic fivefold.

**Free** works for Markdown-only extraction of a few hundred pages a month, prototyping a pipeline, or occasional calls through an AI assistant. It's also the right tier for anyone who hasn't yet confirmed Firecrawl returns usable data from their target sites.

**Hobby annual** fits solo developers and small tools that need JSON output on a few hundred pages, or a few thousand Markdown pages. At $190 a year it's $38 cheaper than monthly, and the 10% code brings the first year to roughly $171.

**Standard** is the first tier with 25 concurrent renders and 100,000 credits, which is 20,000 JSON pages or 100,000 Markdown pages a month at $0.83 per 1,000 annually. Teams running production crawls on a schedule land here.

**Growth** doubles nothing except volume and concurrency: 500,000 credits, 50 concurrent browsers, $0.67 per 1,000 on annual billing.

**Scale annual** is the only plan with rollover and the only one at 100 concurrent renders. If your usage swings hard between quiet and busy weeks, the one-month carryover is worth more than the per-credit difference.

**Enterprise** is quoted, contract-based, and worth asking about only when you need invoicing against a signed order form, custom throughput, or rollover longer than a month.

Cases where you probably shouldn't buy anything: a one-off scrape of a few dozen pages, a site you already crawl with your own headless browser, or a workload that doesn't need managed rendering or anti-bot routing. Those are the parts of Firecrawl you'd be paying for.

## Before you enter a card

Two checks. First, confirm the discounted total on the invoice preview, since the code applies once and renewals revert to list. Second, if you're on a paid plan, set the pay-as-you-go monthly limit to an actual dollar figure, because a blank field means unlimited spending and there are no refunds on the other side of it.

For most readers the sequence is: free tier to validate the output, then Hobby annual with NATE10 on the first invoice, then move up only when the credit math forces it. 👉 [Start with Firecrawl's free credits and see the current plan prices](https://firecrawl.link/frvps)
