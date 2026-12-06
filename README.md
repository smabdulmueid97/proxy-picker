![proxy-picker — pick the right proxy in 60 seconds](assets/banner.webp)

**🚀 Try the live demo — https://smabdulmueid97.github.io/proxy-picker/**

![Live](https://img.shields.io/badge/Live-GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) ![License: MIT](https://img.shields.io/github/license/smabdulmueid97/proxy-picker?style=flat-square) ![Stars](https://img.shields.io/github/stars/smabdulmueid97/proxy-picker?style=flat-square)

# proxy-picker

**Pick the right proxy in 60 seconds: answer 3 quick questions, get a proxy type, a shortlist of providers, and a cost estimate.**

A single file browser tool for learners. No signup. No backend. No tracking. All provider names and prices come from verified 2026 comparisons, and every price says check before buying.

🔗 **Live: https://smabdulmueid97.github.io/proxy-picker/**

Install • Use it • How it picks • Prices • Rules • Layout

---

```mermaid
flowchart LR
    A[3 questions<br/>job + budget + region] --> B[Proxy type<br/>residential / datacenter / mobile / ISP]
    B --> C[Shortlist<br/>3-5 providers]
    C --> D[Cost estimate<br/>provider + GB]
```

## 🚀 Install (30 seconds)

```
git clone https://github.com/smabdulmueid97/proxy-picker.git
cd proxy-picker
open index.html
```

No build step. No dependencies. The whole app is one file, `index.html`, with all CSS and JS inline.

## 💬 Use it

1. Pick a use case: AI data scraping, price monitoring, geo testing, sneaker or ticket buying, or general browsing
2. Pick a monthly budget: under $10, $10 to $50, $50 plus, or per GB matters most
3. Pick a region: global, China, US, or Europe
4. Click Show my pick. You get a proxy type, why it fits, and a shortlist of 3 to 5 providers
5. Use the cost estimator below the result: pick a provider and enter your monthly GB

Example: 100 GB with DataImpulse at $1 per GB is $100. Prices checked Nov 2026, check before buying.

## 🧭 How it picks

- AI data scraping gets residential, because strict rate limits need IPs that look like real homes
- Price monitoring gets datacenter, because price pages are usually permissive and fast cheap IPs win
- Geo testing gets ISP static residential, because a stable address in one place is what geo testing needs
- Sneaker or ticket buying gets mobile, because carrier IPs carry the highest trust scores
- General browsing gets datacenter, because light work does not need premium IPs
- China answers only list providers with verified China inventory: ProxyEmpire, DataImpulse, Bright Data, Oxylabs, Decodo, Infatica, IPRoyal, Webshare
- Under $10 answers favour the free tier and the cheapest per GB picks

## 💰 Prices — checked Nov 2026, check before buying

| Provider | Per GB price |
| --- | --- |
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

## 🛑 Rules

- Every price says check before buying — prices change often.
- No invented prices: every figure comes from public 2026 comparisons.
- What a proxy does not fix: browser fingerprinting and TLS fingerprinting check rendering behavior and handshake signature, not the IP. Behavior matters too: rotation every 2 to 3 requests plus staggered timing reads closer to organic traffic.

## Screenshots

| Mobile | Desktop |
| --- | --- |
| ![Mobile](screenshot-mobile.png) | ![Desktop](screenshot-desktop.png) |

> Tested at 360 / 768 / 1280 px. No horizontal overflow, no clipped buttons.

## 🗂️ Layout

```
proxy-picker/
├── index.html                  Single file app, all CSS and JS inline
├── providers.md                The 50 verified providers
├── assets/banner.webp          README banner
├── README.md                   This file
├── LICENSE                     MIT
├── screenshot-mobile.png       360 px render
└── screenshot-desktop.png      1280 px render
```

## License

MIT — use it, sell with it, no attribution required.
