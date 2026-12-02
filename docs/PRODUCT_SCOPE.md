# HN — Product Scope (MVP vs Deferred)

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Consistent with `docs/PRD.md`. Labels: **[CONFIRMED]** given/locked · **[DESIGN]** derived · **[ASSUMPTION]** needs validation · **[OPEN QUESTION]** unresolved.

This document defines what is **in** the MVP, what is **deferred**, and the acceptance bar. It is the contract for "what we will and won't build first." Detailed requirements: `docs/REQUIREMENTS.md`. Journeys: `docs/USER_FLOWS.md`.

---

## 1. Scope principles

1. **MVP = smallest coherent marketplace that proves the loop**, not a feature-rich app. Prove: *verified seller lists → buyer finds → multi-seller cart → order split → pay → track → deliver → commission → payout → cancel/refund/dispute → admin oversight*, securely, reliably, mobile-first, bilingual, on variable internet.
2. **Capability ≠ launch breadth.** Build multi-category + multi-vendor capability; **launch** with a curated subset (see §4, challenge #1 in PRD §15.1).
3. **Don't build what can't be validated.** Payment specifics, delivery model, Fayda, commission rates are gated on external confirmation; design interfaces, defer hard integrations.
4. **No premature complexity**, no microservices, no invented provider capabilities, **no escrow**.
5. **Deferral ≠ rejection.** Deferred items are explicitly listed with a re-entry trigger.

---

## 2. Confirmed in-scope platform requirements (carry into every phase)

[CONFIRMED] multi-vendor · multi-category · Ethiopia/Addis Ababa · mobile-first · reliable under variable connectivity · secure RBAC · **seller data isolation** · reliable inventory & order transactions · maintainable/testable · future scalability without premature complexity · cancellation + refund + dispute · platform commission · transaction records · seller onboarding & verification · no invented payment capabilities · no escrow · name **HN**.

---

## 3. MVP — **IN SCOPE** (must ship)

### 3.1 Buyer
- Guest **browse**; **search** + filters (category, price, seller, availability) + sort; category navigation. (FR-040..FR-044)
- **Product page**: images, ETB price, variants/SKU, stock, seller info, delivery & return info. (FR-050..FR-053)
- **Multi-seller cart**: add/remove/qty; per-seller grouping; stock validation; persistent (guest + account); **price/stock re-check at checkout**. (FR-060..FR-066)
- **Checkout**: shipping address (Addis Ababa localized: sub-city, kebele; +251 phone); contact; **delivery method per seller**; **payment method** (set per OQ-01/ASM-07; **no invented provider capabilities**); order summary; **clear ETB total incl. shipping/tax**; **order-split preview per seller**; terms. (FR-070..FR-078)
- **Payment**: provider-agnostic; **payment success/failure**; order confirmation; retry; **no escrow**. (FR-080..FR-085)
- **Account** [DESIGN; OQ-07 guest variant]: register/login (email/phone + password; OTP [ASM-20]); profile; saved addresses; **EN/AM**; notification prefs; password reset. (FR-010..FR-022)
- **Guest checkout** [DESIGN; OQ-07]. 
- **Order tracking**: Order + per-seller **SubOrder** timeline; status; notifications; order history. (FR-100..FR-105)
- **Cancellation**: buyer cancel within rules (pre-seller-confirmation; specific states); admin cancel. (FR-110..FR-112; rules `docs/BUSINESS_MODEL.md` §9)
- **Refund request** + tracking; admin-processed refunds. (FR-115..FR-119; **no buyer-self-service return shipping in MVP**)
- **Dispute**: open after delivery/non-delivery within window; evidence; seller response; **admin adjudication**; effect on payout. (FR-120..FR-124; `docs/BUSINESS_MODEL.md` §9.4)
- **Notifications**: in-app + **SMS** + email; order events; **EN/AM**. (FR-330..FR-338; ASM-20)

### 3.2 Seller
- **Onboarding**: seller registration; legal/business info; **documents** (commercial registration/trade license; TIN; VAT cert if registered; ID; proof; **Fayda optional, legal-gated** ASM-13); **payout account** (bank / mobile money ASM-18); store profile; **terms**; **admin verification** before activation; verification states; re-verification on material change. (FR-150..FR-162; `docs/BUSINESS_MODEL.md` §4) — **seller can't list until verified + active.**
- **Store**: store name/slug; profile; logo; contact; (no custom storefront theme). 
- **Catalog**: **category** selection (platform taxonomy; [OQ-09]); product create/edit; **variants + SKU**; **images**; pricing ETB; draft/active/archive; **moderation** [OQ-10]. (FR-170..FR-185)
- **Inventory**: per-SKU stock; **single location** [ASM-22]; adjust +/-; low-stock threshold; **stock ledger**; no oversell; reserved vs on-hand. (FR-180..FR-185; `docs/DATABASE_DESIGN.md`)
- **Orders**: per-seller **SubOrder** inbox; **confirm**; prepare; ready; out-for-delivery; delivered; **cancel** (with reason; triggers refund); filters; notifications. (FR-190..FR-201) — seller sees **only own SubOrders** (seller isolation).
- **Fulfillment**: mark stages; (delivery coordination per OQ-06; no own courier API built). 
- **Payouts**: commission transparency; per-SubOrder net; payout schedule; history; statement; payout account; **no escrow**; no MVP automated provider payout unless verified (admin executes; ASM-18/OQ-04). (FR-210..FR-218; `docs/BUSINESS_MODEL.md` §8)
- **Disputes**: view; respond; evidence; accept; admin outcome. (FR-120..FR-124)
- **Seller analytics (basic)**: sales, SubOrders, commission, payout. **P1.**

### 3.3 Administrator
- **Seller verification**: review docs; approve/reject/needs-info; suspend/reactivate/close; re-verification. (FR-250..FR-258)
- **Catalog moderation**: review; approve/reject; takedown; restore; prohibited content. (FR-260..FR-268; OQ-10/OQ-16)
- **Category management**: create/edit; order; activate. (OQ-09)
- **Order oversight**: view all; timeline; **manual cancellation**; **refund execution**; **dispute adjudication**; payout blocking. (FR-270..FR-285)
- **Payouts**: review; approve; mark paid; record reference; failure; seller balances; **no escrow**. (FR-290..FR-300; OQ-04)
- **Commission config**: platform rate; per-seller; per-category; effective dating. (OQ-05)
- **User management**: view; suspend; roles. (FR-310..FR-322)
- **Audit log**: security & sensitive actions. 
- **Platform settings**: delivery zones/shipping; payment methods; locale; content. 
- **Analytics/reporting (basic)**: GMV, orders, sellers, refunds, disputes, commission. **P1.**

### 3.4 Platform / non-functional (MVP)
- **RBAC** buyer/seller/admin + **seller data isolation**; secure auth; rate limiting; audit. (`docs/SECURITY.md`)
- **Reliable inventory + order transactions**: atomic; **no oversell**; **idempotent checkout**; **idempotent payment webhooks**; reconciliation. 
- **Idempotency-Key** on mutations; safe retry. 
- **Mobile-first** responsive; **PWA**; touch; low-bandwidth; **offline-tolerant** cart; retry; EN/AM; ETB; +251; Africa/Addis_Ababa. (NFR-010..NFR-016; see `docs/REQUIREMENTS.md` NFR)
- **Performance budgets** (targets, to verify; NFR); **WCAG 2.2 AA aspiration**; 
- **Observability**: logs, metrics, traces, health; **backups**; 
- **i18n**; **media** storage; **search** (Postgres FTS MVP); 
- **Provider-agnostic payments**; **COD evaluation**; **no escrow**; **no invented capabilities**. 
- **Maintainable/testable**: test pyramid; modular monolith; typed; lint; CI. (NOT required in this phase to write tests, but architecture must allow.)

---

## 4. Launch shape (Addis Ababa MVP) [DESIGN + ASSUMPTION]

- **Geography:** Addis Ababa only at launch; **delivery zones** within city; **COD** evaluated; expand Ethiopia later. 
- **Categories:** **curated subset** at launch + full taxonomy capability; seeded verified sellers. (OQ-09; challenge #1.)
- **Payment:** **MVP minimal method set** pending OQ-01; provider-agnostic; no invented capability; no escrow. 
- **Sellers:** invited/vetted pilot → open onboarding with verification. [ASSUMPTION ASM-02/ASM-04]
- **Languages:** EN + AM. 

---

## 5. DEFERRED (explicitly out of MVP; re-entry triggers)

### Phase P1 (soon after MVP)
- **Reviews & ratings** + seller rating + moderation. *(Challenge noted; deferred for trust bootstrapping; OQ-20.)*
- **Wishlist / saved items.** 
- **Reorder.** 
- **Seller analytics** (richer). 
- **Admin analytics/reporting** (richer). 
- **Seller staff / team accounts** + granular seller RBAC. (OQ-19)
- **Payout automation** (provider payout API) if verified. (OQ-04/ASM-08/ASM-18)
- **Reconciliation automation** + accounting exports + invoicing. (OQ-24)
- **Coupon / discount codes**; seller promotions. 
- **Saved payment methods** (if provider-safe). 
- **Order messaging** buyer↔seller in-app; support agent role. (OQ-17)
- **Amharic content** + translation workflow; deeper localization. (OQ-18)
- **Search engine** (OpenSearch/Meilisearch) for better relevance/Amharic. (OQ-21)
- **Notification templates** + prefs granularity. 

### Phase P2 / future
- **Escrow** — **not built; not claimed.** Requires legal + provider; explicitly out. 
- **Multi-warehouse** per seller; inventory transfers; reservations across locations. (ASM-22)
- **Return logistics** (buyer-shipped returns; return windows; restocking; return shipping payer). (OQ-13) MVP refunds happen without buyer-return-shipping logistics.
- **Multi-currency**; cross-border; international shipping. 
- **Recommendations / "you may like".** 
- **"HN wallet" / store credit / loyalty / rewards.** 
- **Seller-funded ads / promoted listings.** 
- **Subscription sellers**; recurring billing; subscription commerce. 
- **B2B / wholesale / tiered pricing / min-order.** 
- **Auctions; digital goods; services/bookings; rentals.** 
- **Custom storefronts / seller themes / storefront builder.** 
- **Native mobile apps** (iOS/Android) — PWA first; revisit. 
- **POS / hardware / in-store.** 
- **Marketplace-to-marketplace / public seller API / channel sync.** 
- **Multi-country / multi-language beyond EN+AM / RTL.** 
- **Advanced fraud/risk engine; machine-learning moderation.** 
- **Seller financing / buy-now-pay-later; lending.** 
- **Microservices / event-driven decomposition** (extraction points noted in `docs/ARCHITECTURE.md`). 
- **Multi-region active-active; read replicas; sharding** (scaling path noted). 

### Explicitly NOT building (confirmed)
- **No escrow.** **No invented payment-provider capabilities.** No claim of provider split-payments/payouts unless verified. No custom payment rails. No HN-issued cards/wallet (P2 "HN wallet" deferred). No application code in this phase.

---

## 6. MVP acceptance criteria (launch readiness)

MVP is "done" when, on a **low-end Android + slow/intermittent connection**, in **EN or AM**:

1. An admin can **verify & activate a seller** (docs reviewed); unverified sellers **cannot** list. 
2. A verified seller can create a **multi-category** product with **variant + SKU + image + ETB price + stock**; set **availability**; see **no overselling**. 
3. A buyer can **search/filter**, open a product, see **accurate stock + clear total**, add items from **≥2 sellers** to one cart. 
4. At checkout, buyer sees **order-split per seller**, enters **Addis Ababa address + +251 phone**, picks **delivery + payment**, and pays; **price/stock re-validated**; **order created + split into SubOrders**; **single idempotent payment**; **no double-charge**. 
5. **Payment success/failure** handled; **transaction recorded**; **no escrow claimed**; provider-agnostic. 
6. Each seller sees **only their SubOrder**; can **confirm → prepare → ready → out-for-delivery → delivered**; buyer gets **notifications**; **order tracking** works. 
7. **Commission** computed per SubOrder; **seller payout** = net; payout **computed & recorded**; admin can **approve/execute** payout (or record manual payout); **no escrow**. 
8. **Cancellation** (buyer pre-confirmation; seller pre-fulfillment; admin) works; stock restored; commission reversed; **refund** path works (admin-processed; payout adjusted); **no oversell/refund error**. 
9. **Dispute** can be opened; seller responds; **admin adjudicates**; outcome applied; payout blocked while disputed. 
10. **Seller data isolation**: seller A cannot read/write seller B data (verified by tests). 
11. **Reliability**: inventory + order transactions atomic; **idempotent checkout + webhooks**; reconciliation possible; **no double-fulfill**. 
12. **Security**: RBAC; secure auth; sessions; secrets; audit; OWASP basics. 
13. **Mobile-first + variable connectivity**; PWA; retry; offline cart; low-bandwidth. 
14. **Bilingual EN + AM**; ETB; +251; Africa/Addis_Ababa. 
15. Docs consistent; another team can implement. *(This phase's bar.)*

---

## 7. Scope boundaries (what HN is NOT in MVP)

Not a custom-storefront SaaS; not a single-vertical app; not B2B; not a payment processor/issuer (**uses a licensed PSP; no escrow**); not a logistics company (may **coordinate** delivery; not necessarily own fleet; OQ-06); not a tax authority (records tax; doesn't file); not a lender; not a digital-goods marketplace; not a reviews-first social network.

---

## 8. Dependencies & external prerequisites (to close before/at implementation)

1. **Legal/regulatory review** (payments/NBE; **Personal Data Protection No. 1321/2024** + localization; tax/VAT/MoR + MOTRI; consumer protection; content). 
2. **Payment provider** selection + contract + sandbox + verified capabilities; **funds-flow/licensing**. (OQ-01/OQ-02; ASM-06..09.) 
3. **Payout method** + provider; banking. (OQ-04.) 
4. **Delivery model** + zones + courier; COD remittance. (OQ-06; ASM-10/11.) 
5. **SMS provider**; **media storage**; **hosting region** (data localization). (ASM-20; OQ-22/23.) 
6. **Seller verification** process + legal docs; **Fayda** decision. (OQ-08; ASM-12/13.) 
7. **Commission** decision. (OQ-05.) 
8. **Tax** responsibility. (OQ-14.) 
9. **Category taxonomy**. (OQ-09.) 
10. **Policies**: terms, seller agreement, privacy, prohibited goods, dispute policy, refund policy. (OQ-16.)

---

## 9. Change control

Scope changes require explicit decision + doc update; assumptions → confirmed requires evidence; deferred items move to P1/P2 with trigger; no silent scope creep. Keep all docs consistent (working rule 6).

---

*End of PRODUCT_SCOPE. See `docs/REQUIREMENTS.md` for testable requirements.*
