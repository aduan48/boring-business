# Deep dive: AI order entry for small New England distributors

*Founder memo, Dec 2026. Short version: **the generic idea is crowded, and I shouldn't build a horizontal "AI order entry" product.** There are two narrow wedges where I have a real edge. Validate those before writing code.*

---

## 1. The problem

A distributor's customer service reps (CSRs) receive purchase orders by email, PDF, fax, phone and text, then type each line into the ERP (the order and inventory system).

| Metric | Figure | Source quality |
|---|---|---|
| Share of wholesale orders that arrive unstructured (email/PDF/text) | 30%+ | Vendor (Moblico) |
| Share of a CSR's time spent on manual order handling | 20–40% | Vendor (Conexiom) |
| Cost per manually processed order | **$8.30 median**, $2.70 top quartile | Hackett Group (2017) |
| Manual entry error rate | **1–3%** of orders (APQC). Vendors claim 3–9% of lines | APQC is solid, vendor figures inflated |
| Minutes per manual order | ~6–11 | Vendors |
| Distributors using AI at all / seeing a positive impact | 29% / ~10% | Industrial Distribution survey, 2025 |

**What it's worth to a small distributor:** 40 orders/day × 250 days × ~$8 ≈ **$80K/yr** in order-desk cost, plus errors (wrong part shipped, a credit, freight both ways, an annoyed customer). Saving half of it justifies **$500–1,500/month**.

---

## 2. Competitor map (it's crowded)

### Funded, AI-native, targeting distributors
| Company | What | Funding | Customers / segment |
|---|---|---|---|
| **Canals** (Miami) | Order entry → quoting → payables | **$35M Series A** (Base10), May 2026 | 100+ distributors (Dakota Supply, Kendall Group, Locke Supply). 8M+ orders processed |
| **Modern Industrials** (NYC) | RFQ/PO reading, catalog match, pricing; rep reviews drafts | $6M seed (Glasswing, TMV, a16z speedrun), Nov 2026 | Industrial and building-materials distributors |
| **Splink** (NYC) | Purchasing, supplier invoices, rebate recovery | $3.5M, Nov 2026 | Distributors (supplier side) |
| **Didero** | Supplier comms, order tracking, exceptions | $30M, Feb 2026 | Procurement side |
| **Plato** (Berlin) | AI for wholesale | $14.5M seed, Feb 2026 | EU wholesale |
| **Pepper** | Ordering platform + AI order agent | Series C | **Independent food distributors** |
| **Burnt** (Ozai agent) | Food order entry | $3.8M seed, 2025 | Food distributors |
| **Anchr** | AI operating system for food distributors | $5.8M seed, Mar 2026 | Food distributors |
| **WizCommerce** | AI CRM + order entry from email/PDF/voice | n/a | 500+ wholesale brands |

### Incumbents
| Company | Notes |
|---|---|
| **Conexiom** | 600+ customers, 1.5B line items/yr. Built for mid/large distributors with repeat customers. A reviewer calls it a poor fit for small order desks. |
| **Esker**, **Rossum** | Enterprise. Rossum starts around **$18K/yr**. |
| **Proton.ai**, **toolbx**, **Moblico** | Distributor CRM/ecommerce vendors that added AI order entry (toolbx targets building supply). |
| **Lido**, Docparser, Nanonets | Generic document extraction starting at **~$29/mo**. Do-it-yourself, no catalog matching, no ERP knowledge. |

### The biggest threat: the ERP does it itself
- **Microsoft Business Central Sales Order Agent** is already shipping. It reads emails, matches the customer, checks stock, drafts a quote, and keeps a human review step. Any distributor on Business Central gets this for nearly free.
- Epicor (Prophet 21, Eclipse) and Acumatica will follow. **Any wedge that depends on modern cloud ERPs gets eaten.**

### What that means
- **Mid-market ($50M+ revenue, cloud ERP):** lost. Canals and Conexiom own it.
- **Small ($5–30M, old or on-prem ERP, 1–5 CSRs):** underserved. Funded startups can't afford to sell $500/mo deals by hand, and Lido is too do-it-yourself. **That's the gap**, but the contracts are small.

---

## 3. My edge, honestly

| Claimed edge | Real? | Notes |
|---|---|---|
| Can build it | ⚠️ Necessary, not sufficient | LLM extraction is commoditized. Catalog matching and ERP write-back are the hard parts, and funded teams already do both. |
| Shipped "zero manual entry" automations (Sheets sync, registrations) | ✅ Small | Good proof for tiny customers, not for an ERP integration. |
| **Fluent Chinese** | ✅✅ **Strongest** | Asian food and restaurant-supply distributors get orders in Chinese, often by phone, voice message or WeChat. English-first tools likely fumble this. *Unverified: confirm in interviews.* |
| **I'm in Maine / New England** | ✅ Real for this segment | Small distributors buy from people who show up. Lewiston, Portland, Bangor and Gardiner are all within ~1 hour of Waterville. VC-funded startups won't drive there for a $500/mo deal. |
| Cheap to run (student) | ✅ | I can profitably serve deals funded startups won't touch. |

**Verdict:** I can't win on technology. I can win on **segment + language + proximity + doing it for them.**

---

## 4. Two wedges worth testing

### Wedge A: Chinese-language order desk for Asian food / restaurant-supply distributors ⭐
- **Customer:** Asian food wholesalers in Greater Boston (Quincy, Chinatown, Malden, Everett) and NYC (Sunset Park, Flushing) that sell to Chinese restaurants.
- **Hypothesis:** Restaurant owners order in Chinese by phone, voice message or WeChat text, late at night, with shorthand and nicknames for products. Someone at the distributor types it all up at 6am.
- **Product:** A WeChat/SMS/voicemail inbox → Chinese + English extraction → matched to their item list → a review screen → a picking ticket or ERP import.
- **Why me:** Language, cultural trust, and I can demo it in Chinese to the owner.
- **Risk:** Pepper, Burnt and Anchr target independent food distributors, and LLMs handle Chinese fine. My edge is *distribution and trust*, not technology. Market size is limited (hundreds of distributors nationally, not thousands).
- **Kill test:** In 5 distributor conversations, fewer than 3 say Chinese voice or WeChat orders are a daily pain → drop it.

### Wedge B: White-glove service for tiny industrial/MRO distributors in Maine
- **Customer:** $5–30M family distributors on old ERPs (DDI Inform, older Eclipse/Prophet 21 on-prem, Sage 100, even QuickBooks).
- **Product:** **A service, not software at first.** They forward the order inbox to me. I return entered orders (a CSV/ERP import file or a filled-in Sheet) inside 30 minutes with a human check. Automate behind the scenes. Flat $500–1,000/mo.
- **Why me:** Proximity, cheap labor (me), no need for a deep ERP integration on day one.
- **Risk:** Low ceiling (~$1K/mo × N customers), and their real pain may be the phone, not email. **This is a cash-flow business and a learning lab, not a venture.** It also gives me operator knowledge for buying a distributor later (see [PLAYBOOK.md](PLAYBOOK.md)).
- **Kill test:** Fewer than 25 emailed/faxed orders/day at a target, or they won't forward a week of real POs for a free trial → drop it.

---

## 5. Who to reach out to

*Public company info only. Verify ownership and status before calling, since several regional distributors have been acquired recently.*

### Maine and northern New England (Wedge B, drivable from Waterville)
| Company | Location | Why | Notes |
|---|---|---|---|
| **Butler Bros.** | Lewiston, ME (+ Randolph MA, New London NH) | Family-run since 1952, MRO, cutting tools, packaging | Best fit. Multi-branch, so they likely have a real order desk |
| **K.L. Jack & Co.** | Portland, ME | Veteran- and family-owned fastener/MRO distributor, 35K sq ft warehouse | Fasteners = many line items per PO, where catalog matching pays |
| **N.H. Bragg** | Bangor, ME | Family-led industrial and safety supply, serves ME/NH/MA | Long history |
| **Everett J. Prescott** | Gardiner, ME (closest to Colby) | Waterworks distributor, founded 1955, branches in MA and RI | Bigger and utility-focused, so pricier deals. Good to learn from |
| **Clean-O-Rama** | Gorham, ME | Family-owned jan-san supply, ~59 years, ME/NH/northern MA | Repeat consumables orders = ideal |
| **Bangor Pipe & Supply** | Bangor, ME | Plumbing wholesale | Ownership unverified |
| **Green Mountain Electric Supply** | Colchester, VT | Family-owned, 3rd generation, buying in MA | Growing through acquisitions, so it feels integration pain |
| **Specialty Bolt & Screw** | Agawam, MA | Family-owned since 1977, fasteners, kitting | Larger, may already use Conexiom-tier tools |

**Skip** (too big or already consolidated, so they buy from Canals and Conexiom): F.W. Webb, Granite City Electric, The Granite Group, W.B. Mason, Imperial Dade, Atlantic Fasteners (acquired by Applied Industrial), Allston Supply (acquired by Imperial Dade), and probably Mansfield Paper (Imperial Brady acquisition announced).

### Asian food distributors (Wedge A)
- **Source list:** the "List of Asian Food Wholesale Distributors in Massachusetts" (foodcodirectory.com) and REKKI's NYC Chinese/Asian wholesaler directory. Pull 20 names and visit the Quincy/Malden/Chinatown ones in person.
- **Ask restaurant owners first** (easier to reach): "How do you place orders with your suppliers?" If the answer is WeChat or voice messages, the distributor's side is the pain.

### Associations and events
- Maine International Trade Center, ISSA (jan-san), NAW (National Association of Wholesaler-Distributors), and the **New England Food Show** for food distributors.
- Distributor buying groups (Affiliated Distributors, IMARK) run regional meetings. Owners of small distributors show up to these.

---

## 6. Outreach script

> Hi, I'm a Colby student in Waterville who builds order automation tools. I'm studying how independent distributors in Maine handle incoming orders, and I'm **not selling anything yet**. Could I buy you a coffee or shadow your order desk for an hour? I'll send you a free write-up of what I find, including how other distributors handle it.

**In person beats email.** Show up at the counter at 10am (after the morning rush) and ask for the operations manager.

### Interview questions
1. How many orders a day? What share is email, fax, phone, text, or EDI/web?
2. Walk me through the last order you typed. *(Watch the screen.)*
3. What ERP? Version? Cloud or on-prem? Can it import a CSV?
4. How many people touch orders? What else would they do with the time?
5. Last mis-keyed order: what did it cost?
6. Have you looked at Conexiom, Canals, or your ERP's AI add-on? Why or why not?
7. **Would you forward me a week of real orders (with redactions) for a free test?** *(This is the real buying signal.)*
8. (Wedge A) Do customers order in Chinese? By voice? WeChat?

---

## 7. MVP (only after 3 "yes" answers to question 7)

```
inbox (forwarded email / WeChat export / voicemail) 
  → extract lines with an LLM (Chinese + English)
  → match to their item list (exported CSV of SKUs; fuzzy + embeddings + their past orders)
  → review screen (approve/edit, flag low confidence)
  → output: ERP import CSV / Google Sheet / printed pick ticket
```
- **No ERP integration in v1.** Most old ERPs have a CSV/EDI import. Use it.
- **Measure:** orders processed, minutes saved, error rate versus their baseline. Those numbers are the sales pitch.
- **Stack I already know:** Node/Express, PostgreSQL, a React review UI, plus an LLM API.

## 8. Go / no-go after 30 days
| Signal | Go | No-go |
|---|---|---|
| Distributors interviewed | ≥10 | <5 (can't get access) |
| Unstructured orders/day at best targets | ≥25 | <10 |
| Agreed to forward real orders | ≥3 | 0–1 |
| Willing to pay ≥$500/mo after a trial | ≥1 | 0 |
| Wedge A: Chinese voice/WeChat confirmed as daily pain | ≥3 of 5 | fewer |

If both wedges fail, fall back to the importer/customs idea (#1 in [SUPPLY_CHAIN.md](SUPPLY_CHAIN.md)), where the Chinese edge is stronger and the competition is thinner.

---

## Sources
- Distribution Strategy, three AI startups raise $44.5M (Dec 2026): https://distributionstrategy.com/2026/12/three-ai-startups-raise-44-5-million-for-distributor-quoting-orders-and-payables/
- Distribution Strategy, AI moves into the order desk (Sep 2026): https://distributionstrategy.com/2026/09/ai-moves-into-the-distributor-order-desk-as-new-tools-target-manual-work/
- Distribution Strategy, Modern Industrials seed: https://distributionstrategy.com/2026/11/modern-industrials-announces-6-million-in-seed-funding-for-distribution-ai/
- MDM, Canals $35M Series A: https://mdm.com/news/breaking-news-in-wholesale-distribution/canals-raises-35m-series-a-to-expand-ai-workflow-tools-for-distributors
- TNW, Anchr $5.8M: https://thenextweb.com/news/anchr-preseed-ai-food-distribution-automation
- TNW, Plato $14.5M: https://thenextweb.com/news/plato-closes-14-5m-to-bring-ai-automation-to-wholesale-trade
- FoodNavigator, Burnt $3.8M: https://www.foodnavigator-usa.com/Article/2025/10/01/burnt-raises-38m-to-modernize-the-food-supply-chain-with-agentic-ai/
- Microsoft, Business Central Sales Order Agent: https://learn.microsoft.com/en-us/dynamics365/business-central/sales-order-agent-process
- Shurco, sales order automation guide (Conexiom fit): https://shurco.ai/guides/best-sales-order-automation-software/
- Ahoosh, AI order entry costs 2026: https://ahoosh.ai/articles/2026-06-10_ai-order-entry-2026/
- Lido, sales order automation software: https://www.lido.app/blog/best-sales-order-automation-software
- Conexiom, real cost of manual order entry (APQC, Hackett): https://conexiom.com/blog/the-real-cost-of-manual-order-entry-in-b2b-operations
- Esker, order management benchmarks: https://www.esker.com/blog/invoice-cash/how-order-management-benchmarks-can-guide-smarter-business-decisions
- Industrial Distribution, practical AI (2025 survey): https://www.inddist.com/home/article/22950770/practical-ai-for-industrial-distribution
- Butler Bros.: https://butlerbros.com/company
- K.L. Jack & Co.: https://kljack.com/company
- Industrial Distribution, N.H. Bragg profile: https://www.inddist.com/home/article/13772207/distributor-profile-nh-bragg
- Specialty Bolt & Screw: https://www.specialtybolt.com/locations/headquarters-agawam
- MDM, Green Mountain Electric Supply: https://www.mdm.com/news/breaking-news-in-wholesale-distribution/green-mountain-electric-supply-expands-in-new-england/
- Esri partner page, Everett J. Prescott: https://esri.com/partners/everett-j-prescott-a2T5x000008Dt8aEAC
- Clean-O-Rama listing: https://www.findglocal.com/US/Gorham/349887655213704/Clean-O-Rama
- Industrial Distribution, Imperial Brady to acquire Mansfield Paper: https://www.inddist.com/mergers-acquisitions/news/22979354/imperial-brady-to-acquire-massachusetts-distributor
- Asian food distributors in MA: https://www.foodcodirectory.com/2022/05/ma-asian-food-distributors.html
- REKKI, NYC Chinese food wholesalers: https://rekki.com/food-wholesalers/us/new-york/chinese
