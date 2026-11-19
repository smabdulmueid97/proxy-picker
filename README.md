<div align="center">

# proxy-picker

**Pick the right proxy in 60 seconds: answer 3 quick questions, get a proxy type, a shortlist of providers, and a cost estimate.**

A single file browser tool for learners. No signup. No backend. No tracking. All provider names and prices come from verified 2026 comparisons, and every price says check before buying.

[![License: MIT](https://img.shields.io/github/license/smabdulmueid97/proxy-picker?style=flat-square)](https://github.com/smabdulmueid97/proxy-picker/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/smabdulmueid97/proxy-picker?style=flat-square)](https://github.com/smabdulmueid97/proxy-picker/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/smabdulmueid97/proxy-picker?style=flat-square)](https://github.com/smabdulmueid97/proxy-picker/commits/main)

**[▶ Try it in 10 seconds — live demo](https://smabdulmueid97.github.io/proxy-picker/)**

No signup. No backend. Works from any static host.

</div>

---

## Screenshots

| Mobile | Desktop |
|---|---|
| ![Mobile](screenshot-mobile.png) | ![Desktop](screenshot-desktop.png) |

> Tested at 360 / 768 / 1280 px. No horizontal overflow, no clipped buttons.

## What it does

- 3 quick questions: use case, monthly budget, region
- Recommends one proxy type: residential, datacenter, mobile, or ISP static residential, with a plain reason why it fits
- Shortlists 3 to 5 providers from a verified top 50 list, with a one line reason each
- Cost estimator: pick a provider, enter monthly GB, see the estimate
- Price guide table with verified per GB prices
- Full list of all 50 verified providers, grouped by tier

## Why this exists

I am learning proxies this week. The comparisons I read list providers and prices, but none of them answer the simple question: which one should I start with for my job and my budget. This tool answers that question in 60 seconds, using only prices I could verify in 2026 comparisons, and it flags every price as check before buying because prices change often.

## Quick start

Open the demo link above, or clone and open the file:

```bash
git clone https://github.com/smabdulmueid97/proxy-picker.git
cd proxy-picker
open index.html
```

No build step. No dependencies. The whole app is one file, `index.html`, with all CSS and JS inline.

## Usage

1. Pick a use case: AI data scraping, price monitoring, geo testing, sneaker or ticket buying, or general browsing
2. Pick a monthly budget: under $10, $10 to $50, $50 plus, or per GB matters most
3. Pick a region: global, China, US, or Europe
4. Click Show my pick. You get a proxy type, why it fits, and a shortlist of 3 to 5 providers
5. Use the cost estimator below the result: pick a provider and enter your monthly GB

Example: 100 GB with DataImpulse at $1 per GB is $100. Prices checked Nov 2026, check before buying.

## How it picks

- AI data scraping gets residential, because strict rate limits need IPs that look like real homes
- Price monitoring gets datacenter, because price pages are usually permissive and fast cheap IPs win
- Geo testing gets ISP static residential, because a stable address in one place is what geo testing needs
- Sneaker or ticket buying gets mobile, because carrier IPs carry the highest trust scores
- General browsing gets datacenter, because light work does not need premium IPs
- China answers only list providers with verified China inventory: ProxyEmpire, DataImpulse, Bright Data, Oxylabs, Decodo, Infatica, IPRoyal, Webshare
- Under $10 answers favour the free tier and the cheapest per GB picks

## Prices

All prices come from public 2026 comparisons, checked Nov 2026. Every price on the page says check before buying.

| Provider | Per GB price |
|---|---|
| Evomi | $0.49 per GB |
| LunaProxy | $0.65 per GB |
| DataImpulse | $1 per GB |
| Proxy302 | $1.50 per GB |
| NodeMaven | $2.20 per GB |
| Rayobyte | $3.50 per GB, down to $0.70 per GB at volume |
| ProxyEmpire | $3.50 per GB, down to $1.50 per GB at 1TB |
| Webshare | $3.50 per GB residential, plus a free tier: 10 datacenter proxies and 1 GB a month, forever |
| Infatica | $3.84 per GB in China |
| Decodo | $4 per GB |
| NetNut | $5 per GB |
| Oxylabs | $6 to $8 per GB |
| IPRoyal | $7.35 per GB pay as you go, $1.75 per GB at 10TB volume |
| Bright Data | $8 per GB, promo $4 per GB |
| SOAX | $90 per month, flat rate, not per GB |

Typical ranges: residential $1 to $8 per GB, datacenter $0.50 to $3 per GB, ISP $1.50 to $5 per IP per month, Bright Data mobile $8.40 per GB in one source.

## What a proxy does not fix

Browser fingerprinting and TLS fingerprinting check rendering behavior and handshake signature, not the IP. Behavior matters too: rotation every 2 to 3 requests plus staggered timing reads closer to organic traffic.

## Layout

```text
proxy-picker/
├── index.html                  Single file app, all CSS and JS inline
├── README.md                   This file
├── LICENSE                     MIT
├── screenshot-mobile.png       360 px render
└── screenshot-desktop.png      1280 px render
```

## Related repos

- [freelancer-skills](https://github.com/smabdulmueid97/freelancer-skills)
- [social-media-posting](https://github.com/smabdulmueid97/social-media-posting)
- [long-to-short-video](https://github.com/smabdulmueid97/long-to-short-video)
- [invoice-generator](https://github.com/smabdulmueid97/invoice-generator)
- [ai-crypto-trader](https://github.com/smabdulmueid97/ai-crypto-trader)

## License

MIT — use it, sell with it, no attribution required.
