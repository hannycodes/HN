# HN — Roadmap

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Phase 3. Consistent with `docs/PRODUCT_SCOPE.md`, `docs/ARCHITECTURE.md`, `docs/REQUIREMENTS.md`, `docs/BUSINESS_MODEL.md`. **No application code; this phase ends with documentation.** Labels **[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]**.

**Guiding:** build the proven marketplace loop first; **no premature complexity**; validate assumptions; close external gates early; ship MVP; iterate. **No invented payment capability; no escrow.**

---

## 1. Phase overview

```mermaid
flowchart LR
    P0[Phase 0\nDiscovery & validation\n+ legal/payment/delivery gates] --> P1[Phase 1\nFoundation\nplatform scaffolding* + security + i18n + CI]
    P1 --> P2[Phase 2\nSeller onboarding\n+ verification + isolation]
    P2 --> P3[Phase 3\nCatalog + inventory\n+ moderation + search]
    P3 --> P4[Phase 4\nCart + checkout\n+ order splitting + inventory atomicity]
    P4 --> P5[Phase 5\nPayments\nprovider + COD + transactions + reconciliation]
    P5 --> P6[Phase 6\nFulfillment + notifications\n+ order tracking]
    P6 --> P7[Phase 7\nCommissions + payouts\nno escrow]
    P7 --> P8[Phase 8\nCancellation + refunds + disputes\nadmin]
    P8 --> P9[Phase 9\nAdmin + hardening + launch\nAddis Ababa MVP]
    P9 --> P10[Phase 10+\nP1 then P2 scale\nreviews, payout automation, returns,\nsearch engine, native, multi-warehouse,\nextraction...]
```
*(*Scaffolding at implementation time; **not in this documentation-only phase**.)*

---

## 2. **CURRENT PHASE — Product discovery & documentation** [CONFIRMED task]

**Done in this phase (no code):** inspected empty repo; produced & cross-linked:
`docs/PRD.md`, `docs/PRODUCT_SCOPE.md`, `docs/USER_FLOWS.md`, `docs/REQUIREMENTS.md`, `docs/BUSINESS_MODEL.md`, `docs/ARCHITECTURE.md`, `docs/DATABASE_DESIGN.md`, `docs/API_DESIGN.md`, `docs/SECURITY.md`, `docs/ROADMAP.md`. Separated **confirmed / design / assumption / open question**; no invented payment capability; **no escrow**; challenges recorded. 

**Next:** **Phase 0** + implementation planning (after sign-off).

---

## 3. Phase 0 — Discovery & validation + external gates (before/at implementation start)

**Goal:** convert key **assumptions → confirmed**; **close legal/payment/delivery gates**. **No code until blockers cleared.**

- **Product validation:** buyer + seller interviews (Addis); demand↔supply; category set; pricing; **commission (OQ-05)**; pilot sellers. (ASM-01..05, ASM-19, ASM-31.)
- **Legal/regulatory [verify; not legal advice]:** **payments/NBE funds-flow & licensing (OQ-02)**; **no escrow confirm (OQ-03)**; **Personal Data Protection No. 1321/2024 + localization (OQ-15/ASM-14)**; **tax/VAT + commission + MoR/MOTRI (OQ-14/ASM-17)**; **seller onboarding legal (OQ-08)**; **consumer protection + prohibited goods (OQ-16)**; **content/IP**; **terms/privacy/seller agreement/refund/dispute policy**; **Fayda (ASM-13)**. 
- **Payments [OQ-01/ASM-06..09]:** shortlist **licensed PSP**; verify capabilities (methods, refunds, webhooks, payouts, settlement, fees; **not assumed**); contract; **sandbox**; **COD** evaluate (ASM-10); **no invented capability; no escrow**. 
- **Payouts [OQ-04/ASM-18]:** method; schedule; min; provider. 
- **Delivery [OQ-06/ASM-10/11]:** model; zones; cost; COD; SLA; courier; remittance. 
- **Operations:** seller verification process; support; moderation policy; reconciliation; incident. 
- **Data localization [OQ-23]:** hosting provider region Ethiopia; verify. 
- **Taxonomy [OQ-09].** 
- **Performance/locale targets [ASM-24/OQ-18].** 

**Exit criteria:** named PSP + verified capability list (or COD-only fallback decision); legal sign-off on payments/data/tax/seller docs; delivery model; commission; taxonomy; localization; policies; **no escrow** confirmed.

---

## 4. Phase 1 — Foundation *(implementation; after Phase 0)*

- **Modular monolith** scaffold; **React+TS+Vite+Tailwind PWA**; **NestJS**; **PostgreSQL+Prisma**; **OpenAPI**; **env/secrets**; **Docker**; **CI**; **lint/typecheck/test**; **structured logging/observability**; **health**. 
- **i18n EN/AM**; **ETB** integer money; **Africa/Addis_Ababa**; **+251**; **Addis Ababa addressing**. 
- **Auth + RBAC + seller isolation (+RLS)**; **secure sessions**; **OTP**; **audit**; **rate limit**; **OWASP**. 
- **Core schema + migrations**; **append-only financials**; **idempotency**; **outbox**. 
- **Design system**; mobile-first; **PWA offline cart**; **media storage + CDN**. 
**Exit:** app boots; auth/RBAC/isolation; schema; CI green. *(Not part of this doc phase.)*

## 5. Phase 2 — Seller onboarding & verification + isolation

- Seller register/store; documents (secure); payout account; terms; **submit**; **admin review**; **ACTIVE** gating; **re-verification**; **suspension**; **Fayda optional**. **Isolation.** 

## 6. Phase 3 — Catalog & inventory

- Categories (admin); product + **variants + SKU**; images; pricing ETB; status; **moderation**; **per-SKU inventory**; **single location**; **atomic stock**; **ledger**; **low-stock**; **no oversell**; **search** (Postgres FTS). 

## 7. Phase 4 — Cart, checkout, order splitting, reliable transactions

- **Multi-seller cart**; persistence; re-validate; **checkout quote**; **atomic reserve**; **one Order → per-seller SubOrders**; **idempotent checkout**; **state machine**; **per-seller shipping**; **order events**. 

## 8. Phase 5 — Payments

- **PaymentProvider abstraction**; **chosen PSP** (Phase 0); **MVP method(s) + COD**; **signed idempotent webhooks**; `Payment`+`PaymentTransaction`; **payment states**; **retry**; **reconciliation**; **no PAN**; **no invented capability; no escrow**; **refund** path. 

## 9. Phase 6 — Fulfillment & notifications

- SubOrder fulfillment states; seller actions; **Shipment**; per-seller; **delivery**; **proof**; **COD remittance [ASM-10]**; **notifications in-app+SMS+email EN/AM**; **tracking**. 

## 10. Phase 7 — Commissions & payouts (no escrow)

- **CommissionRule** (platform/seller/category; effective-dated); per-SubOrder `Commission`; base excl shipping/tax; **pro-rata reversal**; **payout ledger**; net; timing + dispute window; **admin approve + execute**; provider payout if verified; **no escrow**; statements; reconciliation. 

## 11. Phase 8 — Cancellation, refunds & disputes + admin

- **Cancellation** rules; stock restore; commission reversal; **refund** (approve+execute; partial/full); **provider refund if verified**; **dispute** (evidence; seller response; **admin adjudication**; payout block); **admin tools** (verification, moderation, order, refund, dispute, payout, commission, users, audit, settings, basic reports). 

## 12. Phase 9 — Admin, hardening & **Addis Ababa MVP launch**

- Full admin; **hardening** (security review; **isolation tests**; **concurrency tests**; **perf on 3G/low-end**; **a11y**; **i18n completeness**; **backups/PITR**; **observability**; **reconciliation**; **load test**); **pilot**; seeded sellers + curated categories; **launch**; **support**; **ops runbooks**. **MVP acceptance `docs/PRODUCT_SCOPE.md` §6.** 

## 13. Phase 10+ — P1 then P2 (deferred; `docs/PRODUCT_SCOPE.md` §5)

**P1:** reviews/ratings; wishlist; reorder; richer seller/admin analytics; **payout automation**; reconciliation automation + invoicing + exports; discounts; saved payment; **seller staff**; order/support messaging; support agent; **Amharic content**; **search engine**; **notification templates**; **multi-warehouse prep**. 
**P2:** **return logistics**; **multi-warehouse**; **multi-currency/cross-border**; recommendations; **HN wallet/loyalty**; **promoted ads**; **subscriptions**; **B2B**; **digital goods/services**; **custom storefronts**; **native apps**; **POS**; **public seller API**; **advanced fraud/ML**; **microservice extraction**; **multi-region**; **CQRS/read models**. 
**Never (MVP):** **escrow** (not claimed); invented provider capabilities; custom payment rails. 

**Scalability path** `docs/ARCHITECTURE.md` §11. **No premature.** 

---

## 14. Milestones & success per phase (tie to `docs/PRD.md` §11)

- Phase 0: gates closed; assumptions→confirmed. 
- Phase 1: foundation + isolation + CI. 
- Phase 2: seller activation rate. 
- Phase 3: listings; no oversell; moderation. 
- Phase 4: multi-seller order split; no double; atomic. 
- Phase 5: payment success; reconciliation; no double-charge. 
- Phase 6: on-time fulfillment; tracking; SMS. 
- Phase 7: commission accuracy; payout timeliness; no escrow. 
- Phase 8: cancel/refund/dispute correctness; audit. 
- Phase 9: **MVP acceptance**; launch; KPIs baseline. 

---

## 15. Risks & mitigations

Payment/provider + licensing; **no escrow**; funds-flow; COD; tax/VAT; data localization + PDP; seller supply/quality; oversell/transaction bugs; dispute/refund complexity; fraud; regulatory; over-engineering; PWA vs native; Amharic scope; PSP webhook reliability. (`docs/PRD.md` §14; `docs/BUSINESS_MODEL.md`.) 

---

## 16. Recommended next steps (post-documentation)

1. **Review & sign off** this doc set; resolve **open questions** `docs/PRD.md` §13. 
2. **Phase 0** validation + **legal/payment/tax/data/delivery** gates. 
3. **Name PSP + verify capabilities** (no invented; sandbox); **COD** decision; **no escrow**. 
4. **Decide commission, payout, delivery, tax, verification policies.** 
5. **Pilot sellers + curated categories + localization + policies.** 
6. **Implementation planning**; then **Phase 1** (scaffolding) — *not in this phase.* 

*End of ROADMAP.*
