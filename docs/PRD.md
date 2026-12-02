# HN — Product Requirements Document (PRD)

> **Product name:** **HN** (official; no suffix, no alternative brand names)
> **Document status:** Draft for review
> **Phase:** Product discovery & documentation (no implementation yet)
> **Launch context:** Multi-vendor, multi-category e-commerce platform; initial launch in **Ethiopia**, starting with **Addis Ababa**
> **Last updated:** 2026-12-02

---

## 0. How to read this document

This PRD separates four kinds of statement. Nothing labelled **Assumption** or **Open Question** should be treated as an established fact.

| Label | Meaning |
|---|---|
| **[CONFIRMED]** | Requirement explicitly given for HN, or a decision already locked in this document set. |
| **[DESIGN]** | A derived design choice made by the product/architecture authors; changeable, but consistent across docs. |
| **[ASSUMPTION]** | A belief that needs validation (market, legal, provider, operational). Listed again in §12. |
| **[OPEN QUESTION]** | Unresolved; blocks or shapes a decision. Listed again in §13. |

**Repository inspection (working rule 1):** the repository `C:\Users\hp\HN` was inspected. It is an empty git repository (branch `main`, no commits, no source, no existing docs, no `package.json`, no schema; `.qodo/agents` and `.qodo/workflows` are empty). There is no existing product context to reconcile. **Nothing has been coded; no dependencies installed; no application code generated.**

**Fact checks:** a small set of Ethiopia-specific facts (VAT rate & registration threshold, payment-system regulator and licensed categories, Fayda digital ID, personal-data-protection law, business registration authority) was checked against public sources on 2026-12-02. Findings are recorded in `docs/BUSINESS_MODEL.md` §10 and `docs/SECURITY.md` §9 with sources and explicit "verify" flags. Legal/regulatory statements are informational, **not legal advice**; confirm with counsel before launch.

**Related documents:**

- `docs/PRODUCT_SCOPE.md` — MVP scope & deferral
- `docs/USER_FLOWS.md` — buyer / seller / admin / fulfillment journeys
- `docs/REQUIREMENTS.md` — functional & non-functional requirements (FR-/NFR- IDs referenced here)
- `docs/BUSINESS_MODEL.md` — marketplace model, payments, commissions, fulfillment, disputes, assumptions
- `docs/ARCHITECTURE.md` — technical architecture & stack evaluation
- `docs/DATABASE_DESIGN.md` — data model
- `docs/API_DESIGN.md` — REST API
- `docs/SECURITY.md` — security & privacy
- `docs/ROADMAP.md` — phased delivery

**Shared identifier scheme (consistent across all docs):** `FR-###` functional requirement · `NFR-###` non-functional requirement · `BR-###` business rule · `ASM-###` assumption · `OQ-###` open question.

**Canonical domain terms (use exactly):** *HN* (platform) · *Buyer* · *Seller* (vendor; a.k.a. shop owner) · *Administrator* (admin) · *Category* · *Store* · *Product* · *ProductVariant* · *SKU* · *Cart* · *Checkout* · *Order* (customer order / order group) · *SubOrder* (per-seller fulfillment order) · *OrderItem* · *Payment* · *PaymentTransaction* · *Commission* · *Payout* · *Fulfillment* · *Shipment* · *Cancellation* · *Refund* · *Dispute*. A multi-seller *Order* is split into one *SubOrder* per seller; see §8 and `docs/USER_FLOWS.md`.

**Currency & locale baseline [CONFIRMED for launch context; operational details ASSUMPTION]:** currency **ETB (Ethiopian Birr)**; amounts stored as integer minor units (1 ETB = 100); launch market **Ethiopia / Addis Ababa**; timezone **Africa/Addis_Ababa (UTC+3, no DST)**; phone **+251**; languages **English + Amharic** (Amharic/Ge'ez script; no RTL needed); no multi-currency in MVP.

---

## 1. Executive summary

**HN** is a multi-vendor, multi-category e-commerce platform that lets many independent sellers list products across many categories under one brand, and lets buyers in Ethiopia (starting with Addis Ababa) discover, buy, pay for, and track goods from multiple sellers in a single cart. HN takes a platform commission on each seller's sales, coordinates (or enables) delivery, keeps reliable inventory and order records, and pays sellers. The platform must work well on low-end mobile phones over variable, often slow internet.

This phase produces a complete, coherent specification and technical blueprint. **Implementation has not begun.**

---

## 2. Product vision

> **Vision:** In Ethiopia, starting in Addis Ababa, **HN** becomes the trusted single destination where any buyer can find and buy anything from many vetted local sellers in one place — with reliable inventory, clear pricing, secure payment, honest order tracking, and fair treatment of buyers and sellers — on a phone, on a slow connection, in Amharic or English.

**Vision pillars:**

1. **One marketplace, many sellers, many categories.** No single-vertical silos; breadth and depth from independent sellers under one platform.
2. **Trust.** Vetted sellers, accurate listings, honest stock, clear commissions, transparent order status, workable cancellation/refund/dispute paths, no hidden fees. *(We explicitly do not claim escrow; see §9.)*
3. **Reliable on Ethiopian reality.** Mobile-first, low-bandwidth-tolerant, works with intermittent connectivity, Amharic + English, ETB, +251, local addressing, and payment methods relevant to Ethiopia (exact set = validate with a licensed provider; §9, `docs/BUSINESS_MODEL.md`).
4. **Fair & simple economics.** Sellers know exactly what they'll earn; buyers see a total before paying; commission is explicit. 
5. **Build simply, scale later.** A clean modular monolith now; extraction points documented; no premature microservices.

---

## 3. Problem statement

**[ASSUMPTION] — needs market validation (ASM-01..ASM-05, §12).** The following reflects the hypothesis HN is built to test, not established market fact.

- Buyers in Ethiopia (especially Addis Ababa) currently shop across many disconnected channels — separate seller shops, social-media selling, informal markets, messaging apps, isolated single-vendor sites — with no unified search, inconsistent stock accuracy, unclear delivery, and weak recourse when something goes wrong. **Hypothesis.**
- Sellers lack an affordable, reliable channel to reach a wide buyer base, manage a real product catalog and stock, take digital payment safely, and get paid reliably; building their own storefront is too costly for most SMEs. **Hypothesis.**
- Multi-seller shopping today forces buyers to manage many sellers, many payments, and many deliveries manually. **Hypothesis.**
- Connectivity is variable; many users are on low-end Android devices; a heavy web app or a data-hungry experience excludes potential users. **Hypothesis (high confidence as a market condition; effect size to validate).**

**HN's answer:** a single multi-vendor platform with vetted sellers, accurate inventory, one cart across sellers, order splitting, clear payment, tracked fulfillment, fair commissions, and a real dispute path — delivered mobile-first for Ethiopian conditions.

---

## 4. Goals & non-goals

### 4.1 Goals

- **G1 [CONFIRMED]:** Multi-vendor marketplace; one platform; many independent sellers. 
- **G2 [CONFIRMED]:** Multi-category under one platform (not a single vertical). 
- **G3 [CONFIRMED]:** Launch in Ethiopia, Addis Ababa first; expand geography later. 
- **G4 [CONFIRMED]:** Reliable inventory and order transactions (no overselling; atomic stock; idempotent checkout). 
- **G5 [CONFIRMED]:** Secure role-based access; strict **seller data isolation** (a seller sees only their own data). 
- **G6 [CONFIRMED]:** Platform commissions on seller sales; full transaction records. 
- **G7 [CONFIRMED]:** Clear cancellation, refund, and dispute handling. 
- **G8 [CONFIRMED]:** Mobile-first; reliable under variable internet. 
- **G9 [CONFIRMED]:** Maintainable, testable, scalable codebase; no premature complexity. 
- **G10 [DESIGN]:** Bilingual English + Amharic; ETB; Ethiopian localization.
- **G11 [DESIGN]:** Provider-agnostic payment integration; **no invented provider capabilities; no escrow claim.**

### 4.2 Non-goals (MVP)

See `docs/PRODUCT_SCOPE.md` for the full in/out list. Not in MVP: native mobile apps; seller-built custom storefronts; B2B/wholesale; marketplace-to-marketplace; international shipping; multi-currency; recommendations engine; loyalty/“HN wallet”; seller-funded ads; auctions; digital goods; bookings/services; POS/hardware; **escrow**; automated KYC provider integration (Fayda eKYC optional later, legal-gated); seller staff/team accounts; subscription commerce; reviews/wishlists (deferred; see challenge in `PRODUCT_SCOPE.md`); multi-warehouse per seller; buyer-self-service returns logistics.

---

## 5. Target users & personas

Roles for access control (see `docs/SECURITY.md`): **`buyer`**, **`seller`**, **`admin`**. (A user may hold buyer + one seller role; an admin is platform staff. Seller staff is deferred.)

### 5.1 Buyer (consumer) — `buyer`
- **[ASSUMPTION]** Android-first, often mid-range; intermittent data; price-sensitive; shops on phone; values Amharic; wants clear totals, fast delivery in Addis Ababa, easy payment, and recourse if something goes wrong. 
- **Needs:** search/filter, trustworthy listings, accurate stock, clear shipping & total, secure checkout, order tracking, notifications, ability to cancel/refund/raise a dispute, contact seller/HN support.
- **Not required:** no business account; **guest checkout** for browsing is allowed; account needed to track orders (guest order lookup by order number + phone is a [DESIGN] option, decide OQ-07).

### 5.2 Seller (vendor / shop owner) — `seller`
- **[ASSUMPTION]** Small/medium local business or individual in Addis Ababa (and later Ethiopia); sells one or more categories; currently selling informally or on single shops; mobile-first; needs simple listing, stock control, order fulfillment, payouts, and low commission; may not have sophisticated inventory systems.
- **Needs:** verified store; catalog + variants + images + pricing; inventory; order inbox; fulfillment actions; sales/payout visibility; commission transparency; dispute handling; payout to bank/mobile money; Amharic; reliability.
- **Seller onboarding & verification** required before listing (§ `docs/BUSINESS_MODEL.md` §4). 

### 5.3 Administrator (platform staff) — `admin`
- **Needs:** seller onboarding review & verification; catalog moderation & takedowns; category/taxonomy management; order oversight; manual cancellation/refund; dispute adjudication; payout approval/execution; user management; commission configuration; platform analytics; audit log; platform settings; reporting; fraud handling. Admin sub-roles deferred.

### 5.4 (Future) Seller staff, delivery partner, support agent — deferred (`docs/ROADMAP.md`).

---

## 6. Scope

**MVP scope is defined in `docs/PRODUCT_SCOPE.md`.** Summary: a working Addis-Ababa multi-vendor marketplace with seller onboarding/verification, multi-category catalog + inventory, buyer discovery + multi-seller cart + order splitting, checkout with provider-agnostic payment + COD evaluation, per-seller sub-orders + fulfillment tracking, platform commissions + seller payout ledger, cancellations + refunds + disputes, admin tooling, notifications, and security/RBAC/seller-isolation. Mobile-first, bilingual, reliable under variable connectivity.

---

## 7. Feature inventory (and requirement references)

Grouped; detailed acceptance criteria live in `docs/REQUIREMENTS.md`. Priority: **MVP** / **P1** / **P2**.

### 7.1 Buyer
- Browse home/categories; search (keyword; filters: category, price, seller, availability; sort) — MVP (FR-040..FR-044).
- Product page (gallery, price ETB, variants, stock, seller, delivery info, returns info) — MVP (FR-050..FR-053).
- **Multi-seller cart**; per-seller grouping; quantity; stock validation; persistent (guest + logged-in); price/stock re-check at checkout — MVP (FR-060..FR-066).
- **Checkout**: shipping address (Addis Ababa + localization), contact, delivery method, payment method, order summary, clear total incl. shipping/tax, **order split preview per seller**, terms — MVP (FR-070..FR-078).
- **Payment**: provider-agnostic; success/failure; order confirmation; **no escrow claim** — MVP for the chosen method(s); others P1 (FR-080..FR-085; `docs/BUSINESS_MODEL.md` §7).
- **Order tracking**: order + per-seller status timeline; notifications — MVP (FR-100..FR-105).
- Order history; reorder — P1/P2.
- Cancel (within rules) — MVP; refund request — MVP; **dispute** — MVP (FR-110..FR-124).
- Account: register/login (email/phone + password; OTP [DESIGN/ASM]); profile; addresses; **Amharic + English**; notifications prefs — MVP (FR-010..FR-022).
- Reviews/ratings — **P2 deferred** (challenge in PRODUCT_SCOPE); wishlist — P2.

### 7.2 Seller
- **Onboarding**: register seller; provide legal/business info; documents (commercial registration/trade license, TIN, VAT cert if any, ID; **Fayda optional, legal-gated**); bank/mobile-money payout account; store profile; terms; **admin verification** before activation — MVP (FR-150..FR-162; `docs/BUSINESS_MODEL.md` §4).
- **Catalog**: store; categories; product; **variants + SKU**; images; pricing; draft/active/archived; **inventory per SKU**; low-stock; stock adjustments; **seller data isolation** — MVP (FR-170..FR-185).
- **Orders**: per-seller sub-order inbox; confirm; prepare; ready; out-for-delivery; delivered; cancel; request additional info; notifications — MVP (FR-190..FR-201).
- **Payouts**: commission transparency; per-suborder breakdown; payout schedule; payout history; statements; payout account; **no escrow** — MVP (FR-210..FR-218; `docs/BUSINESS_MODEL.md` §8).
- Disputes: view; respond with evidence; accept; admin resolution — MVP (FR-120..FR-124).
- Seller analytics (basic) — P1.

### 7.3 Administrator
- Seller verification workflow; seller suspension/closure; document review — MVP (FR-250..FR-258).
- Catalog moderation; takedown; category management — MVP (FR-260..FR-268).
- Order oversight; manual cancel; refund execution; **dispute adjudication** — MVP (FR-270..FR-285).
- Payout review/approval/execution; commission config; platform settings — MVP (FR-290..FR-300).
- User management; audit log; analytics; reporting — MVP basic / P1 (FR-310..FR-322).

### 7.4 Platform / cross-cutting
- **RBAC**; **seller data isolation**; secure auth — MVP (`docs/SECURITY.md`).
- **Reliable inventory + order transactions**: atomic stock; no oversell; idempotent checkout; **idempotent payment webhooks**; reconciliation — MVP (`docs/ARCHITECTURE.md`, `docs/DATABASE_DESIGN.md`).
- **Notifications**: in-app + **SMS** + email; order events; Amharic — MVP (FR-330..FR-338). [SMS provider ASM.]
- Search; media storage; i18n; PWA offline-tolerance; observability; backups — MVP/P1.
- **Mobile-first** + variable-connectivity design (`docs/REQUIREMENTS.md` NFR-010..NFR-016, NFR-020..NFR-056).

---

## 8. Multi-vendor order splitting (core mechanic)

[CONFIRMED] Multi-vendor + multi-category + multi-seller cart + order splitting are core.

1. Buyer's **Cart** may contain items from many sellers (across many categories).
2. At checkout, **one payment** is made for the **whole Order** total. *(Single-payment design; per-seller payments deferred; no provider split-payment assumed.)*
3. On placement, HN creates **one Order** (customer order number) and splits it into **one SubOrder per seller**. Each SubOrder has its own items, totals, commission, status, fulfillment, cancellation, refund, payout.
4. Each seller only ever sees **their own SubOrder**; **seller data isolation** enforced. Admin sees all.
5. Fulfillment, cancellation, refunds, disputes, and payouts operate at **SubOrder** granularity. Shipping is **per seller** (per SubOrder); shipping cost computed per seller. 
6. **Commission** computed per SubOrder (on item subtotal, excluding shipping & taxes [DESIGN]; verify tax treatment). Seller payout = SubOrder net. Customer total = sum of SubOrders + shipping + tax.
7. Partial cancellation/refund of some items adjusts that SubOrder only; commission & payout recomputed pro-rata; other SubOrders unaffected.
8. Order is "completed" when every SubOrder is in a terminal state.

**Payment/funds model (NOT escrow) [CONFIRMED]:** We do **not** claim escrow. The customer pays HN (via a **licensed payment provider** HN contracts with, or COD remittance model); HN records transactions and later **pays sellers** from a payout ledger. Whether funds are held by HN, held by the provider, or split by the provider depends on **provider capability + legal/regulatory review** — these are **assumptions to validate**, not asserted features. See `docs/BUSINESS_MODEL.md` §7–§9.

**Multi-seller cart ordering example:**

```mermaid
flowchart LR
    Cart[Buyer cart\nSeller A items + Seller B items] --> Checkout[Single checkout\none total, one payment]
    Checkout --> Order[Order ORD-1001\ncustomer order group]
    Order --> SA[SubOrder Seller A\nown items, totals, commission, status, payout]
    Order --> SB[SubOrder Seller B\nown items, totals, commission, status, payout]
    SA --> PA[Seller A payout\nnet of commission & refunds]
    SB --> PB[Seller B payout\nnet of commission & refunds]
```

---

## 9. Business model (summary; full detail in `docs/BUSINESS_MODEL.md`)

- **[DESIGN] Revenue:** **platform commission** per SubOrder (percentage of item subtotal; optional per-order/per-item fee; per-seller/per-category rate; commission on items only, not shipping/taxes [DESIGN]; commission reversed pro-rata on refund/cancellation). **[ASSUMPTION]** exact rate(s) & schedule to set/validate; **[OPEN QUESTION]** tax treatment of commission. 
- **[ASSUMPTION]** Additional potential revenue (deferred, not MVP): subscription for sellers, promoted listings, fulfillment services, delivery markup, financing — needs validation. 
- **Costs [ASSUMPTION]:** payment provider fees (pass-through vs absorbed?), SMS/email, media storage/CDN, hosting, delivery/3PL, KYC, support, compliance, reconciliation.
- **Payments [CONFIRMED no invented capabilities, no escrow]:** integrate a **licensed** payment provider via a **PaymentProvider abstraction**; **which provider & which methods** (mobile money, bank transfer, COD, cards) are launch-enabled is an **[OPEN QUESTION]/[ASSUMPTION]** pending provider verification and **regulatory check**; **transaction records** kept; **COD** evaluated. *No provider-specific capability (split payments, escrow, payouts API, settlement timing, supported methods, fees) is asserted.*
- **Seller economics [DESIGN]:** seller sets price; HN commission deducted at payout; seller responsible for own VAT/tax & procurement [ASSUMPTION verify]; payout after SubOrder completed + dispute window [ASSUMPTION schedule]; seller bears own costs; HN may absorb or pass through payment-provider fee [OPEN QUESTION].
- **Ethiopia context [checked public sources 2026-12-02; verify legally]:** currency ETB; **VAT 15%**, registration threshold ~ETB 2M (VAT Proclamation No. 1341/2024) — sellers responsible; tax treatment of marketplace needs advisor; business registration **MOTRI** + **TIN (Ministry of Revenue)**; payment system regulated by **NBE**; **Personal Data Protection Proclamation No. 1321/2024** incl. **Ethiopia data-localization** requirement; **Fayda** digital ID exists (optional verification, legal-gated). See `docs/BUSINESS_MODEL.md` §10 + `docs/SECURITY.md` §9. **Not legal advice.**

---

## 10. Assumptions needing validation — see §12 (register) & `docs/BUSINESS_MODEL.md` §11. **Not presented as facts.**

---

## 11. Success metrics

**[DESIGN] initial metric set; targets to be set with real data; "ASSUMPTION" baselines unknown.** North star + leading + lagging; reviewed weekly/monthly; instrumented from day one. Sample sizes needed for significance noted; **no invented numbers.**

### 11.1 North star
- **GMV (gross merchandise value) of completed SubOrders** in ETB — total buyer spend on delivered/completed items across HN. *(Proxy for marketplace health; pair with take-rate.)* **[ASSUMPTION] chosen; alternative north stars in OQ.**

### 11.2 Buyer metrics
- **Conversion:** sessions → cart → checkout → paid order; checkout completion rate; cart→order; payment success rate; **abandonment at each checkout step.**
- **Acquisition/activation:** new buyer signups; % first order within N days; guest→account.
- **Retention/engagement:** repeat-purchase rate; orders per buyer; **DAU/MAU**; session duration; **PWA install rate**.
- **Quality:** % orders delivered on time; % orders with a cancellation; % orders with a refund; **dispute rate**; support tickets/order; NPS/CSAT **[ASSUMPTION survey]**.
- **Performance (see NFR):** LCP/INP/TBT targets met on 3G/low-end; error rate; offline-tolerance success. 

### 11.3 Seller metrics
- **Activation:** sellers applied → verified → first listing → **first sale**; time-to-first-sale; **seller activation rate.**
- **Engagement:** active sellers (≥1 order/month); listings per seller; stock accuracy (orders cancelled due to stock); seller retention/churn.
- **Seller order flow:** SubOrder accept rate; on-time fulfillment rate; cancellation-by-seller rate; refund/dispute rate per seller; **payout timeliness; payout failure rate.**
- **Quality:** % products rejected in moderation; dispute-loss rate per seller. 

### 11.4 Platform / business metrics
- **Take rate:** commission / GMV; net revenue; contribution margin. 
- **Multi-vendor health:** **SubOrders per Order** (multi-seller rate); % GMV from repeat sellers; % buyers buying from >1 seller.
- **Payment reliability:** payment success rate; **webhook reconciliation mismatch rate**; refund processing time; COD return rate **[ASM]**.
- **Inventory integrity:** oversell incidents (target 0); stock-mismatch rate; order transaction error rate (target 0).
- **Operational:** order→delivered time; support volume; **fraud/chargeback-like disputes**; uptime; **data-isolation test pass rate.**
- **Localization:** % users Amharic; bilingual coverage.

### 11.5 Launch readiness (MVP)
- A verified seller can list a product; a buyer can buy from **two sellers in one order**, pay, track, receive; commission recorded; payout computed; a cancellation, a refund, and a dispute can each be completed; **seller data isolation** proven; reliable on a low-end Android + slow network. See `docs/PRODUCT_SCOPE.md` §MVP acceptance.

---

## 12. Assumptions register (needs validation — NOT facts)

Also mirrored in `docs/BUSINESS_MODEL.md` §11. IDs referenced across docs.

| ID | Assumption | Validation |
|---|---|---|
| ASM-01 | Buyers want a unified multi-seller marketplace in Addis Ababa (problem real). | Buyer interviews; landing-page test; pilot. |
| ASM-02 | Local sellers can & will onboard (docs, time, trust). | Seller interviews; onboarding pilot; measure activation. |
| ASM-03 | Sellers will accept platform commission + terms. | Pricing research; seller pilot; contract review. |
| ASM-04 | Adequate verified sellers & product supply in Addis Ababa across target categories at launch. | Seller acquisition; supply audit. |
| ASM-05 | Buyer demand matches supplied categories; price competitiveness. | Demand survey; pilot. |
| ASM-06 | A licensed payment provider is available & contractable for HN's needs in Ethiopia. | Provider shortlist; **legal/regulatory review**; contract. |
| ASM-07 | A chosen payment method set (e.g., one digital method + COD) drives conversion without excessive risk. | Provider capability check; pilot; conversion measure. |
| ASM-08 | **Provider supports required operations** (charge, refund, webhooks, payout/settlement, etc.) — *not assumed; verify.* | Read provider docs; contract; sandbox test. |
| ASM-09 | **Platform may receive funds and pay sellers** per model; **no escrow**; exact funds flow/licensing OK. | **Legal + NBE review**; provider terms. |
| ASM-10 | COD is viable (collection, remittance, return handling) in Addis Ababa. | Ops pilot; courier/remittance check. |
| ASM-11 | A delivery model (seller self-delivery vs platform/3PL) meets SLA in Addis Ababa. | Ops pilot; courier quotes. |
| ASM-12 | Sellers can provide required KYC/business documents; verification process is workable. | Seller pilot; **legal review**; document checks. |
| ASM-13 | **Fayda eKYC** (if used) is permitted, contractable, and not mandatory for all sellers. | NIDP docs; **legal review**; optional. |
| ASM-14 | **Data localization** (store personal data in Ethiopia per PDP No. 1321/2024) can be met (hosting provider in Ethiopia; verify region). | Provider check; **legal review**. |
| ASM-15 | Bilingual English + Amharic for MVP is sufficient; no RTL. | User research. |
| ASM-16 | Target users have adequate mobile data / can use PWA; low-end Android common. | User research; perf testing. |
| ASM-17 | **VAT 15%** applies; platform vs seller remittance & commission taxation per law; registration thresholds. | **Tax advisor**; verify current MoR rules. |
| ASM-18 | Seller payout schedule & minimums acceptable; payout method available. | Provider check; seller pref; legal. |
| ASM-19 | Commission rate(s) attractive & sustainable. | Unit economics; seller feedback. |
| ASM-20 | SMS deliverability in Ethiopia (+251) for OTP/notifications. | SMS provider test. |
| ASM-21 | Moderation/takedown & content policy acceptable; no legal-sale restrictions missed. | **Legal review**; policy draft. |
| ASM-22 | Single-location inventory per seller sufficient at MVP. | Seller needs check. |
| ASM-23 | Building in-house vs using a marketplace platform/service is worthwhile. | Build/buy analysis (we choose build per task). |
| ASM-24 | Performance targets achievable on target devices/networks. | Perf testing; RUM. |

---

## 13. Open questions

| ID | Question | Owner | Blocks |
|---|---|---|---|
| OQ-01 | Which **licensed payment provider(s)** & which **methods** for MVP (mobile money / bank transfer / COD / card)? | Founder + Legal + Finance | Payment integration; conversion. |
| OQ-02 | **Funds flow & licensing**: does HN need NBE authorization as payment-system operator, or contract a licensed PSP? Is HN holding funds? | Legal + Finance + NBE | Payment architecture; payout. |
| OQ-03 | **Escrow**: explicitly NOT built; confirm no escrow requirement. | Founder + Legal | Scope. |
| OQ-04 | **Payout method(s)** (bank vs mobile money), schedule, minimum; provider payout API availability. | Finance + Provider | Payout module. |
| OQ-05 | **Commission** rate(s), structure, schedule, tax treatment. | Founder + Finance + Tax | Commission module. |
| OQ-06 | **Delivery model** in Addis Ababa: seller self-delivery vs HN/3PL; zones; cost; COD; SLA. | Ops + Founder | Fulfillment; shipping. |
| OQ-07 | **Guest checkout** allowed? Guest order lookup? Account required to track? | Product | Checkout. |
| OQ-08 | **Seller onboarding** legal requirements; which docs; **Fayda** use; review SLA. | Legal + Ops | Seller module. |
| OQ-09 | **Category taxonomy** ownership; top-level list; who creates categories. | Product + Ops | Catalog. |
| OQ-10 | **Product moderation**: pre-publish vs post-publish+takedown; prohibited goods list. | Product + Legal + Trust&Safety | Catalog. |
| OQ-11 | **Cancellation/refund windows & rules**; COD refund mechanics; who pays return shipping. | Product + Ops + Legal | Refunds. |
| OQ-12 | **Dispute process**: evidence, timeline, adjudicator, outcomes, effects on payout; consumer-protection obligations. | Product + Legal | Disputes. |
| OQ-13 | **Return logistics** in scope for MVP? (MVP assumption: deferred; refund without buyer-return-shipping; verify.) | Product + Ops | Returns. |
| OQ-14 | **Tax**: VAT responsibility; invoicing; commission tax; seller VAT; platform VAT registration. | Tax advisor + Legal | Tax module; payout. |
| OQ-15 | **Personal data protection**: supervisory authority name; data localization; lawful bases; retention; seller as separate controller. | Legal + Privacy | SECURITY; hosting. |
| OQ-16 | **Content/safety policy**; prohibited categories; age-restricted goods; counterfeit; IP. | Legal + Trust&Safety | Catalog; moderation. |
| OQ-17 | **Support model**: in-app messaging? support agent role? hours; Amharic support. | Ops + Product | Support. |
| OQ-18 | **Localization depth**: MVP English+Amharic strings; Amharic address fields; translation workflow; fonts. | Product + i18n | Frontend. |
| OQ-19 | **Seller staff accounts** in MVP? (assumed deferred). | Product | RBAC. |
| OQ-20 | **Reviews/ratings** timing. (assumed deferred to P2.) | Product | Catalog. |
| OQ-21 | **Search**: DB full-text vs search engine; Amharic search quality. | Architecture | Search. |
| OQ-22 | **Media**: image storage; CDN; moderation; size limits. | Architecture + Ops | Media. |
| OQ-23 | **Hosting region** & provider to satisfy data localization; uptime; cost in Ethiopia. | Architecture + Legal | Deployment. |
| OQ-24 | **Reconciliation & accounting** integration; invoicing; exports. | Finance + Architecture | Payments; reporting. |
| OQ-25 | **Fraud** controls scope for MVP. | Trust&Safety + Architecture | Security. |

---

## 14. Key risks

| Risk | Type | Mitigation |
|---|---|---|
| Payment provider capability/licensing mismatch | Business/Regulatory | Provider-agnostic abstraction; verify; legal review; COD fallback evaluation. |
| Overselling / inventory integrity | Technical | Atomic DB transactions; reservation; stock ledger; idempotency; concurrency tests. |
| Double-charging / double-fulfillment | Technical | Idempotency keys; webhook dedup; state machine; reconciliation. |
| Seller data leakage between sellers | Security | RBAC + tenancy scoping + RLS + isolation tests. |
| Low connectivity excludes users | Product | Mobile-first PWA; low-bandwidth; retry; offline cart; SMS. |
| Insufficient seller supply / quality | Business | Onboarding pilot; moderation; trust signals (deferred reviews). |
| Dispute/refund complexity & fraud | Product/Ops | Clear rules; admin tooling; payout blocking; audit. |
| COD cash loss / remittance | Business/Ops | Evaluation; remittance tracking; COD risk controls [ASM]. |
| Regulatory (payments, data, tax, consumer protection) | Legal | Early legal review; documented assumptions; no escrow claim. |
| Over-engineering | Technical | Modular monolith; YAGNI; extraction points noted. |

---

## 15. Confirmed requirements vs assumptions vs open questions — quick index

- **[CONFIRMED]** = user-given (name HN; multi-vendor; multi-category; Ethiopia+Addis Ababa; documentation-only phase; proposed stack to evaluate; phase-4 quality bar; no app code; no invented payment capabilities; no escrow; label assumptions; challenge weak decisions; consistent docs; diagrams; implementable detail) + locked design in this doc set.
- **[ASSUMPTION]** = §12 + `docs/BUSINESS_MODEL.md` §11. 
- **[OPEN QUESTION]** = §13.

### 15.1 Critical review / challenges to weak decisions (working rule 5)
We do **not** blindly agree. Concerns raised:

1. **Multi-category at launch vs focus.** Multi-category is required, but launching broad with thin supply risks empty shelves. *Recommendation:* ship platform multi-category capability; **launch with a curated subset** of categories + seeded verified sellers in Addis Ababa; expand taxonomy later. Capability ≠ launch breadth. (OQ-04/OQ-09.)
2. **Multi-vendor + order splitting complexity vs MVP simplicity.** Splitting is core, but it multiplies payment/refund/dispute/payout complexity. *Recommendation:* keep splitting but make payment **single-payment-per-order**; payouts later; SubOrder granularity for everything else. 
3. **COD risk.** COD is popular but creates cash-loss/fake-order/fraud and reconciliation burden. *Recommendation:* evaluate; consider order caps & verification for COD; **not** assume COD; treat as [ASM-10]. 
4. **No escrow claim.** *Correct* — we will not claim escrow; funds-flow/licensing is OQ-02; design payout ledger without asserting provider holding. 
5. **Seller self-delivery vs platform delivery.** Self-delivery is cheapest to build but SLA/reliability weaker; platform/3PL better UX but ops + cost. *Recommendation:* MVP supports seller-managed + platform-coordinated manual; OQ-06. 
6. **Reviews/ratings deferred.** Reviews build trust, but in a new marketplace empty reviews hurt; risks fake reviews. *Recommendation:* defer to P2; rely on verified sellers + accurate listings first. 
7. **PWA vs native apps.** Native = better UX/perf but two apps + store friction; PWA = one codebase, offline, installable, lower-end reach. *Recommendation:* **PWA-first responsive web**; revisit native at scale. 
8. **Bilingual scope.** Full Amharic translation is a large effort; but excluding Amharic excludes users. *Recommendation:* i18n scaffolding + MVP UI strings EN/AM; product content bilingual optional; verify demand. 
9. **Payment methods count.** Supporting many methods multiplies integration + reconciliation + refund complexity + regulatory surface. *Recommendation:* **MVP minimal** (one digital + COD evaluated); expand later. 
10. **Seller verification strictness.** Strict KYC slows onboarding but protects buyers & platform. *Recommendation:* require documented verification; allow document-then-activate; **Fayda optional**, legal-gated; OQ-08. 
11. **Stack** (see `docs/ARCHITECTURE.md` §2): proposed stack is sound; **challenge** Prisma for complex tenancy/RLS + BigInt money serialization + migration discipline; **challenge** "modular monolith then microservices" — keep monolith; **challenge** REST vs GraphQL — keep REST; **challenge** building search in-house — Postgres FTS first; **challenge** any premature infra. 
12. **Guest checkout.** Lower friction vs order tracking/security. *Recommendation:* allow browsing; **guest checkout optional**; account to track (OQ-07). 
13. **Commission-only model.** Simple but platform revenue tied to GMV; risk in thin categories. *Recommendation:* start commission-only; revisit (OQ-05). 
14. **Single payment vs per-seller payment.** Single payment is simpler & safer for buyer; requires platform payout; per-seller requires provider split (not assumed). *Recommendation:* single payment + payout ledger. 
15. **Notifications channels.** SMS is high-reach in Ethiopia but costs & deliverability; email uncertain. *Recommendation:* in-app + SMS + email; prefs; Amharic; verify provider. 

---

## 16. Constraints

- **Legal/regulatory [ASM/OQ]:** payments (NBE), personal data (PDP No. 1321/2024; data localization), tax (VAT/MoR; MOTRI registration; consumer protection), content. Not legal advice; verify. 
- **No invented payment-provider capabilities; no escrow.** [CONFIRMED]
- **Ethiopian context:** ETB; +251; EAT; Addis Ababa addressing; low-end Android; variable connectivity; Amharic. [CONFIRMED context + ASM operational]
- **No premature complexity; no microservices at start.** [DESIGN]
- **Documentation-only phase; no app code; no dependency installation.** [CONFIRMED]

---

## 17. Document conventions

- Money: integer minor units, `amountMinor`, ETB, 1 ETB = 100; no floats; rounding rule in `docs/BUSINESS_MODEL.md` §8.4 / `docs/DATABASE_DESIGN.md`.
- Times: ISO-8601 UTC; display Africa/Addis_Ababa.
- IDs: UUID; human numbers `orderNumber`, `subOrderNumber`, `sku`.
- "MVP / P1 / P2" priority. "[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]" labels. 

---

*End of PRD. See `docs/PRODUCT_SCOPE.md` for MVP scope.*
