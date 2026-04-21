# Sourcely — AI Supply Chain Co-pilot for Small Sellers

> **One-liner:** "Your AI co-pilot from TikTok trend to Amazon shelf. Source it. Verify it. Ship it."

A B2C AI tool for small cross-border sellers (US-based) who import from China.
Built to plug into Luke's enterprise supply-chain Second Brain as its
consumer front-end and data flywheel.

---

## 1. Vision & Positioning

### Problem
Small Amazon / TikTok Shop / Shopify sellers face three compounding pains when
importing from China:

1. **What to sell** — hard to spot trends early, hard to validate margins.
2. **Who to buy from** — 80% of "factories" on Alibaba are trading companies,
   scams, or shells. One bad supplier wipes out a quarter of profit.
3. **Will the goods be right** — samples look great, mass production disappoints.
   A $300 third-party inspector is out of reach for small orders.

### Solution
A single AI-native workflow app that walks a seller from a TikTok link all the
way to a shipped, QC-verified order. Every step has an AI copilot.

### Positioning
- **Not** a marketplace (we don't replace 1688 / Alibaba).
- **Not** a freight forwarder (we don't replace Flexport).
- **We are** the decision layer that sits on top — the "Linear for sourcing."

---

## 2. Target User

| Attribute | Detail |
|---|---|
| Revenue range | $10K – $500K / year |
| Team size | 1–3 people |
| Channels | Amazon FBA, TikTok Shop, Shopify, eBay |
| Language | English primary; most don't speak Chinese |
| Current pain | Using spreadsheets + WhatsApp + gut feel |
| Willingness to pay | $29 – $299 / month if it prevents one bad order |

Secondary: dropshippers, TikTok creators with products, newer DTC brands.

---

## 3. The Core Workflow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  DISCOVER    │ ──► │   VERIFY     │ ──► │   INSPECT    │
│              │     │              │     │              │
│ What to sell │     │ Who to buy   │     │  Is it right │
│    (#7)      │     │ from (#1)    │     │     (#4)     │
└──────────────┘     └──────────────┘     └──────────────┘
       │                    │                    │
       └────────────────────┴────────────────────┘
                            │
                      ┌─────▼─────┐
                      │  ORDERS   │
                      │ & WALLET  │
                      └───────────┘
```

Every hour a seller spends in spreadsheets, WhatsApp, and 1688 tabs collapses
into a single linear workflow.

---

## 4. Feature Breakdown

### 4.1 DISCOVER — "What should I sell?"

| Feature | Description | Priority |
|---|---|---|
| **TikTok → 1688 reverse search** | Paste TikTok link, get sourcing options + price on 1688 in 30s | P0 |
| **Unmet-needs miner** | LLM clusters 1–3 star competitor reviews into differentiation angles | P0 |
| **Unit economics calculator** | Live margin projection: 1688 cost + shipping + FBA + fees → Amazon price | P0 |
| **Rising-trend feed** | Personalized daily feed based on niche (pet, beauty, home, etc.) | P1 |
| **Cross-border trend arbitrage** | Products rising in JP/KR/DE that haven't hit US yet | P2 |
| **Patent-expiry radar** | Alerts when design/utility patents on hot products are about to expire | P2 |
| **White-label opportunity finder** | 1688 supply saturation × Amazon demand competition → arbitrage score | P1 |

### 4.2 VERIFY — "Is this supplier safe?"

| Feature | Description | Priority |
|---|---|---|
| **Trust Score (0–100)** | Composite signal: authenticity + financial + legal + reliability | P0 |
| **Ghost Factory detector** | Satellite imagery + utility data + social insurance → real factory vs trading company | P0 |
| **Supplier graph** | Ownership + address + phone deduplication reveals shell-company networks | P0 |
| **Bankruptcy early warning** | Court records + social-ins gaps + power usage drops → 90-day risk | P1 |
| **UFLPA / ESG scanner** | Xinjiang-origin risk + labor compliance defense file | P1 |
| **Communication risk radar** | Browser/WhatsApp plug-in flags red flags in negotiations | P2 |

### 4.3 INSPECT — "Is the product actually right?"

| Feature | Description | Priority |
|---|---|---|
| **AI Inspector mobile app** | Guided photo capture → pass/fail + defect report | P0 |
| **Sample vs mass-production comparator** | Detects color / material / workmanship drift | P0 |
| **Label & compliance scanner** | Prop 65, FDA, country-of-origin, Amazon packaging rules | P0 |
| **Bilingual defect report generator** | One-click CN/EN message to supplier, "firm but professional" tone | P0 |
| **Unboxing QC** | Inbound video at FBA warehouse → auto claim generator | P1 |
| **Live video-call QC overlay** | AI annotates remote WeChat inspections in real time | P2 |

### 4.4 Supporting layers

- **Orders & Wallet** — PO tracking, ETA, payment milestones, escrow-style hold-payment toggle.
- **Negotiation Copilot** — suggested replies, Chinese business-culture cues, MOQ/terms playbook.
- **Analytics** — P&L per SKU, supplier performance over time, predicted cash flow.

---

## 5. Product Design — Key Screens

### 5.1 Landing Page Hero

```
┌─────────────────────────────────────────────────────┐
│  Sourcely                        Login  [Try Free]  │
├─────────────────────────────────────────────────────┤
│                                                     │
│   Turn any TikTok video into a winning product.     │
│   Source it. Verify it. Ship it. In one app.        │
│                                                     │
│        [ Paste a TikTok link →  ]                   │
│                                                     │
│   ▶ 30-sec demo video                               │
│                                                     │
├─────────────────────────────────────────────────────┤
│  Discover     Verify          Inspect               │
│  Find on 1688 Trust Score     Phone-camera QC       │
└─────────────────────────────────────────────────────┘
```

**Magic moment:** paste a TikTok link on the landing page (no signup) →
30 seconds later show a product card with price, margin, and Trust-Scored
suppliers. Signup is gated on "Find suppliers."

### 5.2 Dashboard — "What to do today"

Not an empty SaaS canvas. A feed of:
- Rising products in user's niche
- Active orders and their status
- QC tasks waiting on action
- Quick re-entry to paste new link / describe product

### 5.3 Discover Result Screen

Split view:
- **Left:** the source (TikTok video, Amazon listing, or description)
- **Right:** AI analysis — product ID, market signals, unit economics,
  top customer complaints, differentiation angle, "Find suppliers" CTA.

### 5.4 Supplier Comparison Screen

Ranked list of 3–10 candidate suppliers.
Each card shows Trust Score, price, MOQ, lead time, and a short list of
verified / warning signals.
Bad suppliers aren't hidden — they're shown with red banners explaining why,
so the user learns the patterns.

### 5.5 Mobile QC Flow

- Step-by-step camera guidance ("move 10cm closer")
- AR overlays for alignment
- Live pass/fail feedback
- Final report in English + Chinese, one-click send to supplier
- Escrow integration: hold payment release until issues resolved

---

## 6. Pricing

| Tier | Price | Includes |
|---|---|---|
| Free | $0 | 3 discover searches / mo, 1 QC / mo — enough to complete one full first order |
| Starter | $29 / mo | 50 searches, 10 QC, 5 supplier deep-reports |
| Pro | $99 / mo | Unlimited search, 50 QC, 20 supplier reports, Negotiation Copilot |
| Scale | $299 / mo | Team seats, API access, priority AI inspector, dedicated support |

**Key principle:** Free tier must let a new seller finish a real first order.
That's what generates word-of-mouth.

Secondary revenue:
- % take on sourcing orders placed through Sourcely (optional, future)
- Affiliate with freight forwarders / inspection labs / compliance testing
- Data licensing to Luke's enterprise Second Brain

---

## 7. Integration with Luke's Second Brain

```
   ┌─────────────────────────┐       ┌───────────────────────────┐
   │  Sourcely (B2C / SMB)   │       │ Luke's Second Brain (B2B) │
   │                         │       │                           │
   │  Consumer front-end     │◄─────►│  Enterprise decision      │
   │  Conversational UI      │       │  support, structured data │
   │  Per-order workflow     │       │  Multi-SKU portfolio view │
   └─────────────┬───────────┘       └──────────────┬────────────┘
                 │                                  │
                 └──────────┬───────────────────────┘
                            ▼
                  ┌────────────────────┐
                  │ Shared data layer  │
                  │ • Suppliers graph  │
                  │ • Product catalog  │
                  │ • QC defect corpus │
                  │ • Price history    │
                  └────────────────────┘
```

### Why this works
- Sourcely generates **ground-truth signal**: 10,000 small sellers' real
  sourcing behavior becomes a leading indicator for enterprise demand planning.
- Luke's enterprise data gives Sourcely users **benchmark quality**: large-order
  price benchmarks, verified-supplier lists.
- One backend, two front doors — different UX, shared moat.

### Data the shared layer produces over time
- Which suppliers actually fulfill on time (from real orders)
- Which products convert from trend to sustained demand
- Which defect patterns recur per category
- Real cost-of-goods distributions by SKU type

That corpus is the moat. Neither Alibaba nor Flexport has it at the SMB level.

---

## 8. Tech Stack (Proposed)

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js + Tailwind + shadcn/ui | Fast to ship, AI-friendly |
| Mobile (QC) | React Native or Expo | Single codebase, camera APIs |
| Backend | Python FastAPI + Postgres | ML-friendly, fast iteration |
| Vector DB | pgvector or Pinecone | Product / image embeddings |
| LLM | Claude Sonnet 4.6 for most flows, Opus for deep analysis, Haiku for cheap bulk tasks | Cost-tiered, prompt caching ready |
| CV pipeline | OpenCV + Claude vision + a per-category defect model | Start LLM-only, specialize later |
| Web scraping | Playwright + proxy pool (residential China IPs) | 1688 / TikTok / 企查查 coverage |
| Satellite | Sentinel Hub / Planet Labs API | Ghost-factory detection |
| Business-data | 企查查 / 天眼查 paid APIs | Ownership graph, court records |
| Payments | Stripe + optional escrow partner | US seller side |

---

## 9. MVP Roadmap (12-week shape)

### Weeks 1–4 — Prove the magic moment
- Landing page with real TikTok → 1688 demo (one niche only, e.g. pet supplies)
- Manual supplier curation behind the scenes, AI-generated Trust Score copy on top
- Goal: 50 sellers paste a link and say "holy shit"

### Weeks 5–8 — Close the loop for one user
- Ship Discover + Verify end-to-end
- Waitlist → invite 20 sellers to actually source one product
- Track: how many complete a real order

### Weeks 9–12 — Add QC, open Starter tier
- Mobile AI Inspector app (web + phone camera is fine for v1)
- Paid plan live
- Goal: 100 paying sellers, $5K MRR

### Post-MVP
- Expand niche coverage
- Supplier graph + ghost-factory detection productized
- API for Luke's Second Brain

---

## 10. Go-to-Market

### Channels (ordered by expected CAC/LTV ratio)
1. **Reddit** — r/FulfillmentByAmazon, r/AmazonSeller, r/dropship. Write genuinely useful posts, not ads.
2. **TikTok / YouTube** — "I found this product on TikTok, here's how I sourced it in 30 seconds." Build in public.
3. **Seller communities on Discord / Slack / WeChat** — sponsor the right ones.
4. **Influencer partnerships** — established Amazon / TikTok Shop YouTubers get free Pro, push affiliate.
5. **SEO** — "how to verify 1688 supplier," "is XYZ factory legit," long-tail queries.

### Activation metric
Magic moment = paste → see Trust-Scored suppliers within 60 seconds. Optimize everything to that.

---

## 11. Moats

| Moat | How it builds |
|---|---|
| **Supplier Trust dataset** | Every user interaction adds signal; cold-start solved via public records |
| **Defect corpus per category** | Every QC session improves the next one; categorical lock-in |
| **Workflow lock-in** | Once a seller has 20 POs / 50 suppliers / 100 QC reports in Sourcely, switching cost is real |
| **Data flywheel with Luke** | Enterprise data validates SMB signal and vice versa — neither side alone can replicate |
| **Bilingual UX** | Rare combination: Chinese sourcing fluency + English seller UX |

---

## 12. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| 1688 / Alibaba API access fragility | Multi-source scraping + proxy rotation; partner for legit access over time |
| China data sources (企查查, satellite) costs | Cache aggressively; only deep-verify on user request |
| LLM-generated Trust Scores look authoritative but wrong | Always show the underlying signals; let user override; start with narrow niches |
| Tariff / policy whiplash (Trump II) | Policy changes are a feature, not a bug — be the first to reflect them |
| Direct competition from Alibaba itself | They won't cannibalize supplier trust; we're the buyer's advocate, they can't be |

---

## 13. Open Questions

1. Start with one vertical (pet? beauty? home?) or horizontal from day one?
2. Is the mobile QC app v1 really a mobile app, or just a responsive web flow?
3. Do we build our own supplier graph or license 企查查 data on top?
4. How early do we expose the API to Luke's Second Brain — week 12 or month 6?
5. Should the free tier gate QC (it's expensive) or gate supplier reports (cold-start hurts)?

---

## 14. Next Steps

- [ ] Validate with 5 Amazon sellers (30-min interviews): is the "paste TikTok link" moment as magical as we think?
- [ ] Lock in one starting niche based on those calls
- [ ] Build the landing page + magic moment (manual back-end) in 2 weeks
- [ ] Commit to one design tool and ship an interactive prototype before any real code

---

*Document version: v0.1 · 2026-04-21*
