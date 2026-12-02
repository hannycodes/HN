# HN — Business & Marketplace Model

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Phase 2. Consistent with `docs/PRD.md`, `docs/PRODUCT_SCOPE.md`, `docs/REQUIREMENTS.md`, `docs/USER_FLOWS.md`.
> **Labels:** **[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]**. **Assumptions are NOT facts.**
> **Hard rule [CONFIRMED]:** *No invented payment-provider capabilities. No escrow claim.* Money movement depends on a **licensed provider** + **legal/regulatory review**. **Not legal/financial advice.**

---

## 1. Marketplace model at a glance

- **Type:** **multi-vendor, multi-category** e-commerce marketplace. **[CONFIRMED]**
- **Name:** **HN** only. **[CONFIRMED]**
- **Geography:** launch **Ethiopia**, start **Addis Ababa**; expand later. **[CONFIRMED]**
- **Currency:** **ETB**; integer minor units; no multi-currency MVP. 
- **Categories:** platform-owned **taxonomy**; sellers list under categories; **many categories coexist under one platform**; cross-listing rules [DESIGN]; OQ-09. 
- **Catalog ownership:** sellers own their listings; HN owns platform, taxonomy, moderation, ranking; **seller data isolation**. 
- **Customer relationship:** HN is the **merchant of record toward the buyer** for the transaction *as a marketplace facilitator* **[ASSUMPTION — verify legal treatment]**; each **seller** is responsible for its own goods, fulfillment, and taxes on sales **[ASSUMPTION — verify]**; HN charges commission. *Exact legal structure = OQ-02/OQ-14; not asserted.*
- **Payments:** buyer pays HN once; HN reconciles + **pays sellers** via payouts; **provider-agnostic**; **no escrow**; **no invented provider capability**; licensed PSP; COD evaluated. 

---

## 2. Multi-vendor operations

**What multi-vendor means here [CONFIRMED]:** one platform; **many independent sellers**; each seller has its own **store**, **catalog**, **pricing**, **inventory**, **fulfillment**, **cancellations/refunds**, **payout account**, and **performance**; buyers can mix sellers in one cart; orders **split per seller**.

**Seller isolation [CONFIRMED]:** strict; seller sees only own store/products/stock/SubOrders/payouts/docs; no cross-seller data; admin separate. (`docs/SECURITY.md`.)

**Per-seller operations:**
- **Pricing:** seller sets price per SKU (ETB); HN does not set retail price; HN takes commission. 
- **Inventory:** seller-managed per SKU; no oversell; stock ledger. 
- **Fulfillment:** seller confirms & fulfills own SubOrder; delivery model OQ-06. 
- **Cancellation/refund/dispute:** per SubOrder; seller participates; admin oversight; payout adjusted. 
- **Payout:** per seller; net; schedule; account. 
- **Commission:** per SubOrder; rate may vary per seller/category. 

**Platform operations:** seller onboarding/verification; taxonomy; moderation; order splitting; payments orchestration; commission; payouts; disputes; support; trust & safety; analytics; compliance. 

**Seller roles [MVP single owner; P1 staff].** 

**Seller onboarding states + seller status:** see §4. 

**Performance / consequences [DESIGN + ASSUMPTION]:** on-time fulfillment, accurate stock, dispute rate affect seller standing; suspension; deferred public ratings. 

---

## 3. Multiple product categories under one platform

- **Single taxonomy**, multi-level (`Category` tree); seller picks correct leaf; **EN + AM** names; admin-managed; ordered; active. **[DESIGN]** OQ-09. 
- **Multi-category sellers:** a seller can list across many categories; a buyer can buy across many categories & sellers in one order. **[CONFIRMED]**
- **Multi-category order:** order splitting is by **seller**, not by category; a seller's items across categories in one SubOrder; shipping per seller. 
- **Cross-listing / duplicate:** seller shouldn't duplicate same SKU across categories [DESIGN]; platform de-dupes; moderation. 
- **Launch shape [DESIGN + ASSUMPTION]:** **capability** multi-category; **launch** with curated subset + seeded sellers (Addis Ababa); expand. *(Challenge: breadth vs supply; PRD §15.1.)*
- **Category-specific rules:** some categories prohibited or restricted (OQ-16; ASM-21); age-restricted deferred; per-category commission (§8). 

---

## 4. Seller onboarding & verification

**[CONFIRMED]** sellers must be **onboarded + verified** before listing. **Seller can't list until `ACTIVE`.** **No invented KYC provider; Fayda optional legal-gated.**

### 4.1 Onboarding flow
1. Register seller (link user). 2. Store profile. 3. Legal/business info. 4. Upload documents. 5. (Optional Fayda.) 6. Payout account. 7. Accept terms. 8. Submit. 9. Admin review. 10. Activate. 11. List.

### 4.2 Information collected [DESIGN; exact list OQ-08/ASM-12; legal-gated]
- **Legal name**, business type (individual / shop / PLC / etc.), registered name, store display name, contact +251, email, address (Addis Ababa / Ethiopia). 
- **Business registration:** commercial registration (MOTRI / eTrade) **[ASM]**, **trade license** **[ASM]**, **TIN** (Ministry of Revenue) **[ASM]**, **VAT registration certificate** if VAT-registered **[ASM-17]**. 
- **Owner identity:** ID; **Fayda 12-digit FIN optional** + Fayda eKYC **if permitted** (Ethiopian Digital ID Proclamation No. 1284/2023; NIDP; verify contract; **sensitive data**; **not assumed**; ASM-13). 
- **Payout:** bank account (name, bank, account no., proof) or mobile-money (provider, number) **[ASM-18]**; verified. 
- **Seller agreement** + terms accepted. 

### 4.3 Verification states & seller status
```
Verification: DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED | REJECTED | NEEDS_INFO
Seller:       PENDING_VERIFICATION → ACTIVE → SUSPENDED → CLOSED
```
- **Re-verification** on material change (legal name, ownership, payout account, TIN, etc.). 
- **Admin review**; notes; audit; secure doc access. 
- **Suspension/closure** blocks listing/selling; in-flight orders handled. 

### 4.4 What is NOT invented
- No claim HN uses a specific KYC/eKYC provider unless chosen + verified. **Fayda** usage = **[ASSUMPTION]** + **legal review**; not mandatory. No claim all sellers have Fayda. 

---

## 5. Product catalog

### 5.1 Model [DESIGN]
- **Store** (seller) → **Product** → **ProductVariant** (purchasable SKU). 
- Product: title EN/AM, description, **Category**, images, brand/condition, status. 
- **Variant**: **SKU** (unique per seller), attributes (size/color...), **price ETB**, compare-at, barcode optional, default; **inventory per variant**. 
- **Pricing**: seller-set; no floats; ETB minor units; price re-validated at checkout. 
- **Status**: `DRAFT → ACTIVE → ARCHIVED`; `OUT_OF_STOCK` derived; only `ACTIVE` + verified + in-stock searchable/buyable; **archive not hard-delete** (order history). 
- **Moderation**: admin; prohibited content; takedown/restore; reporting (OQ-10/OQ-16). *(Challenge: pre-publish vs post-publish; MVP recommend post-publish + takedown + verified sellers; OQ-10.)*
- **Media**: images; secure storage; CDN; alt; size limits. (OQ-22)

### 5.2 Catalog quality / anti-fraud [DESIGN + ASSUMPTION]
- Accurate stock; no oversell; no bait-and-switch; transparent totals; policy enforcement. 

---

## 6. Inventory

**[CONFIRMED] reliable inventory.** 

- **Per-SKU** `onHand`, `reserved`, `available = onHand - reserved`; **single location MVP** (ASM-22); **no negative available**. 
- **Atomic reservation at checkout**; **release** on cancel/timeout/failure; **commit** on confirm; **restore** on cancel/refund. 
- **DB transaction + row lock**; idempotent; concurrency-tested. 
- **Inventory ledger** append-only `StockMovement`; reason; actor; reconciliation. 
- **Adjustments** seller (+/-; reason); admin. Low-stock alert. 
- **No overselling** under concurrency. 
- **Multi-warehouse P2.** 

See `docs/DATABASE_DESIGN.md`, `docs/ARCHITECTURE.md`. 

---

## 7. Buyer shopping experience

- **Discovery:** home; category; **search** EN/AM; filters (category, price, seller, in-stock); sort. 
- **Product:** transparent ETB; variants; **accurate stock**; seller; delivery; return info. 
- **Cart:** **multi-seller**; grouped; totals; **split preview**; **re-validate**; persistent; offline-tolerant. 
- **Checkout:** contact + **Addis Ababa address (sub-city/kebele +251)**; per-seller delivery; payment; **clear total no hidden fees**; idempotent. 
- **Trust:** verified sellers; accurate listings; clear rules; **no escrow claim**; dispute path. (Reviews P1/P2.) 
- **Post-purchase:** tracking; notifications; cancel/refund/dispute. 
- **Mobile-first; EN/AM; variable connectivity.** 

---

## 8. Multi-seller carts & order splitting + payments & commission + payouts

### 8.1 Multi-seller cart → order splitting **[CONFIRMED]**
- Cart may contain items from **many sellers/categories**. 
- **One Order** (customer number) + **one payment** (whole total). 
- **Split → one SubOrder per seller**; per-SubOrder items/totals/shipping/tax/commission/status/fulfillment/cancellation/refund/payout. 
- **Per-seller shipping**; seller only sees own SubOrder. 
- Partial changes affect only that SubOrder. Order completes when all SubOrders terminal. 
- *(Single payment per order; per-seller payment + provider split **not assumed**.)*

### 8.2 Payments & transaction records **[CONFIRMED no invented capability; no escrow]**
**Abstract `PaymentProvider`.** Actual provider + methods = **OQ-01/ASM-06..09**; verify capability + legal. 

**Candidate methods in Ethiopia [ASM — verify with provider + legal; NOT asserted]:**
- **Mobile money** (e.g., licensed Ethiopian mobile-money issuers; verify). 
- **Bank transfer / bank wallet** (verify). 
- **COD (cash on delivery)** — platform logic; evaluate risk + remittance (ASM-10); not a provider capability. 
- **Card** (verify provider support; **no card data stored by HN**). 
- *Which are launch-enabled = MVP minimal (recommend one digital + COD evaluated); expand later.*

**Payment states [DESIGN]:** `PENDING → CAPTURED → PARTIALLY_REFUNDED/REFUNDED`, `FAILED`, `CANCELLED`. `AUTHORIZED`+`CAPTURED` split only if provider supports (**not assumed**). **COD:** captured on delivery + remittance. **No invented provider states.** 

**Transaction records [CONFIRMED]:** append-only `PaymentTransaction` per event (type `CHARGE/REFUND/PAYOUT/FEE/COD_REMITTANCE/ADJUSTMENT`, amount, currency, provider ids, status, raw, time); `Payment` summary; **idempotent webhooks** (verify signature; dedup); **reconciliation**; **no double-capture/refund**; **no PAN stored**. 

**Funds flow [NOT escrow]:**
> Customer pays HN (via licensed PSP or COD remittance) → HN records → HN **pays sellers** via **payout ledger**. **Whether HN holds funds, provider holds/split-pays, or a separate arrangement** = **OQ-02/ASM-09**, **legal + provider verified**. **No escrow is claimed.** 

### 8.3 Platform commissions **[DESIGN; rate OQ-05/ASM-19; tax OQ-14]**
- **What:** HN commission per **SubOrder**. 
- **Base:** **item subtotal** (sum of OrderItem line totals) **excluding shipping & taxes** [DESIGN]. (Verify policy.) 
- **Type:** **percentage** (basis points; e.g., rate to be set) + optional **per-order fixed** + optional **per-item fixed**; per **seller** override; per **category** override; platform default; **effective-dated**; admin-managed; **no hardcoded rate**. 
- **Rounding:** integer; **half-up** to minor unit; deterministic; per line then sum. 
- **Reversal:** on cancellation/refund/dispute-refund, **commission reversed pro-rata** on refunded amount. 
- **Shipping/tax:** not part of commission base [DESIGN]; shipping remitted to delivery; tax per OQ-14/ASM-17. 
- **Recording:** `Commission` per SubOrder; transparent to seller; no hidden fees. 
- **Tax on commission** [OQ-14]; seller VAT [ASM-17]. 

### 8.4 Money [CONFIRMED design]
- **ETB**; **integer minor units** (`amountMinor`; 1 ETB=100); **no floats**; exact totals; **half-up** rounding; shown total = charged total. 

### 8.5 Seller payouts **[DESIGN; schedule ASM-18/OQ-04; provider ASM-08; no escrow]**
- **Payout ledger** append-only; **balance derived**. 
- **Net** = sum(COMPLETED SubOrder net) − commission − refunds − adjustments; shipping/tax per rules. 
- **Eligible** after SubOrder `COMPLETED` + **dispute window** [ASM]; **blocked while disputed**. 
- **Schedule** batch (e.g., weekly) [ASM-18]; **minimum** [ASM]; **payout account**; **statement**. 
- **Execution:** **admin approves + records**; **provider payout API only if verified** (not assumed); **failure** handling; **no escrow**. 
- **COD** payout after remittance [ASM-10]. 
- **Refunds/cancellations reduce** payout; adjustments. 

### 8.6 Reconciliation
- Payment vs provider settlement; commission vs payout; stock; COD remittance; reports. 

---

## 9. Delivery & fulfillment + refunds/cancellations/disputes

### 9.1 Delivery & fulfillment **[DESIGN; model OQ-06; ASM-10/11]**
- **Fulfillment per SubOrder.** Seller confirms/prepares/ready/out-for-delivery/delivered. 
- **Model options [OQ-06]:** **seller self-delivery** vs **HN-coordinated** vs **3PL courier**; not asserted; MVP doesn't build a courier API. 
- **Addis Ababa first:** **delivery zones**; **cost** (flat/zone [ASM]); **ETA**; **per-seller shipping**. 
- **Shipping cost** clear; no hidden fees; included in total; **not commission base**. 
- **COD** [ASM-10]; proof of delivery; failed delivery → reschedule/cancel/refund. 
- **Shipment** record (carrier, tracking, status); no invented courier integration. 
- **SLA** [ASM-11]. Delivery windows P1/P2. 

### 9.2 Cancellations **[DESIGN; windows OQ-11; no escrow]**
- **Eligible:** buyer **pre-seller-confirmation** [DESIGN-default]; seller **pre-fulfillment** + reason; admin any. `PENDING_PAYMENT` auto-cancel + release [ASM]. 
- **Per-SubOrder**; partial-item [DESIGN]. 
- **Effects:** **restore stock**; **no/partial charge**; **refund if paid**; **commission reversed pro-rata**; **payout adjusted**; notify; **audit**; idempotent. 
- **COD:** no charge yet / stop collection; remittance adjust. 
- **Windows [OQ-11].** Post-delivery issues → **refund/dispute**, not cancellation. 

### 9.3 Refunds **[DESIGN; no invented provider capability; no escrow]**
- **Request** (buyer; reason; items/amount; evidence); **approval** (seller/admin); **execution** (admin; **provider refund if supported + verified**; record `PaymentTransaction`; **not assumed**). 
- **Full/partial**; status `REQUESTED→APPROVED→PROCESSING→COMPLETED/REJECTED/FAILED`. 
- **Effects:** `refundedMinor`; **commission reversed pro-rata**; **payout adjusted**; notify; audit. 
- **COD** refund mechanics [ASM-10]. **Refund destination** [DESIGN original method; verify provider]. 
- **No buyer-return-shipping logistics in MVP**; **return logistics P2** (OQ-13). 
- **Windows [OQ-11/12].** 

### 9.4 Disputes **[DESIGN; window OQ-12; admin adjudication; no escrow]**
- **Buyer opens** within window (non-delivery; wrong/not-as-described; damaged; etc.); reason; **evidence**; per SubOrder. 
- **Payout blocked** while disputed. Seller notified; **responds + evidence** within window. 
- **Admin adjudicates:** `REFUND_BUYER / RELEASE_SELLER / PARTIAL_REFUND`; notes; notify; audit; **commission + payout adjusted**. 
- Status `OPEN→SELLER_RESPONSE→UNDER_REVIEW→RESOLVED_*→CLOSED`. 
- **Consumer-protection obligations** [OQ-12/legal]. **No escrow**; dispute ≠ escrow hold, but payout can be blocked. *(We don't claim provider dispute/escrow features.)*

---

## 10. Ethiopia context (checked public sources 2026-12-02; **verify legally**; not facts for product)

| Area | Finding (source-checked) | Implication | Status |
|---|---|---|---|
| **Currency** | ETB; santim subdivision in law; not circulated. | ETB integer minor units ×100. | High confidence; verify rounding policy. |
| **VAT** | **15%** standard; no reduced rates; **VAT Proclamation No. 1341/2024** (in force 2024-08-21) + Regulation No. 570/2025; **compulsory registration at annual taxable turnover ETB 2,000,000** (voluntary ETB 1M+); below-threshold exempt; **digital services to Ethiopia at 15%**; exempt categories incl. essential basic food; exports zero-rated. (PwC Tax Summaries; gov gazette.) | **Sellers responsible for own VAT**; platform records tax; **tax treatment of marketplace commission/facilitation needs advisor**; whether HN must register/remit needs review; thresholds change. | **ASM-17/OQ-14; verify with tax advisor.** |
| **Business registration** | **MOTRI** (Ministry of Trade and Regional Integration; formerly MoTI); **eTrade** online; commercial registration + **trade license** (renewal cadence verify); **TIN** from **Ministry of Revenue**; **VAT registration** MoR. | Seller onboarding docs; verify exact requirements. | **ASM-12/OQ-08; verify legally.** |
| **Payments regulator** | **National Bank of Ethiopia (NBE)**; **National Payment System Proclamation No. 718/2011** (amended 1282/2023); **PII directive ONPS/09/2023 + ONPS/10/2025**; **Payment System Operator directive ONPS/02/2020** (gateway capital ETB 3M); **EthSwitch**; licensed **PIIs** incl. **telebirr** (Ethio telecom), **M-PESA** (Safaricom Ethiopia), **CBE Birr/CBE Retail** (CBE), etc.; licensed **PSPs/gateways** exist. | HN should **contract a licensed PSP**; **whether HN needs NBE authorization** = OQ-02; **no invented capability**; verify provider; **no escrow**. | **OQ-01/OQ-02; ASM-06..09; verify.** |
| **COD** | Common in Ethiopia; some gateways market COD/USSD; not a PSP capability per se. | Platform-implemented COD + remittance; evaluate. | **ASM-10; not assumed.** |
| **Fayda digital ID** | **Ethiopian Digital ID Proclamation No. 1284/2023**; **Fayda 12-digit FIN**; NIDP; **eKYC** for registered authentication partners; **OAuth2/OIDC (Fayda eSignet)**; Article 16 legal proof of identity; enrollment **voluntary now, possibly mandatory later**; sensitive biometric data; not everyone enrolled. | **Optional** verification channel; **not mandatory**; verify contract + legal + data handling; **not assumed**. | **ASM-13/OQ-08; verify.** |
| **Personal data protection** | **Personal Data Protection Proclamation No. 1321/2024** (in force 2024-07-24); lawful/fair/transparent; purpose; minimization; accuracy; storage limit; security; **data sovereignty / localization: personal data collected locally stored on Ethiopian servers**; cross-border sensitive transfer needs approval; sensitive data rules; consent; rights; **DPO**; supervisory authority (name verify; sources differ). | **Host personal data in Ethiopia** [verify provider region]; data minimization; rights; retention; **seller as separate controller** assessment; **no PII in logs**. | **ASM-14/NFR-034/OQ-15; verify provider + legal.** |
| **Consumer protection / content** | Consumer-protection obligations; prohibited goods; etc. [verify]. | Policy; moderation; dispute. | **OQ-16; verify legally.** |

**Sources checked 2026-12-02:** NBE payment register; National Payment System Proclamation 718/2011 + 1282/2023; ONPS/02/2020; ONPS/09/2023; ONPS/10/2025; telebirr; CBE Retail; Fayda (id.et / id.gov.et / Proclamation 1284/2023); **Personal Data Protection Proclamation No. 1321/2024** (Ministry of Justice / Negarit Gazeta); MOTRI/eTrade; VAT Proclamation No. 1341/2024 + Regulation 570/2025; PwC Tax Summaries Ethiopia; IMF Ethiopia tax paper; Grant Thornton. **Legal/regulatory facts are informational, not legal advice; verify current text + counsel before launch.**

---

## 11. Business assumptions needing validation (NOT facts)

Cross-ref `docs/PRD.md` §12. Validation method noted. 

| ID | Assumption | Validate by |
|---|---|---|
| ASM-01 | Buyer demand for unified multi-seller marketplace (Addis). | Research; pilot. |
| ASM-02 | Seller willingness/ability to onboard. | Pilot; interviews. |
| ASM-03 | Seller acceptance of commission + terms. | Contract; pilot. |
| ASM-04 | Sufficient verified seller supply + category coverage at launch. | Acquisition; audit. |
| ASM-05 | Demand ↔ supply; price competitiveness. | Pilot; data. |
| ASM-06 | Licensed PSP available & contractable. | Shortlist; legal; contract. |
| ASM-07 | Chosen method set drives conversion w/o excess risk. | Pilot; measure. |
| ASM-08 | Provider supports required ops (charge/refund/webhook/payout/settlement...). **Not assumed.** | Docs; contract; sandbox. |
| ASM-09 | Platform may receive + pay out; **no escrow**; licensing OK. | **Legal + NBE**; terms. |
| ASM-10 | COD viable + remittance. | Ops pilot. |
| ASM-11 | Delivery model meets SLA in Addis. | Pilot; quotes. |
| ASM-12 | Sellers have KYC docs; verification workable. | Pilot; legal. |
| ASM-13 | **Fayda eKYC** permitted + contractable + optional. | NIDP; legal. |
| ASM-14 | **Data localization** satisfiable (Ethiopia hosting; verify provider). | Provider; legal. |
| ASM-15 | EN+AM sufficient; no RTL. | Research. |
| ASM-16 | Low-end Android + variable data; PWA reach. | Research; perf. |
| ASM-17 | **VAT 15%**; responsibility; commission tax; registration. | **Tax advisor**. |
| ASM-18 | Payout schedule/min; method; provider payout. | Provider; legal; seller. |
| ASM-19 | Commission rate sustainable. | Unit econ; seller. |
| ASM-20 | SMS deliverability +251. | Provider test. |
| ASM-21 | Content policy; prohibited goods complete. | Legal. |
| ASM-22 | Single-location inventory MVP. | Seller needs. |
| ASM-23 | Build vs buy. | Analysis (build per task). |
| ASM-24 | Perf targets achievable. | Testing. |
| **BM-ASM-25** | HN's **legal treatment** (marketplace facilitator vs merchant of record; seller tax responsibility; who remits VAT; commission tax). | **Legal + tax**. |
| **BM-ASM-26** | **Funds flow & holding**: HN vs provider holding; payout timing; reserves; **no escrow**. | **Legal + NBE + provider**. |
| **BM-ASM-27** | **Commission base/rate** incl. shipping/tax treatment; fee pass-through; seller-paid vs buyer-paid. | Finance + seller + tax. |
| **BM-ASM-28** | **Dispute/refund liability** allocation; windows; consumer protection. | Legal + ops. |
| **BM-ASM-29** | **COD loss/return** economics. | Ops + finance. |
| **BM-ASM-30** | **Delivery cost** model; 3PL; zones; SLA. | Ops. |
| **BM-ASM-31** | **Seller churn/supply** risk; need seeding. | Ops. |
| **BM-ASM-32** | **Provider fees** passthrough vs absorbed. | Finance. |

---

## 12. Unit economics sketch **[ALL NUMBERS ARE PLACEHOLDERS/ASSUMPTIONS — NOT MEASURED]**

- **Revenue/order** ≈ commission % × item subtotal [rate TBD OQ-05]. 
- **Costs/order** ≈ payment provider fee [ASM-32] + SMS/email + delivery (seller/3PL/HN [OQ-06]) + support + COD risk [ASM-29] + reconciliation. 
- **Seller payout** = SubOrder net − commission. 
- **Contribution margin** = commission − (payment fee + ops + delivery-attributable + support + COD loss + dispute loss). **Not asserted profitable; validate.** 
- **Multi-seller note:** a single order may generate commission on multiple SubOrders; payment cost is per order; delivery per SubOrder. 

---

## 13. Critical review / challenges (working rule 5)

1. **No escrow** — correct; we don't claim it; funds-flow + licensing OQ-02. 2. **No invented PSP capability** — provider-agnostic; verify. 3. **Single payment + payout ledger vs per-seller split** — single simpler; per-seller needs provider split (not assumed). 4. **Commission-only vs other revenue** — start commission-only; validate. 5. **COD risk** — evaluate; caps; verify. 6. **Seller self-delivery vs 3PL** — OQ-06; SLA. 7. **Multi-category breadth vs supply** — launch curated. 8. **Fayda** — optional; legal-gated. 9. **VAT/tax** — get advisor; don't assert platform remits. 10. **Dispute/refund windows** — define; balance consumer protection + seller fairness; OQ-11/12. 11. **Payout timing** — align with funds availability + legal; ASM-18/OQ-02. 12. **Legal treatment** — BM-ASM-25; verify. 

---

## 14. Business rules (BR) index

See `docs/REQUIREMENTS.md` §2. Key: BR-01 verified to sell · BR-02 no oversell · BR-03 ETB integer exact · BR-04 order→SubOrder + isolation · BR-05 single payment + per-SubOrder commission/payout · BR-06 commission base + reversal · BR-07 cancel/refund effects · BR-08 payout timing/blocking · BR-09 no escrow/no invented · BR-10 idempotent + append-only · BR-11 RBAC + isolation + audit · BR-12 windows · BR-13 audit + privacy.

*End of BUSINESS_MODEL.*
