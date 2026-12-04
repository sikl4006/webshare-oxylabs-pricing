# Webshare vs Oxylabs: Which Is Cheaper per GB, Who Actually Needs the Enterprise Pool, and What the Free Tier Covers (Full Plan Table + Cost per 1,000 Successful Requests)

Webshare is cheaper than Oxylabs on every product both companies sell, and for most people comparing the two it is also the one that works. Rotating residential starts at **$3.50/GB** on a 1GB plan. A hundred shared datacenter IPs cost **$2.99/month**. There is a permanent free tier of 10 datacenter proxies with 1GB of traffic a month that does not ask for a card.

Oxylabs starts at **$6/GB** on its smallest residential plan (5GB for $30), or **$8/GB** if you buy pure pay-as-you-go traffic, with datacenter IPs from $1.20 each.

The useful question is narrower than "which provider is better." Do your targets need residential origin, mobile carrier IPs, or a managed unblocker? If they don't, the enterprise tier buys capacity you will never touch. If they do, no amount of cheap bandwidth will rescue you.

Below: the full Webshare catalog at current prices, a line-by-line price comparison with the billing units kept straight, the ownership detail most comparisons skip, and a four-tier rule for choosing between them based on measured success rate.

> **Short version for most readers:** run 100 requests at your real targets through Webshare's free 10 datacenter proxies before paying anyone. If success is above roughly 90%, paid datacenter at $2.99/month for 100 IPs is the whole answer. If it lands between 70% and 90%, try Webshare's rotating residential at $3.50/GB next.
>
> 👉 [See current Webshare plans, the free tier and the per-GB ladder](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## The full Webshare plan lineup and what each one costs

Webshare sells four product families: datacenter proxies (shared, private, dedicated), static residential or ISP proxies, rotating residential bandwidth, and the free datacenter tier. Datacenter and ISP plans are billed per IP per month. Residential is billed per gigabyte. The two units are not interchangeable, which is where a lot of bad comparisons start.

| Plan | What you get | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free datacenter | 10 shared datacenter proxies, 1GB/month bandwidth, no card required | $0.00 | Monthly, ongoing | [Start on the free tier](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Shared datacenter | 100 to 60,000 IPs, 250GB to unlimited bandwidth, 500 to 3,000 threads | From $2.99/mo for 100 IPs (about $0.0299/IP) | Monthly, per IP | [Check shared datacenter pricing](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Private datacenter | Same pool, each IP shared with at most two other users | Per-IP, configured in the plan builder | Monthly, per IP | [Configure a private datacenter plan](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Dedicated datacenter | Exclusive IPs, no sharing | Per-IP, configured in the plan builder | Monthly, per IP | [Price out dedicated IPs](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Static residential (ISP), shared | ISP-registered IPs, from 20 IPs | From $6.00/mo for 20 IPs (about $0.30/IP) | Monthly, per IP | [See static residential entry pricing](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Static residential, private/dedicated | Up to two other users on private, sole use on dedicated; a single dedicated IP runs $3.80/mo with unlimited bandwidth | $0.30/IP at 20 IPs down to about $0.225/IP at 10,000 | Monthly, per IP | [Compare ISP tiers](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Rotating residential | 195 countries, country/city/ASN targeting plus US state and ZIP | $3.50/GB at 1GB, $2.75 at 10GB, $2.45 at 50GB, $2.25 at 100GB, $1.40 at 3,000GB | Monthly, per GB | [See the residential per-GB ladder](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |

Three things about that table are easy to miss.

Bandwidth caps on datacenter plans are per plan, not per IP, and unlimited bandwidth is a threshold feature rather than something the entry price includes. If you are moving large HTML pages through 100 cheap IPs, do the page-size arithmetic before assuming $2.99 covers everything.

The headline per-IP rate corresponds to one specific configuration. Switching proxy count, bandwidth, sub-users or replacement frequency changes the total.

Rotating residential shows a struck-through $7.00/GB list price next to the $3.50/GB entry rate. Nobody pays the $7.00. What you actually pay is the tier your volume lands in, and the ladder above is the one to budget against.

## Webshare vs Oxylabs pricing, product by product

The billing units differ, so keep them separate. Oxylabs quotes residential per GB with a $8/GB pay-as-you-go rate and a $6/GB rate on its 5GB minimum plan. Those are two views of the same product, not a contradiction: $30 for 5GB works out to $6/GB, while topping up outside a subscription runs at $8/GB.

| Product | Webshare | Oxylabs |
| --- | --- | --- |
| Rotating residential | $3.50/GB at 1GB, down to $1.40/GB at 3,000GB | $6/GB on the 5GB plan ($30 minimum), $8/GB pure PAYG, about $4.00/GB on Advanced and $2.50/GB at the 1TB Corporate tier |
| Datacenter | Free 10 IPs; 100 shared IPs for $2.99/mo | From $1.20/IP; 10 shared IPs for $12 |
| ISP / static residential | $0.30/IP (20 IPs for $6); single dedicated IP $3.80/mo | $16/mo for 10 shared ISP or 5 dedicated ISP |
| Mobile | Not offered | $9/GB PAYG, 4GB for $30, 20M+ IPs across 140+ countries |
| Managed unblocking | None | Web Unblocker 8GB/$75, Web Scraper API from $49/mo, Headless Browser 50GB/$300 |

On the two products both companies sell in comparable form, Webshare's unit price is roughly half. Residential is $3.50/GB against $6/GB at entry. Shared ISP is $6 for 20 IPs against $16 for 10.

Oxylabs' argument is not price per unit. It is the four products Webshare does not have: a 175M+ residential pool against Webshare's 80M+, coordinate and geohash targeting alongside country, state, city, ZIP and ASN, mobile carrier IPs, and the three managed extraction tools.

## They are the same company, and that changes less than you would expect

Oxylabs and Webshare joined forces in September 2022, when Oxylabs acquired Webshare. Webshare continues to operate as an independent company, with Oxylabs providing resources and industry expertise behind the scenes.

The catalog, dashboard, pricing, support model and target customer stayed separate. A Webshare subscription does not give you access to Oxylabs' mobile pool, and an Oxylabs account does not give you Webshare's $2.99 datacenter plans. Nothing you buy on one side transfers to the other, and support tickets do not cross over.

That matters for one practical reason: a lot of comparison content treats the two as rival philosophies when they are two positions inside one group. The group covers the budget self-service end through Webshare and the enterprise end through Oxylabs, and it has no incentive to make either one cheaper than it needs to be.

## Performance: what an independent test found

Atlas, a third-party proxy benchmark, scores Webshare at **85.1 (grade A, ranked 2nd of 18 networks)** and Oxylabs at **71.6 (grade B, 13th of 18)**. That is not a ranking of engineering quality. It is a ranking of how well each network handled the benchmark's target mix at the price charged.

The detail is more interesting than the headline:

- **Success rate** is close: 8.9/10 for Webshare, 8.7/10 for Oxylabs.
- **Median latency** favors Oxylabs slightly, 770ms against 796ms.
- **Challenge score**, which measures handling of anti-bot defenses, favors Oxylabs clearly: 8.4/10 against 6.3/10.
- **Social media targets** are the one category where Oxylabs runs away with it, scoring well above Webshare. Webshare wins on search, profile and AI-related targets.
- **Cost per 1,000 successful requests** came out at $2.01 to $2.59 for Webshare and $2.77 to $8.40 for Oxylabs.

Two caveats before anyone treats those numbers as final. The test is a single-window sample, not a longitudinal study, and its observed unique-IP counts (195K for Oxylabs, 2.03M for Webshare) measure exits actually handed out during the run, not the size of either advertised pool. The two pools also overlap substantially, so neither is a fully distinct supply of addresses. Use the scores to decide what to test, then test.

## Cost per 1,000 successful requests, and where the cheap option stops being cheap

The arithmetic that decides most purchases is not the per-GB rate. It is cost divided by successes.

Take a million pages. Through Webshare's 100 shared datacenter IPs at $2.99/month, the cost is roughly **$0.003 per 1,000 pages**, because you are renting addresses rather than buying traffic. The same million pages through Webshare residential at the 100GB tier ($2.25/GB) lands near $450, or about $0.45 per 1,000. Oxylabs residential at $4.00/GB runs near $800; at the $2.50/GB Corporate tier, near $500.

Now apply a success rate. At 92% success, the datacenter figure moves from $0.003 to about $0.0033 per 1,000 successful pages and still wins by two orders of magnitude. At 25% success it becomes about $0.012, and you are still missing 750 of every 1,000 pages. No retry budget produces pages that the target refuses to serve.

That is the entire case for paying more: not cheaper bandwidth, but requests that come back with the content you asked for in the first place.

One measurement trap makes weak setups look functional. **A 200 response containing a challenge page is a failure, not a success.** If your test counts HTTP status codes instead of parsed content, you will conclude a cheap proxy works when it is quietly being blocked.

## The limits that decide whether either one fits

Oxylabs has a concurrency cliff worth knowing before you commit. If your success rate on a single domain drops below 40% within a five-minute window, that domain gets throttled to 1 request per second with HTTP 429 responses. Retry storms make it worse rather than better. Workloads that hammer one protected site need pacing built in from the start.

Contract terms also carry weight. Minimum monthly commitments on some Oxylabs products are set per statement of work rather than on the public rate card, and termination for convenience requires **90 days' written notice** where the statement of work is silent. KYC adds days to onboarding on some products. Refunds on eligible self-serve, non-pay-as-you-go plans generally run to 3 days with usage under 20% (10% for enterprise accounts), subject to conditions. Support is genuinely tiered by account size: large accounts get a dedicated manager and 24/7 coverage, smaller ones get considerably less.

Webshare's constraints are different in kind.

High concurrency aimed at one small geographic region degrades, because the regional pool is smaller than the global headline number suggests. There is no anti-bot unlocking layer, so a hard target is a reason to change vendors rather than upgrade a plan. Datacenter bandwidth allowances vary by plan and are easy to overlook. The struck-through list prices are display only; budget against the tier rate you will actually be billed. And the refund window is **2 days**, with strict limits on usage and proxy count, which is short enough that the free tier is the smarter first test.

## Pick by success rate, not by brand

Run this in order. It costs nothing to start.

1. Take Webshare's 10 free datacenter proxies and fire 100 requests at your actual targets, not a test page.
2. Count blocks, CAPTCHAs and soft-blocks honestly, treating challenge pages as failures.
3. **Above about 90% success:** buy Webshare datacenter and stop reading comparisons. At $2.99 for 100 IPs, nothing else is close.
4. **Between 70% and 90%:** try Webshare's rotating residential at $3.50/GB before moving up a tier. It is the cheapest way to find out whether residential origin is the missing ingredient.
5. **Between 50% and 70%:** look at a mid-priced residential specialist. You are paying for pool freshness at this point, not for a bigger brand.
6. **Below about 50%:** your targets are genuinely defended and you need an unblocker rather than a proxy. This is the band where Oxylabs' Web Unblocker at $75/month for 8GB, or a comparable managed service, earns its price. Cheaper proxies will keep failing no matter how many you rotate.

The same logic applies inside Webshare's own catalog. Datacenter first, static residential when a login or session has to stay on one address, rotating residential when the target cares where the IP comes from.

## FAQ

**Is Webshare owned by Oxylabs?**
Yes. Oxylabs acquired Webshare in September 2022. Webshare still runs its own catalog, dashboard, pricing and support, and the two products are not interchangeable in either direction.

**Does Webshare have mobile proxies?**
No. If you need 3G, 4G or 5G carrier IPs, Oxylabs is the only one of the two that sells them: 20M+ mobile IPs across 140+ countries, at $9/GB pay-as-you-go or 4GB for $30.

**Does Webshare have a free trial?**
There is no residential trial. There is a permanent free datacenter tier: 10 proxies with 1GB of bandwidth a month, no card, no expiry. For most evaluation purposes that is more useful than a trial, because it does not run out mid-test.

**Which is cheaper for 100GB of residential traffic?**
Webshare, at $2.25/GB on its 100GB tier, roughly $225 a month. Oxylabs' published ladder runs from $6/GB on 5GB down to about $2.50/GB at the 1TB Corporate tier, so a 100GB purchase sits between those two points and needs confirming on the plan page before you budget for it.

**Can I get a refund if it does not work?**
Oxylabs offers 3 days with usage under 20% on eligible self-serve, non-pay-as-you-go plans, conditions apply. Webshare allows 2 days with strict low-usage and proxy-count limits. Neither window is generous, which is why the free tier and a small pilot beat a large first order.

## The final call

Match the plan to the target and the decision mostly makes itself.

Easy pages at volume go to Webshare shared datacenter, $2.99 for 100 IPs. Sites that tie a session to one address go to Webshare static residential at about $0.30/IP. Residential origin on a budget goes to Webshare rotating at $3.50/GB. Mobile carrier IPs, coordinate-level targeting, formal procurement with KYC and SLAs, or a hard target that needs an unblocker go to Oxylabs.

Two things to confirm before you pay anyone. Run your own 100-request test and count challenge pages as failures, and check the rate you will be billed at after the entry tier rather than the struck-through display price.

👉 [Start with the free 10 proxies and see the current Webshare price ladder](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)
