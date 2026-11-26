# Residential IP Check: five lookups, one blind spot, and how to test a whole proxy pool before you pay

No single lookup proves an address is residential. What the lookups give you is evidence around the address: who announces it, what type of network the operator says it runs, what name the operator gave it, and whether it falls inside a cloud provider's published ranges. The ASN owner answers that question for about 99% of addresses. Reverse DNS answers it for roughly four in ten.

That distinction matters when you are running a residential IP check on a proxy you already bought, or on a VPS you are about to buy. Registry data describes what the address looks like. It says nothing about how the address is used, and the gap between those two things is exactly where most "residential" products sit.

> **Quick pick:** if you need one static US residential exit for account work, small scraping jobs or checking geo-restricted pages, look at **Residential-STARTER at $25/month or $260/year**: 2 vCPU, 2 GB RAM, 40 GB NVMe, 5 TB traffic. Ports 80 and 443 stay closed on every residential plan, so it cannot host a public site. 👉 [See the STARTER price and current stock](https://sixtynet.net/aff.php?aff=39)

## What a residential IP check can and cannot answer

A residential IP is a public address that a home broadband provider assigns to a subscriber. No public record states for certain that a given address serves a household, so every check reads data about the address instead of looking at the device behind it.

One proxy vendor ran five of those checks against 791 unique IPv4 addresses taken from the first 1,000 rows of its own free proxy list, on 11 October 2026 between 06:45 and 06:47 UTC. How often each check returned something usable:

| Check | What it actually reads | Answered |
| --- | --- | --- |
| ASN owner | routing registries | 783 / 791 (99%) |
| PeeringDB network type | the operator's own entry | 558 / 791 (71%) |
| Reverse DNS (PTR) | the name the operator set | 482 had no name at all (61%); 90 carried a readable word |
| Cloud published ranges | AWS, Google and Oracle JSON | 25 / 791 (3%) |
| RDAP registration | the RIR's record | not run on this sample |

Read those numbers as coverage, not accuracy. The sample came from one vendor's proxy list on one morning. It mixes servers and home lines, it is not a random slice of the internet, only three clouds were tested, and PeeringDB types are filled in by the network operators themselves. The vendor also sells residential proxies, which is worth knowing before you treat its methodology as neutral.

## SixtyNet's residential plans, and what they are not

SixtyNet sells residential addresses as VPS plans, one static exit per machine, filed under an "AT&T Mobility Residential" category. That is a different product from a rotating proxy pool, and the difference decides whether the rest of this article is relevant to you.

| Plan | vCPU / RAM | NVMe | Traffic | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Residential-STARTER | 2 / 2 GB | 40 GB | 5 TB | $25.00/mo | [Order STARTER](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 / 4 GB | 80 GB | 10 TB | $45.00/mo | [Order MICRO](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 / 8 GB | 160 GB | 20 TB | $85.00/mo | [Order MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 / 16 GB | 320 GB | 40 TB | $165.00/mo | [Order LARGE](https://sixtynet.net/aff.php?aff=39) |

All four carry the same notice: **ports 80 and 443 are closed for IP risk-control reasons.** The network port scales with the plan (2G, 4G, 10G, 10G), and the larger two tiers get 25,000 IOPS storage instead of 12,500. Only the first three tiers were shown with annual pricing: **STARTER $260/year against a $300 list price, MICRO $460 against $540, LARGE $1,660 against $1,980.**

The rest of the catalogue, for context, since a residential plan is often the wrong buy for the job:

| Plan | Specs | Traffic / data | Price | Order |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 vCPU / 2 GB / 40 GB | 5 TB | $200/yr (list $240) | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 vCPU / 8 GB / 160 GB | 20 TB | $800/yr (list $960) | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 vCPU / 16 GB / 320 GB | 40 TB | $1,600/yr (list $1,920) | [Order LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-500G | 4 vCPU / 4 GB / 500 GB RAID 10 | 10 TB | $400/yr | [Order LAX-Storage-500G](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-1TB | 8 vCPU / 8 GB / 1 TB RAID 10 | 15 TB | $700/yr | [Order LAX-Storage-1TB](https://sixtynet.net/aff.php?aff=39) |
| Mobile-STARTER | 2 vCPU / 2 GB / 40 GB | 50 GB high-speed | $50/yr | [Order Mobile-STARTER](https://sixtynet.net/aff.php?aff=39) |
| Mobile-MICRO | 4 vCPU / 4 GB / 80 GB | 50 GB high-speed | $100/yr | [Order Mobile-MICRO](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | AS9929, 100M port, 95th-percentile billing | not metered the same way | $2,500/yr (list $3,000) | [Order China Unicom-Premium](https://sixtynet.net/aff.php?aff=39) |

The VPS hosting page also lists two China-optimised residential tiers on AS9929 routing with the same 2-core and 4-core specifications. Their terms state that **refunds are issued as site balance** rather than back to the original payment method, so read that line before choosing between the two residential families.

## The five checks, in the order that saves you time

**1. Read the organisation behind the ASN.** Every public address belongs to an autonomous system. RFC 1930 defines one as "a connected group of one or more IP prefixes run by one or more network operators which has a SINGLE and CLEARLY DEFINED routing policy". The number is the ASN, and the lookup shows who runs it. Ask about 8.8.8.8 and you get `{"asn":15169,"asn_org":"Google LLC","is_datacenter":true}`. The organisation is Google, not a household ISP.

The practical version: set the proxy in your browser, open any "what is my IP" page to get the exit address, then look that address up. A line like `AS7922 Comcast Cable` means a consumer ISP. A hosting company or cloud name means a server.

**2. Check the network type in PeeringDB.** PeeringDB calls itself "a freely available, user-maintained, database of networks". Operators fill in their own entry, and one field is the network type, with ten possible values including Cable/DSL/ISP, Content and NSP. Comcast labels itself Cable/DSL/ISP. Google labels itself Content. The API answers a direct question: `curl "https://www.peeringdb.com/api/net?asn=15169"`. In the 791-address sample, 127 networks were not in the database at all and 106 had no type set, which is why this check answered only 71% of the time.

**3. Look up the reverse DNS name.** The PTR record is the name the operator gave the address, and RFC 1912 expects one: "For every IP address, there should be a matching PTR record in the in-addr.arpa domain." `dig -x 8.8.8.8 +short` returns `dns.google`; on Windows, `nslookup 8.8.8.8`. In the sample, 61% of addresses had no name whatsoever.

When a name does exist, certain words carry weight. Home words like pool, dsl, dynamic, fiber and broadband appeared on 25 ISP-typed networks against 1 content network. Server words like server, hosted, vps, cloud and compute appeared on 0 ISP networks against 25 content networks. Words like static (12 vs 14), host (9 vs 5) and ip (24 vs 9) showed up on both sides and tell you nothing. Words of one kind matched the network's own type in 50 of 51 cases, but only about one address in nine carried a readable word at all.

**4. Match against published cloud ranges.** AWS states it plainly: "AWS publishes its current IP address ranges in JSON format. With this information, you can identify traffic from AWS." Google Cloud and Oracle publish equivalent lists. Pick the right file, because Google keeps two: `goog.json` for Google-owned addresses and `cloud.json` for ranges handed to Google Cloud customers. 8.8.8.8 sits inside 8.8.8.0/24 in `goog.json` and not in `cloud.json`.

A match here is decisive. A non-match proves nothing, since plenty of hosting companies publish no list. Only 3% of the sample matched (Oracle 13, AWS 6, Google 6).

**5. Read the registration record through RDAP.** The RIRs record who holds each block, and RDAP returns it as "JSON data structures representing registration information maintained by Regional Internet Registries". For a North American address, `curl https://rdap.arin.net/registry/ip/8.8.8.8` names the block 8.8.8.0 to 8.8.8.255 as a direct allocation to Google LLC.

Use at least three of these together. Treat any single label, from any checker, as a first guess.

## The blind spot: ISP proxies and "static residential"

An ISP proxy, in the words of one glossary definition, is an address "registered to a consumer internet provider" running "on hardware in a data centre". Every check above reads the address, not the device, so every check can be satisfied by a machine sitting in a rack.

The blunter version from a residential IP check service: "Most products sold as 'static residential' or 'ISP proxies' are servers hosted in data centres on ranges registered to a carrier: the registration looks residential while the actual use is a datacenter."

A carrier IP is not automatically a residential IP either. Large carriers run data centres, cloud hosting, business lines and backbone networks, and those services use addresses registered under the same carrier name. A verdict gets marked disputed when the registration and the observed use point in different directions.

This is the part SixtyNet's own product notice tells you. Closing ports 80 and 443 on a residential plan is what an operator does when it wants the exit used for browsing and app traffic rather than for hosting, and that constraint is worth planning around before you pay. 👉 [Compare all residential tiers and annual pricing](https://sixtynet.net/aff.php?aff=39)

## Residential IP vs residential proxy: the flag that changes the verdict

Residential IP is the type of address. Residential proxy is a use: a provider resells the exit of a real home line to its customers. The same address can be both, and platforms react differently to each case.

- Residential IP, no residential-proxy hit: an ordinary home broadband exit, the combination platforms trust most.
- Residential IP with a residential-proxy hit: a home line being used to sell proxy traffic, treated as a proxy exit.
- Datacenter IP: the exit sits in a machine room, with extra verification likely at sign-up, login and payment.
- A flag that returns nothing is not a clean bill of health. One real lookup on 119.12.181.12 reported datacenter, ASN type IDC, HostRoyale Technologies, and a residential proxy flag reading "No data (source returned nothing this time)".

On the detection side, tools return a residential-proxy flag alongside proxy, VPN, Tor and hosting flags. The recommended response is **flag rather than block**: show a captcha, add SMS or email verification at sign-up and checkout, watch the session. Hard blocks get reserved for Tor exits and open proxies, because the same router still serves a real household with several devices behind it. Detection is also time-sensitive. Residential proxy networks rotate addresses constantly, so a flag means the address was recently seen in such a network, not that it is one today.

Mobile IPs sit in their own category. 4G and 5G exits are shared by hundreds or thousands of users, platforms trust them about as much as residential addresses, and one abusive user can get everyone on that exit blocked.

## How to test a whole pool instead of one address

One address proves very little. Rotate 30 to 50 exits and record the ASN each time. As one practitioner put it: "In my runs a real pool spreads over many ISPs, while a fake one sits on a few hosting networks."

He also refuses to lean on any single service's usage-type field, because those labels disagree with each other often enough that the raw ASN is the steadier signal. The network name behind an address does not change when you switch checkers.

The counterargument in the same thread is fair: ASN is a good first pass and a poor only signal, since ISP-allocated ranges and carrier networks produce legitimate edge cases where "consumer ISP equals residential" stops being straightforward. Some IP-intelligence lookups will also tell you directly whether an address sits in a datacenter-registered subnet, which is faster than assembling the evidence yourself.

## What SixtyNet's residential plans cost over two years

Monthly billing on Residential-STARTER runs $300 a year. The annual price is $260, so year one saves $40, year two saves another $40 if the annual rate holds. MICRO saves $80 a year at $460 against $540. LARGE saves $320 at $1,660 against $1,980.

SixtyNet does not post a separate renewal rate on these plan pages, so budget the annual figure as a recurring cost rather than a first-year discount, and confirm with support before you commit to anything longer than a year.

Four other things to know before checkout:

- **The money-back window is reported at three days**, not the 30 days most hosts offer. A third-party overview of SixtyNet flags this explicitly, and the China-optimised residential variants refund to site balance instead of the payment method.
- **Card payments are reportedly suspended** for fraud-prevention reasons. Check which methods the checkout actually offers before you plan around a card.
- **Los Angeles is the only listed location.** If you need European or Asian infrastructure, this is not the product yet.
- **Stock is thin.** The configurator showed 0 available on all four residential tiers when checked, which is normal for per-line residential provisioning but means you should confirm availability before paying.

Who should skip it: anyone who needs a rotating pool across many countries, anyone who needs to serve a website on 443, and anyone whose job depends on keeping dozens of accounts separate on a single exit. The residential plans here are one static address per machine, aimed at personal-scale work. A community carpool listing for the same product line pitches it for AI tools, account upkeep and streaming, and asks buyers not to run account matrices on it.

For public-facing work, the LAX DDoS-protected plans start at $200/year and keep standard ports open. 👉 [Check the LAX-STARTER plan instead](https://sixtynet.net/aff.php?aff=39)

## FAQ

**Can an IP be residential and still run on a server?**
Yes. That is the definition of an ISP proxy: an address registered to a consumer ISP, on hardware in a data centre. None of the five checks can see the difference, because all of them read the address rather than the device behind it.

**Does an empty residential-proxy flag mean the IP is safe?**
No. A flag field can come back with nothing at all because the source had no data at that moment, which is not the same as a clean result. Residential proxy pools and compromised home devices both leave risk records on residential addresses, so run an IP risk check alongside the type check.

**How many exits should I test before trusting a pool?**
Thirty to fifty rotated exits is the range one practitioner uses. Below about twenty you can miss a pool that is mostly fine with a slice of hosting addresses mixed in.

**Is a mobile data IP residential?**
It is tracked as a separate category, mobile network IP. Platforms generally trust it the way they trust residential addresses, with the caveat that the exit is shared and one user's abuse affects everyone else on it.

**How do I check my own home IP instead?**
That is a different question, about compromise rather than type. GreyNoise's IP Check reports whether your address has been observed scanning the internet as part of a botnet or residential proxy network. A result showing your IP in its database is not proof of compromise, since VPNs, corporate networks and cloud providers land there too. If Safari with Private Relay shows "Possible Spoofed Traffic Detected", re-check in Chrome or Firefox before worrying.

## Before you order

Match the plan to the job, not to the spec sheet:

- One static US residential exit for account work, app testing or geo checks: **Residential-STARTER at $25/month, or $260/year if you know you will keep it twelve months**.
- Several people or heavier concurrent browsing on the same exit: MICRO at $45/month, for the extra RAM and traffic rather than the extra cores.
- Anything that needs ports 80 and 443: none of the residential plans. Take LAX-STARTER at $200/year.
- A pool of rotating addresses across many countries: none of these products. A static VPS per machine is the wrong shape.

Two things to confirm at checkout, given what is published: whether the three-day refund window still applies to the tier you pick, and which payment methods are live. Then run the checks above on the exit you receive, starting with the ASN owner, and keep the result. It is the only way to know what you actually bought.

👉 [Start with the Residential-STARTER plan page](https://sixtynet.net/aff.php?aff=39)
