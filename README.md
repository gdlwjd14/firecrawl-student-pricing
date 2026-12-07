# Web scraper student discount: what Firecrawl's STUDENTEDU code is worth, how many pages 10,000 credits scrape, and when a paid plan earns its price (full pricing table)

Firecrawl publishes one student code: `STUDENTEDU`. Sign up with an academic email address, open Settings → Billing, paste the code, and 10,000 credits are added to the account instantly. No card, no trial countdown, no sales call. Firecrawl's student page ties eligibility to a valid academic email at a college, university or accredited program, and asks that the credits go to educational or personal projects.

What follows is the full plan and price list as Firecrawl's pricing page showed it in August 2026, the reason a valid code sometimes comes back rejected, a credit-to-page conversion you can plan a thesis around, and the point where Firecrawl stops being the right tool for your targets.

> **Quick pick.** Claim `STUDENTEDU` and stay on the free tier. Move to Hobby at $16 per month billed annually (5,000 credits) only after a month of real traffic shows 1,000 credits a month isn't enough. 👉 [Claim the Firecrawl student credits](https://firecrawl.link/frvps)

## Firecrawl plans and prices

There is no general-purpose Firecrawl discount code. The largest lever on the bill is annual billing, and Firecrawl prints the savings on its own pricing page.

| Plan | Price per month, billed annually | Credits per month | Best for | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 | 1,000 | Testing the API, one small course project | [Start free and add the student credits](https://firecrawl.link/frvps) |
| Hobby | $16 | 5,000 | A single thesis or side project with steady scraping | [Open Hobby at $16/month billed annually](https://firecrawl.link/frvps) |
| Standard | $83 | 100,000 | A lab or small team running several projects | [Open Standard at $83/month billed annually](https://firecrawl.link/frvps) |
| Growth | $333 | 500,000 | Daily crawls of large sites, department-level pipelines | [Open Growth at $333/month billed annually](https://firecrawl.link/frvps) |
| Scale | $599 | 1,000,000 | Production workloads needing invoice billing and rollover | [Open Scale at $599/month billed annually](https://firecrawl.link/frvps) |
| Enterprise | Custom | Custom | Contracts, zero data retention, SSO, IP allowlisting | [Ask about Enterprise terms](https://firecrawl.link/frvps) |

Figures come from Firecrawl's pricing page as read in August 2026, in USD, shown as the monthly rate you pay when billed annually. The published annual savings are $38 on Hobby, $198 on Standard, $798 on Growth and $1,798 on Scale, which works out to 16.7% on the first three tiers and 20% on Scale. Firecrawl states the discount itself; the percentages are arithmetic from those savings. That reading is four months old, so confirm the number on the checkout page before you commit.

Scale adds invoice billing against a signed order form and lets unused credits carry one month. Enterprise adds a data processing agreement, key locking, IP allowlists and zero data retention on approved cases.

## How to claim STUDENTEDU, and why the code sometimes comes back rejected

Three steps, exactly as Firecrawl's student page lays them out:

1. Sign up with your educational email address. Use the academic address itself, not a personal one you plan to switch later, because verification is tied to that domain.
2. Go to Settings, then Billing.
3. Enter `STUDENTEDU`. Firecrawl says the 10,000 credits are added instantly.

The rejection problem is a placement problem. Firecrawl's billing documentation describes two coupon types that behave differently:

- **Credit coupons** add bonus credits and are redeemed any time from the Billing section of the dashboard. Bonus credits sit outside your monthly allotment and survive an upgrade or downgrade. The student code is one of these.
- **Subscription coupons** discount the plan price and can only be applied inside the Stripe checkout flow, when you first subscribe or change plans. If checkout is already complete, there is no field to paste one into.

That split accounts for most reports of a working code failing: a checkout-only subscription coupon pasted into the dashboard, or a credit coupon pasted into Stripe. Neither field accepts the other type.

One thing the student page doesn't spell out is an existing account. It describes the flow as an academic-email signup with verification bound to the academic domain, so if your Firecrawl account runs on a personal address, the documented path starts with a new signup on the university address. Ask support before you assume the credits can be moved onto the older account.

## What 10,000 credits actually scrape

Firecrawl bills per operation, and the operation you pick changes the page count by a factor of five or more. The official billing docs list scrape at 1 credit per page, crawl at 1 credit per page plus the same per-page option costs, map at 1 credit per call, search at 2 credits per 10 results rounded up, and interactive browser sessions at 2 to 7 credits per browser minute with a one-minute minimum.

Plain scrape returns clean markdown for roughly 1 credit. Turn on JSON mode or structured extraction, where a model pulls fields against your schema, and third-party breakdowns put that same page at around 9 credits. One account-level audit published in November 2026 measured JSON output at closer to five times the plain rate, so budget somewhere between 5x and 9x for anything with a schema.

Run the arithmetic on the student grant:

- At 1 credit per page, 10,000 credits is about 10,000 plain markdown pages.
- At 9 credits per page, it is about 1,100 pages of structured extraction.
- The free tier is 1,000 credits a month, so the grant equals ten months of free-tier usage delivered at once, or one fifth of a Hobby month's 5,000 credits.

For a dissertation corpus, a one-off dataset build or a hackathon weekend, that is a real budget. For anything continuous, it buys you about a month of light Hobby-level work and then stops. 👉 [Put the 10,000 credits on a free Firecrawl account](https://firecrawl.link/frvps)

One detail worth knowing before you point it at a hard site: a November 2026 account audit reported that a page returning a 403 or 404 still costs a credit. Failed requests are not free.

## Why the bill climbs without anyone buying anything

Two settings and one billing change explain almost every surprise invoice.

**Smart Upgrade.** From 1 June 2026, Smart Upgrade replaced Auto-Recharge. When your credit balance reaches zero, Firecrawl moves you to the next credit tier automatically and bills the pro-rated difference so requests keep flowing. That is good behaviour for a production pipeline and a bad behaviour for a crawl you left running overnight, because the plan escalates without a purchase decision from you.

**Crawl without a limit.** Every runaway bill in the third-party account reports traces back to a crawl that found a paginated archive, a calendar or a faceted search and kept following links. Pass an explicit `limit` on every crawl, not only on the ones you expect to be large. The MCP tool descriptions don't state a default page cap.

**Credits don't roll over on self-serve plans.** The monthly allotment resets. Rollover exists on Scale for one month and on Enterprise by contract, and nowhere else. A workload with one big crawl and three quiet weeks wastes part of every month's allowance, so size the plan to your median month and let the upgrade path absorb the peaks.

Related constraints worth checking before you pay:

- Firecrawl doesn't sell a usage-only plan. Every tier is a monthly credit allotment, with extra credits purchasable on top.
- A monthly pay-as-you-go limit exists on paid plans; a blank limit means no cap.
- Each plan carries an overage allowance that keeps requests running while a top-up settles, from 1,500 credits on Hobby to 600,000 on Scale. Firecrawl is explicit that this is headroom, not credits you keep, and requests return HTTP 402 once it's gone.
- Downgrading mid-cycle forfeits the remaining balance, because credits reset instead of rolling. Do it at a renewal boundary.

👉 [Compare the tiers before Smart Upgrade picks one for you](https://firecrawl.link/frvps)

## Where Firecrawl is the wrong purchase

Firecrawl produces some of the cleanest LLM-ready markdown in the category. It is not an anti-bot product, and buying it as one is the expensive mistake students make with a $16 budget.

The published numbers disagree, and the disagreement is instructive. Proxyway's testing measured roughly 33% success on protected sites. A more recent Scrapeway run covering 14–28 August 2026 measured 64%. Different samples and different dates, so treat the pair as a range rather than a specification. If a meaningful share of your targets sit behind Cloudflare or DataDome, you will spend credits on failures and conclude Firecrawl is expensive, when what happened is that a parser got handed a proxy problem.

Two ways out that don't involve paying more:

- Route pages you only need raw HTML from through a cheaper fetcher, and keep Firecrawl for the pages feeding a model.
- Self-host the open-source core if your targets are open, undefended pages and you are willing to own the deployment. This removes the credit meter entirely and replaces it with infrastructure work.

👉 [Test your own target mix on the free 1,000 credits first](https://firecrawl.link/frvps)

## Other web scraper student discounts

The rest of the category runs academic programs too. None of them publish a code you can paste in a dashboard; all of them require an application and a human on the other side.

| Tool | Documented student offer | Terms and verification | Caveat |
| --- | --- | --- | --- |
| Octoparse | Up to 50% off any plan (education page); 15%–30% off across education, exposure and non-profit programs (help-center article, 30 Aug 2025) | Students, teachers and researchers; form plus student ID, teacher certificate or institutional email; manual review; coupon supplied for checkout; one request per person | The two pages give different ranges and neither is dated on the marketing side; treat 15%–30% as the policy figure and 50% as the ceiling |
| Apify | 50% off any paid plan: Starter, Scale or Business | University email for verification, or ISIC if you don't have one; maximum one semester (four months); academic use only; Apify reserves the right to check usage against your project description | Time-limited, so start the clock when the project starts, not when you apply |
| ScraperAPI | Education plan: 50,000 credits for $10, academic account valid 24 months | For projects run by a university, NGO or public body; concurrency capped at 25; free credits considered for high-impact projects | The page carries an April 2024 date, so confirm the offer still exists before budgeting around it |

Octoparse's academic footprint is real at scale: Purdue University's Center for Food Demand and Sustainability Analysis monitors 20 online supermarket chains daily across roughly 342 zip codes, tracking more than 2.3 million products a day. That is the kind of workload a no-code tool handles well, and it is also the kind that would burn through 10,000 Firecrawl credits in a morning.

## Pick by situation

- **One course project, one paper, one hackathon.** Free tier plus `STUDENTEDU`. Buy nothing. 10,000 credits covers roughly 10,000 plain pages or 1,100 structured ones.
- **You measured a monthly burn above 1,000 credits.** Move to Hobby at $16 per month billed annually. Above 5,000 credits a month, Standard at $83 is the next step, not a bigger Hobby top-up.
- **Your targets are heavily protected.** Split the workload. Firecrawl for the pages it can reach, a dedicated unblocker for the rest. A student discount does not close a 33%–64% success gap.
- **You have engineering time and open targets.** Self-host the open-source core and skip the credit meter.
- **Your usage is lumpy.** Buy for the median month. Rollover doesn't exist below Scale, so a peak-sized plan wastes credits every quiet week.

## FAQ

**How many credits does the Firecrawl student code give?**
10,000, per Firecrawl's own student program page. Third-party posts quoting a different figure are not backed by the vendor page.

**Can I apply it to an account I already have?**
The documented flow is a signup on your academic email, with verification tied to that domain. If your account uses a personal address, ask support about moving the credits rather than assuming.

**How long will 10,000 credits last?**
About 10,000 plain markdown pages, or roughly 1,100 pages with structured extraction enabled. As a reference point, it matches ten months of free-tier allowance and one fifth of a Hobby month.

**Do Firecrawl credits roll over?**
Not on Free, Hobby, Standard or Growth. Scale carries one month; Enterprise is contractual. Downgrade at a renewal boundary or you lose the balance.

**How much does annual billing save?**
$38 on Hobby, $198 on Standard, $798 on Growth and $1,798 on Scale, at 16.7% for the first three and 20% for Scale, based on Firecrawl's published savings in August 2026.

**Why did my bill go up when I didn't upgrade?**
Check three things: whether Smart Upgrade moved you a tier when the balance hit zero, whether extraction mode is on by default, and whether a crawl ran without a `limit`.

Two checks before you pay anything. Re-read the price on the checkout page, since the figures here were read in August 2026 and pricing moves. Then look at your crawl config: an explicit `limit` on every crawl and markdown instead of JSON where you don't need typed fields will save more than any code on this page.

👉 [Get started with the student credits on Firecrawl](https://firecrawl.link/frvps)
