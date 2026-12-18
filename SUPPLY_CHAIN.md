# Supply chain: where I have an edge

## My unfair advantages
| Edge | Why it matters in supply chain |
|---|---|
| **Fluent Chinese** | China is still the largest source for small US importers. Most small brokers, forwarders and distributors can't talk to the factory directly. |
| **Full-stack dev + automation** (booking, payments, Sheets sync, PostGIS) | The work in this industry is email, PDF and fax to data entry. I've already shipped "zero manual entry" systems. |
| **Math/CS + micro/macro** | Landed-cost, duty and routing problems are math. |
| **Outbound dealflow experience** | Small-business sales is mostly outbound calls and relationships. |
| **New England / Maine base** | Ports (Boston, Portland ME), seafood, forest products, small manufacturers, and few tech people serving them. |
| **Student, low capital** | → **Build** and **hybrid** paths now, **buy** later. Don't take on SBA debt yet. |

## Why supply chain right now
- **De minimis is gone.** Duty-free entry under $800 ended for China/HK on May 2, 2025 and for all countries on Aug 29, 2025, with the statutory end for commercial shipments on July 1, 2027. Thousands of small sellers who never filed a customs entry now have to.
- **Tariff whiplash.** 2025–26 tariff changes and the IEEPA refund process (reported at ~53M entries) roughly tripled compliance work, and the licensed broker workforce didn't grow. The broker exam is only offered twice a year.
- **The broker workforce is aging.** The 1990s–2000s generation is retiring. The headcount data is stale (CBP's individual counts run through 2022), so the shortage is tight for experienced brokers rather than proven nationwide.
- **Distributors still run on fax and email.** Vendors estimate 30%+ of wholesale orders come in unstructured. One seals distributor got 90%+ of POs by phone, fax or email. Only ~10% of distributors say AI is helping them (Industrial Distribution survey, 2025).

---

## Ideas ranked by my edge

### 1. Tariff and customs help for small importers (bilingual)
**Edge: ★★★★★** · Capital: low · Path: hybrid → buy
- **Customer:** Shopify/Amazon sellers and small brands importing $50K–$5M/yr from China who used to rely on de minimis or on their supplier's "DDP" shipping.
- **Product:** HTS classification + landed-cost calculator + document prep (commercial invoice, packing list) with AI. Chinese-language supplier communication to get correct invoices and country-of-origin documents. Filing is done by a **partner licensed broker** until I'm licensed.
- **Path:** Sit for the **US Customs Broker License Exam** (offered April and October; no degree required). The license is the moat. Long term: buy a small brokerage from a retiring owner.
- **Why me:** Big forwarders ignore small accounts. Small brokers can't speak to Chinese suppliers or build software.

### 2. AI order entry for small New England distributors
> **Deep dive: [ORDER_ENTRY.md](ORDER_ENTRY.md).** The generic idea is crowded (Canals $35M, Conexiom, and the ERPs' own AI agents). The wedges are Chinese-language orders and white-glove service for tiny Maine distributors.

**Edge: ★★★★☆** · Capital: very low · Path: build
- **Customer:** Family-owned MRO, fastener, packaging, plumbing-supply and food-service distributors ($5–50M revenue).
- **Product:** Read emailed/faxed POs and write them into their ERP or a spreadsheet. This is exactly my Sheets-sync and registration-automation work, aimed at a business.
- **Competition:** Conexiom, Proton.ai, toolbx and Moblico exist but target mid-to-large distributors with ERP integrations. **Win the small ones** with a setup-and-run service at a flat monthly fee.
- **Validation:** Ask 10 distributors "how many POs a day come in by email or fax?" If it's over 50, they'll pay.

### 3. Sourcing & QC agent for small US brands making things in China
**Edge: ★★★★☆** · Capital: low · Path: service
- **Customer:** DTC brands, Etsy-to-wholesale makers, hardware startups.
- **Product:** Supplier search on 1688/Alibaba, negotiation in Chinese, sample management, third-party QC inspections, PO tracking dashboard. Charge commission (typically 5–10% of order value) or a retainer.
- **Bundle with #1:** Sourcing plus customs makes a one-stop service for small importers.

### 4. Route software for recurring-service businesses
**Edge: ★★★☆☆** · Capital: very low · Path: build
- PostGIS routing and scheduling for the route businesses in [INDUSTRIES.md](INDUSTRIES.md): septic, fire inspection, backflow, pallet pickup. Small operators route from memory or on a whiteboard.
- **Catch:** Generic tools (Routific, OptimoRoute, Jobber) exist. Only worth it bundled into a trade-specific product.

### 5. Maine export & cold chain (seafood, forest products)
**Edge: ★★★☆☆** · Capital: medium · Path: service, later buy
- Maine seafood (lobster, sea cucumber, elvers) and forest products are export businesses where Asian buyers matter and the operators are aging. Paperwork includes health certificates, CITES (for elvers), and Chinese import registration.
- **Angle:** A bilingual export-document and buyer-matching service for Maine dealers. *Not researched in this pass. Validate with the Maine International Trade Center.*

### 6. Pallet recycling (buy later)
**Edge: ★★☆☆☆** · Capital: medium–high · Path: buy
- Fragmented, family-owned, and consolidating (48forty, Kamps and Pallet Logistics of America are serial acquirers). Recycling is less capital-heavy than manufacturing. That makes it a buy-small, sell-to-a-platform play like fire inspection, but I have no particular edge here.

### Avoid
- **Freight brokerage / truck dispatch:** saturated, fraud-heavy, thin margins, no edge from me.
- **Building yet another TMS or WMS:** crowded, and needs a sales team.

---

## 90-day plan

| Weeks | Do |
|---|---|
| 1–2 | Study for the customs broker exam (the CBP past exams are free). Join Searchfunder and the r/FulfillmentByAmazon and r/ecommerce communities. Read the CBP de minimis guidance. |
| 3–4 | Interview **15 small importers** (Amazon/Shopify sellers sourcing from China): what did de minimis ending cost you, and who files your entries now? Interview **10 New England distributors** about PO volume by fax/email. |
| 5–6 | Pick the louder pain. **Importers** → concierge landed-cost and classification service plus a partner broker. **Distributors** → manual PO-entry service, then automate. |
| 7–12 | Get 3 paying customers. Automate what repeats. Track hours saved and dollars recovered, which becomes your pitch. |
| Later | Pass the broker exam. Start a brokerage or buy a retiring broker's small book with an SBA loan. |

## Sources (supply-chain specific)
- Flexport, end of de minimis: https://www.flexport.com/blog/the-end-of-de-minimis-what-it-means-for-your-mailbox/
- C.H. Robinson, de minimis ends May 2 for China/HK: https://www.chrobinson.com/en-sg/resources/insights-and-advisories/client-advisories/2025q2/04-29-2025-client-advisory-de-minimis-ends-may-2-for-imports-from-china-and-hong-kong-origin/
- S&P Global, importers adjust after the waiver ends: https://www.spglobal.com/market-intelligence/en/news-insights/articles/2025/9/importers-adjust-shipping-strategies-after-us-ends-low-value-tariff-waiver-92847482
- Customs broker job market 2026 (vendor): https://www.gaiadynamics.ai/blog/the-customs-broker-job-market-in-2026
- Customs talent crisis (vendor): https://www.tarifflens.ai/blog/customs-talent-crisis
- Is there really a shortage of customs brokers: https://www.techloy.com/is-there-really-a-shortage-of-customs-brokers/
- TT News, experts decoding tariffs: https://www.ttnews.com/articles/experts-decode-trumps-tariffs
- NCBFAA, next-generation workforce: https://ncbfaa.org/home/2026/06/17/nei-calendar/hcbffa--building-the-next-generation-workforce-in-customs-brokerage---freight-forwarding--compliance--risk--and-operational-continuity
- MDM, Moblico OrderAssist (30%+ unstructured orders): https://www.mdm.com/?p=268338
- Industrial Distribution, practical AI and the 2025 survey: https://www.inddist.com/home/article/22950770/practical-ai-for-industrial-distribution
- Conexiom: https://conexiom.com/blog/how-ai-is-powering-a-zero-touch-order-process
- toolbx AI order entry (2026): https://distributionstrategy.com/2026/09/toolbx-launches-ai-order-entry-for-building-supply-distributors/
- Hub Industrial, pallet M&A for smaller operators: https://www.hubindustrial.com/resources/pallet-industry-news-and-resources/m-and-a-trends-in-the-pallet-industry-and-what-they-signal-for-smaller-operators.html
- Pallet Enterprise, recycling consolidation: https://palletenterprise.com/recycling-consolidation-continues-with-prime360-and-buckeye-diamond-logistics-deals/

*Unverified (from general knowledge): the exam months, the 5–10% sourcing commission norm, and everything in idea #5. Check before acting.*
