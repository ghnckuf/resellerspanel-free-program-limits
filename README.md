# ResellersPanel Reviews: Is the Free Program Really Free, What Do the cPanel Plans Cost, and Who Should Avoid It? (Full Plan Comparison and the Limits Users Report)

ResellersPanel sells white-label hosting reselling with no money up front: you open a store under your own brand, and the company earns from the margin on what your customers buy. Trustpilot has it at **3.4/5 from 108 reviews** (October 2026), and the complaints that repeat are specific: "unlimited" plans meeting inode, per-account and CPU caps, and accounts closed on suspicion of fraud. Below is what the two programs actually are, where the free one makes its money, the limits that surface after you migrate, and the cases where you should pick a different host.

> **Most readers should start on the Free Reseller Program.** There's no monthly fee and nothing paid for resources up front, and ResellersPanel handles your customers' billing and support. If your clients expect cPanel and you'll do support yourself, price out the cPanel Reseller Program instead. 👉 [Open a free ResellersPanel store](https://www.resellerspanel.com/?a=247586)

## The two programs are different products, not tiers of one plan

ResellersPanel's own comparison makes the split plain, and it's the part most reviews blur together. The free program runs on Hepsia, the company's in-house control panel. It cannot create individual cPanel accounts, and ResellersPanel bills and supports your customers on your behalf. The cPanel program gives you cPanel and WHM, you create accounts and divide resources yourself, and you take over billing and support.

| Program | What you get | Billing & customer support | Fee | Start |
| --- | --- | --- | --- | --- |
| **Free Reseller Program** | Hepsia-based store; up to 4 stores under different names from one panel; resell shared, VPS, semi-dedicated, dedicated and domains; **no individual cPanel accounts** | ResellersPanel handles both | None | [Set up a free store](https://www.resellerspanel.com/?a=247586) |
| **cPanel Reseller Program** | cPanel + WHM; you create cPanel accounts and packages and divide the resources you bought | You handle both | Monthly, priced per tier | [See the cPanel reseller tiers](https://resellerspanel.com/cpanel-reseller?a=247586) |
| **Cloud hosting** | Standard cloud plans sold alongside the reseller programs | ResellersPanel | From $2.75/mo per a 2026 review roundup | [Check current cloud pricing](https://www.resellerspanel.com/?a=247586) |
| **Dedicated servers** | Single-tenant hardware, leasable at wholesale | You | 20% off per the same 2026 roundup | [View server options](https://www.resellerspanel.com/?a=247586) |

On the cPanel program's price: it charges a monthly fee that scales with the tier, and the per-tier numbers appear at checkout. I'm deliberately not quoting a dollar figure. The one third-party plan table I could verify lists an entry "cPanel Nano" tier in Malaysian ringgit, on a page whose stated dates contradict each other, and converting that into USD would be invention rather than reporting.

## Where the money comes from when nothing is charged up front

The platform earns when your customers buy. A reseller who had run a store on and off since 2011 put it bluntly on WebHostingTalk: "They are not taking money upfront but they are getting money when reseller make sales, so This is NOT Free." That's the mechanism, and it's standard for this model. Your cost is the spread between the wholesale price ResellersPanel charges and the retail price you set.

The same 2017 first-hand post documented the operational side, and these are 2017 figures you should re-verify rather than budget from: up to four stores from one panel, commissions paid **monthly** by PayPal, check or bank transfer, a **$500 minimum for bank withdrawals**, domain transfers around **$10**, private nameservers from **$20/year**, and shared hosting sold on annual billing only.

When the free route costs you more than a paid plan: the free program can't create cPanel accounts at all, so any client who specifically asks for cPanel forces you onto the paid program. You also give up control of the order page and the customer relationship, which a 2017 reviewer flagged as a hard limit ("I can't redesign... API is Limited"). And the same reviewer called the order page "Looks 1999 Design." I found no later confirmation that either changed.

## The limits that show up after you migrate

Every complaint in this section comes from customers, not from an official limits page. That's the point: three independent accounts describe the same gap between "unlimited" on the sales page and caps applied in practice.

| Limit | Reported value | Source |
| --- | --- | --- |
| File count (inodes) | Capped; not stated on the sales page, described as vaguely covered in the terms | Trustpilot, Feb 2026 |
| Storage per cPanel account | 50 GB | Trustpilot, Nov 2025 |
| Memory per cPanel account | 2 GB (2,097,152 kB ceiling) | Trustpilot, resource logs from a Nano cPanel account |
| CPU per cPanel account | Not disclosed | Same review |
| Live chat hours | 9am–5pm GMT | Third-party review, 2026 |

The February 2026 reviewer said the site advertises unlimited service with the only stated restriction being the number of cPanel accounts, then found inode limits after signing up and was pointed to the terms when they complained. The November 2025 reviewer, writing in Spanish and English, was told after migrating that each account was capped at 50 GB, with cancellation threatened, while the site said the provider does not limit disk space or traffic.

Context that matters for judging the numbers: **2 GB of RAM per cPanel account is an ordinary default**, not a scandal. Stablepoint, for example, publishes 2 GB RAM, 2 vCPU and 30 entry processes per cPanel on its standard reseller tiers as of September 2026. What separates a host from a surprise is whether the number is published before you buy. Here, it isn't.

A Trustpilot reviewer running a Nano cPanel account on an AMD EPYC 16-core host posted logs showing repeated memory exhaustion under normal load, and noted the CPU allocation was never disclosed. If you plan to host dynamic sites or anything with traffic peaks, that combination of unmetered storage and hidden compute ceilings is the real constraint, not disk space.

Support has a similar gap between the promise and the schedule. The cPanel reseller page advertises 24/7/365 reseller support with a reply "within one hour at the latest," while a 2026 third-party review notes live chat only runs 9am–5pm GMT. Plan on tickets outside business hours. The same official page states 99.9% server and network uptime across its US and UK data centers; I found no published credit-backed SLA behind that figure.

## Suspensions, fraud flags and getting a domain back out

Three documented cases are worth knowing before you point client sites at this platform.

**Verification doesn't end the risk.** A PissedConsumer reviewer in June 2025 completed phone verification, submitted photo ID, opened the account, added funds and made a first sale. The client site was deleted and the account closed, with support citing fraud detection. Loss reported: $30.

**Domains can go with the account.** A Trustpilot reviewer says an account was suspended mid-conversation with support over an apparent fraud flag, taking the purchased cPanel and the domain with it. Another long-term customer reported a price increase paired with a quiet service downgrade, then an account suspension with data from more than ten websites held.

**Transfer codes can be withheld.** A customer of seven years asked for an EPP authorisation code for a domain whose owner's original email was dead. Every other registrar he'd used supplies the code in the owner's control panel. ResellersPanel first cited ICANN requirements, then acknowledged it was internal policy, and still declined. He moved.

Practical protections: register client domains in your own registrar account or in the client's name with a working admin address, keep off-platform backups, and test with one small sale before migrating a live business.

## The 2026 change that should affect your timing

ResellersPanel's own blog (16 October 2026) explains the economics pushing its roadmap: cPanel switched from per-server to per-account licensing and has raised prices almost every year since, to the point where the company says it now spends as much or more on cPanel licences as on running servers. It is building **Hepsia Reseller**, a reseller platform on its own Hepsia panel, to bring the cost per account down and let resellers create more accounts. No release date is given.

If you sign up now, that has two consequences. On the cPanel program, ask where your tier lands after the migration and whether the monthly fee changes. On the free/Hepsia side, the roadmap points to a cheaper reseller product running on the panel you'd already be using, which makes starting there the lower-risk move. 👉 [Compare the two programs directly](https://resellerspanel.com/cpanel-reseller?a=247586)

## What the ratings actually say, sample sizes included

| Platform | Score | Reviews | Note |
| --- | --- | --- | --- |
| Trustpilot | 3.4/5 | 108 | October 2026 |
| HostAdvice | 3.8/5 | 11 | small sample, page dates unreliable |
| whtop | 3.6/10 | 21 | different scale, not comparable to /5 |

Traffic is modest: roughly 56K monthly visits per SimilarWeb (October 2026). The company markets itself as 23 years old, and whtop has listed it since 2006. No single score here is decisive at these sample sizes, but the text of the reviews is consistent. Praise clusters around ticket speed ("support response is always less than 10 minutes," "issue resolved" on the next reply) and commissions paid on time across ten-year relationships. Complaints cluster around discovering limits after payment and around account actions taken during disputes, including replies that customers described as insulting.

## Who should sign up, and who shouldn't

**Sign up if** you want a white-label store with zero upfront cost, you'd rather not run WHM, invoicing and front-line support, and you're selling shared, VPS or dedicated capacity to a small client base you can support yourself.

**Don't sign up if** you need a contractual uptime SLA with service credits, root-level control, or a host that publishes its inode and CPU limits on the plan page. Skip it too if you're hosting CPU- or memory-heavy dynamic sites, or if unrestricted domain transfers matter to your business, since the EPP case above shows how that can end.

## Before you order

Match the program to your situation rather than to the price list:

- **Testing the reseller model with no clients yet** → Free Reseller Program, no monthly fee, ResellersPanel handles billing and support. 👉 [Start with the free store](https://www.resellerspanel.com/?a=247586)
- **You already have cPanel clients and will support them yourself** → cPanel Reseller Program, but get the per-tier price and the post-Hepsia-migration pricing in writing first.
- **You're hosting heavy or resource-hungry sites** → neither program; go to a VPS or dedicated server with published CPU and RAM allocations.

Two things to confirm before you migrate anything: the exact inode and per-account storage caps for your tier, in writing, and whether your clients' domains can sit in their own names with a live admin email. Get those two answers and the rest of this platform behaves the way it's advertised. 👉 [Check the current ResellersPanel plans and pricing](https://www.resellerspanel.com/?a=247586)
