# MilesWeb WooCommerce hosting: which plan your store needs, what $3.99/mo really covers, and what to confirm before you pay (full plan table)

MilesWeb lists four WooCommerce plans on its US site, and the entry price is **$3.99/mo** against a struck-through $14.99 (shown as 70% off). The other three are Alpha Cloud at **$7.99/mo**, Beta Cloud at **$15.99/mo** and Zeta Cloud at **$29.99/mo**, discounted from $27.99, $44.99 and $64.99. All four figures are three-year rates: the page's billing toggle defaults to a 3-year term, and the checkout links carry a triennial billing cycle. Monthly and annual prices exist as toggle options but no monthly number is published anywhere on the site.

Renewal is where the pages stop agreeing. The India product page states "Same price at renewal - Guaranteed" and its FAQ rules out a renewal hike, while the same page advertises 66% to 80% off list prices. MilesWeb's separate renewal-pricing page on its UK site says plans "will automatically renew at our standard pricing structure" once the promo period ends. No WooCommerce renewal rate is published on any of the three regional sites, so treat the renewal line as unverified until you see it in the cart.

What follows is a buying checklist: what separates the four tiers in real resources, which one a single store actually needs, the backup and trial details that live only in fine print, and how the US, UK and India versions of the same product differ.

> **Quick pick:** one store, a few hundred SKUs, tens of orders a day: **Business at $3.99/mo** on the three-year term is enough. Two or more stores, or traffic near 200,000 visits a month: Alpha Cloud or Beta Cloud. Zeta only makes sense if you need 6 CPU cores, 12GB RAM and 150 concurrent connections.
> 👉 [Compare all four WooCommerce plans and current prices](https://milesweb.com/hosting/woocommerce-features?aff=8575)

## The four US plans, side by side

| Plan | CPU · RAM | NVMe · inodes | Price (3-year term) | Order |
| --- | --- | --- | --- | --- |
| Business | 3 cores · 3GB | 200GB · 700,000 | **$3.99/mo** (list $14.99, save 70%) | [ Business at $3.99/mo](https://milesweb.com/hosting/woocommerce-features?aff=8575) |
| Alpha Cloud | 2 cores · 4GB | 250GB · 3,000,000 | **$7.99/mo** (list $27.99, save 59%) | [ Alpha Cloud at $7.99/mo](https://milesweb.com/hosting/woocommerce-features?aff=8575) |
| Beta Cloud | 4 cores · 8GB | 300GB · 4,000,000 | **$15.99/mo** (list $44.99, save 70%) | [ Beta Cloud at $15.99/mo](https://milesweb.com/hosting/woocommerce-features?aff=8575) |
| Zeta Cloud | 6 cores · 12GB | 350GB · 5,000,000 | **$29.99/mo** (list $64.99, save 62%) | [ Zeta Cloud at $29.99/mo](https://milesweb.com/hosting/woocommerce-features?aff=8575) |

All four include unmetered bandwidth, unlimited free SSL certificates, a free domain ($15 value), LiteSpeed with HTTP/2, free Cloudflare CDN, WP-CLI, Git, Memcached, OPCache, PHP 4.4 through 8.2, a WAF, brute-force protection, malware scanning, 2FA, CageFS and CloudLinux isolation, plus a 30-day money-back guarantee, a 99.9% uptime guarantee and 24/7 support.

The numbers that decide whether checkout holds up under load sit in a second table, because they are not the ones the marketing copy leads with:

| Plan | Concurrent connections (EP) · processes (nPROC) | I/O limit | MySQL databases · size cap | Mailboxes · websites |
| --- | --- | --- | --- | --- |
| Business | 50 · 100 | 5 MBPS | 100 · **1GB per DB** | 100 · 100 |
| Alpha Cloud | 50 · 100 | 10 MBPS | Unlimited · 10GB per DB | 150 · 400 |
| Beta Cloud | 100 · 200 | 20 MBPS | Unlimited · 10GB per DB | 200 · 400 |
| Zeta Cloud | 150 · 300 | 40 MBPS | Unlimited · 10GB per DB | 250 · 400 |

**Alpha Cloud costs twice as much as Business and has one fewer CPU core** (2 instead of 3). What the extra $4 buys is memory (4GB vs 3GB), 50GB more storage, a much higher file ceiling, unlimited databases at a 10GB cap instead of 1GB, and double the I/O. If your store is CPU-bound rather than database- or file-bound, that trade is worth thinking about before you upgrade.

## Is the $3.99 price real?

Yes, with two conditions attached. It is the three-year rate, so the commitment is 36 months paid upfront, not a monthly bill you can walk away from. And the $14.99 is the list price the same page prints next to the 70% badge, which tells you what the plan is priced against when the promotion ends.

That is exactly why the renewal question matters. MilesWeb's own renewal-pricing page, published on its UK domain, describes the standard pattern: promotional pricing applies to the initial term, then the plan renews at standard rates. The WooCommerce plans themselves do not appear in that table, so there is no published renewal figure for Business, Alpha, Beta or Zeta. The India page's "same price at renewal" promise sits on the same page as 72% to 80% discount badges, and those two claims cannot both be literally true.

Two practical moves before you pay:

1. In the cart, look for a renewal line item or a renewal price note, and screenshot it.
2. Keep the 30-day money-back guarantee in mind. It covers the initial purchase, so if the renewal terms you find at checkout do not match what you expected, the refund window is your exit.

👉 [Check the current Business plan price and billing terms](https://milesweb.com/hosting/woocommerce-features?aff=8575)

## Which plan does your store actually need?

For a single WooCommerce store with a few hundred SKUs and tens of orders a day, **Business covers it**. Three CPU cores and 3GB RAM handle a standard WordPress install with a handful of plugins, 200GB NVMe is far more than a catalogue of that size needs, and 700,000 inodes is generous for images and thumbnails. You would be paying for headroom you will not use by moving up.

The upgrade triggers are specific:

- **Concurrent connections (EP).** Business and Alpha both cap at 50. Once you are running campaigns, flash sales or email blasts that push simultaneous shoppers past that, carts start queueing. Beta raises it to 100, Zeta to 150.
- **PHP workers.** The price table does not list them at all. The separate product page quotes 100 PHP workers on its two cheaper tiers and 200 on the top one, but it uses different tier names (Basic, Standard, Advanced) that do not map cleanly onto the price table: its Basic tier is listed with 50 websites and 125 mailboxes, while the price table's Business tier says 100 websites and 100 mailboxes. If your plugin stack depends on worker count, confirm the figure in a pre-sales ticket.
- **Single database size.** Business caps each MySQL database at 1GB. A store with tens of thousands of orders, heavy postmeta and a large product table can approach that. The other three tiers allow 10GB per database, which is the more meaningful limit for a growing shop than the database count.
- **File count.** 700,000 inodes sounds like plenty until a plugin starts generating image thumbnails or backups pile up in the account. Alpha's 3 million is the first real step up.

Multi-store owners get a different calculation. Alpha, Beta and Zeta each allow 400 websites, so if you run three or four small stores, the per-site cost drops sharply even at $7.99.

👉 [See which tier fits your traffic and storage needs](https://milesweb.com/hosting/woocommerce-features?aff=8575)

## Three details the sales page buries

**Backups.** The features table ticks "Free Website Backup" for every plan, and the India product page describes daily automated backups as part of the managed service. The FAQ on the US product page says something different: "We charge extra for the backup service." The UK page offers on-demand backups with one-click restore and does not say whether they cost extra. Ask support in writing whether daily backups are included on the plan you are buying and what restoring costs. A store without a verified backup is one bad plugin update from a very long week.

**Migration.** Free on every plan, and this is not a bare file copy. MilesWeb says its migration team moves the full WordPress installation, including WooCommerce database tables, media files and plugin configuration, claims zero downtime and handles the DNS switch. Moving a live store is the step most owners underestimate, so having it handled is worth real money.

**Trial.** The UK page mentions a 7-day trial on all plans. The US and India pages do not mention a trial at all. If you want to test before committing to three years, ask pre-sales whether the trial applies to your region, and fall back on the 30-day refund if it does not.

## The same product differs by region

MilesWeb runs three storefronts: milesweb.com in US dollars, milesweb.in in rupees and milesweb.co.uk in pounds. The plans are not identical across them.

**India (three-year rates):** Business ₹199/mo (list ₹699), Cloud Startup ₹299/mo (list ₹1,499), Cloud Professional ₹799/mo (list ₹2,999), Cloud Enterprise ₹1,699/mo (list ₹4,999). The ₹299 Cloud Startup tier is the one promoted on the India product page.

**UK:** two tiers, Basic and Standard WooCommerce, with specs that differ from the US equivalents. The entry tier lists **100GB NVMe** where the US entry tier lists 200GB, and the Standard tier claims **400 websites** where the US Standard-equivalent says 100. The UK page also adds dedicated IPs, DDoS protection, PCI compliance assistance, staging and UK data centres.

**US:** the four plans in the tables above, with 200GB on the entry tier and 100 websites.

If you are in India or the UK, check the local site's own plan table rather than converting the US price, since the specs behind the price are not the same. Cross-page comparison is also easy to get wrong because MilesWeb uses four different naming schemes for what is roughly one product line: Business/Alpha/Beta/Zeta on the US price table, Basic/Standard/Advanced on the US product page, Business/Cloud Startup/Cloud Professional/Cloud Enterprise in India, and Basic/Standard WooCommerce in the UK.

## FAQ

### What is the difference between WooCommerce hosting and WordPress hosting?

WordPress hosting is tuned for blogs and brochure sites with general-purpose caching. WooCommerce hosting is configured for transactional load: higher PHP memory limits, database query optimisation, object caching and security layers aimed at checkout, payment gateways and inventory updates. Running WooCommerce on a plain WordPress plan works until order volume and plugin overhead arrive at the same time.

### Can I move my existing store over?

Yes, and migration is free on all four plans. MilesWeb's migration team handles the WordPress files, the WooCommerce database tables, media and plugin settings, and manages the DNS cutover.

### Do I need to pay for an SSL certificate?

No. Unlimited free SSL is listed on every plan, which covers the checkout pages that payment gateways require to be served over HTTPS.

### What happens if the server goes down?

MilesWeb offers a 99.9% uptime guarantee plus a 30-day money-back guarantee on the initial purchase, and support runs 24/7/365.

### Is there a free trial?

A 7-day trial is mentioned on the UK site only. Confirm availability for your region with pre-sales before you sign up for a three-year term.

## How to decide

Single store, modest catalogue, steady but unremarkable traffic: **Business at $3.99/mo**, three-year term, and put the saved money into ads. Several stores or a traffic ceiling around 200,000 monthly visits: **Alpha Cloud or Beta Cloud**, where the 400-website allowance and 10GB database cap do the heavy lifting. A store that genuinely needs 6 cores, 12GB RAM and 150 concurrent connections: **Zeta Cloud**.

Two things to confirm at checkout before your card goes in: the renewal amount that applies after the promotional term, and whether daily backups are included or billed separately. Everything else on this page is published, and most of it is generous for the price.

👉 [Start with the Business plan at $3.99/mo](https://milesweb.com/hosting/woocommerce-features?aff=8575)
