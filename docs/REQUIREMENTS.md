# HN — Requirements (Functional & Non-Functional)

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Consistent with `docs/PRD.md`, `docs/PRODUCT_SCOPE.md`, `docs/USER_FLOWS.md`, `docs/BUSINESS_MODEL.md`. 
> **Priority:** **MVP** / **P1** / **P2** (per `docs/PRODUCT_SCOPE.md`). **Labels:** **[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]**.
> **ID scheme:** `FR-###` functional · `NFR-###` non-functional · `BR-###` business rule (see `docs/BUSINESS_MODEL.md`) · `ASM-###` · `OQ-###`.
> Money: integer minor units `amountMinor`, ETB. Requirements are testable; acceptance notes included. *(No tests written in this phase; structure must allow testing.)*

---

## 0. Conventions & cross-cutting

- **Roles:** `buyer`, `seller`, `admin`. Seller isolation enforced everywhere. 
- **AuthN/Z** on all non-public endpoints; **RBAC**; **seller scoping**; **CSRF/session** safety. (`docs/SECURITY.md`)
- **Idempotency** on all state-changing requests (`Idempotency-Key`) + webhook dedup. 
- **Validation** server-side (and client-side UX); reject unknown fields; sanitize. 
- **Timestamps** UTC; display Africa/Addis_Ababa; **i18n EN/AM**; **ETB**; **+251**; **Addis Ababa addressing**. 
- **Errors:** structured; no internal leakage; retryable flag. 
- **Audit** on sensitive actions. 
- **No invented payment capabilities; no escrow.** 

---

## 1. Functional requirements

### 1.1 Identity & access (`identity`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-010 | Users can register with email or +251 phone and password. | MVP | Validates format; unique; secure hashing. |
| FR-011 | Users can log in; receive short-lived access + rotating refresh token; log out; session invalidation. | MVP | Token rotation; revocation. |
| FR-012 | **OTP** verification for phone (and/or email) [DESIGN; ASM-20]. | MVP/P1 | OTP rate-limited; expiring. |
| FR-013 | Password reset via email/phone. | MVP | Time-limited token; no enumeration. |
| FR-014 | Account roles `buyer`/`seller`/`admin`; a user may be buyer + seller. | MVP | RBAC enforced server-side. |
| FR-015 | Profile management (name, contact, locale EN/AM, timezone default Africa/Addis_Ababa). | MVP | Self-service. |
| FR-016 | Saved shipping addresses (incl. sub-city, kebele; +251; default). | MVP | CRUD; ownership. |
| FR-017 | Notification preferences. | MVP | Per channel/event. |
| FR-018 | Account suspension/reactivation (admin). | MVP | Blocks access; audit. |
| FR-019 | **Seller data isolation**: seller can only access own store/products/suborders/payouts/docs. | MVP | Automated isolation tests. |
| FR-020 | Admin can view/manage any user/seller; all actions audit-logged. | MVP | RBAC `admin`. |
| FR-021 | MFA for admin (and seller payout) **[recommended; OQ]**. | P1 | TOTP. |
| FR-022 | Guest browsing + **guest checkout [DESIGN; OQ-07]**; guest order lookup [DESIGN]. | MVP | No account needed to buy. |

### 1.2 Seller onboarding & verification (`sellers`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-150 | Seller can register a seller profile linked to user. | MVP | One seller per user MVP; staff P1. |
| FR-151 | Seller provides legal name, business type, contact, +251 phone, address. | MVP | Required fields. |
| FR-152 | Store: display name, slug (unique), profile, logo, contact. | MVP | Slug safe; no impersonation. |
| FR-153 | Seller uploads verification documents (commercial registration/trade license; TIN; VAT cert if registered; ID; proof; **Fayda optional legal-gated** ASM-13). | MVP | Secure storage; access-controlled; **not public**. |
| FR-154 | Seller adds payout account (bank or mobile money ASM-18); verified. | MVP | Stored securely; masked. |
| FR-155 | Seller accepts seller terms/agreement. | MVP | Recorded. |
| FR-156 | Seller submits for verification; **cannot list until `ACTIVE`**. | MVP | Status gating. |
| FR-157 | Verification states `DRAFT→SUBMITTED→UNDER_REVIEW→APPROVED/REJECTED/NEEDS_INFO`. | MVP | Admin actions. |
| FR-158 | Seller status `PENDING_VERIFICATION→ACTIVE→SUSPENDED→CLOSED`. | MVP | Enforced. |
| FR-159 | **Re-verification** on material change (legal name, payout account, ownership); re-review. | MVP/P1 | Admin. |
| FR-160 | Admin verification workflow (FR-250..FR-258). | MVP | Queue; notes; audit. |
| FR-161 | Seller verification documents retention + **data localization** (ASM-14/OQ-15). | MVP | Secure; retention policy. |
| FR-162 | Seller can update store/payout; changes that need re-verification flagged. | MVP | Admin notified. |

### 1.3 Catalog & inventory (`catalog`, `inventory`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-170 | Seller creates product: title (EN/AM), description, **category** (platform taxonomy; OQ-09), images, brand/condition optional. | MVP | Validation. |
| FR-171 | Product status `DRAFT→ACTIVE→ARCHIVED` (+ `OUT_OF_STOCK` derived); only `ACTIVE`+verified seller buyable. | MVP | State enforced. |
| FR-172 | **ProductVariant**: purchasable unit; **SKU** (unique per seller); attributes (size/color...); **price ETB**; compare-at optional; default variant. | MVP | Price integer minor. |
| FR-173 | **Images** per product/variant; alt text; ordering; **media storage**; size limits; validation. (OQ-22) | MVP | Secure upload; CDN. |
| FR-174 | **Inventory per SKU**; **single location** MVP (ASM-22); `onHand`, `reserved`, `available`; low-stock threshold. | MVP | `available = onHand - reserved`. |
| FR-175 | **No overselling**: stock validated + **atomically reserved** at checkout; released on cancel/timeout; committed on confirm. | MVP | Concurrency tests; `SELECT FOR UPDATE`; no negative available. |
| FR-176 | Stock adjustments (+/-, reason); **inventory ledger** append-only; admin can adjust. | MVP | Audit; reconciliation. |
| FR-177 | **Admin moderation**: review; approve/reject; **takedown**; restore; prohibited content; reporting (OQ-10/OQ-16). | MVP | Policy; audit. |
| FR-178 | **Category management** (admin): tree; EN/AM; order; active. (OQ-09) | MVP | Seller picks leaf. |
| FR-179 | Seller can only manage **own** products/inventory. | MVP | Isolation. |
| FR-180 | Price changes reflected; checkout re-validates price/stock. | MVP | No stale pricing. |
| FR-181 | Searchable only when `ACTIVE`, verified seller, in-stock info. | MVP | Index. |
| FR-182 | Product deletion → archive (not hard delete) to preserve order history. | MVP | Referential integrity. |
| FR-183 | Bulk import (CSV) **P1**; product variants bulk **P1**. | P1 | Validation. |
| FR-184 | Multi-warehouse **P2**. | P2 | — |
| FR-185 | Reviews/ratings **P1/P2** (OQ-20). | P2 | — |

### 1.4 Search & discovery (`search`, `catalog`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-040 | Keyword search over title/description/seller/category; **EN + AM**; typo-tolerant baseline. (OQ-21) | MVP | Relevance; Postgres FTS MVP. |
| FR-041 | Filters: category, price range, seller, in-stock; **sort**: relevance/price/newest. | MVP | Combinable. |
| FR-042 | Category browse; home featured (curated). | MVP | — |
| FR-043 | Pagination; mobile-first; fast on low bandwidth. | MVP | Cursor/offset. |
| FR-044 | Only `ACTIVE` verified products returned. | MVP | — |

### 1.5 Product page (`catalog`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-050 | Show images, title EN/AM, ETB price, variants, **stock**, seller store + verified badge, delivery info, return/cancellation info. | MVP | Accurate. |
| FR-051 | Variant selection maps to SKU + price + stock. | MVP | — |
| FR-052 | Add to cart qty with stock limit; clear feedback. | MVP | No oversell. |
| FR-053 | Seller store link; store info. | MVP | — |

### 1.6 Cart (`cart`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-060 | **Multi-seller cart**; grouped by seller; across categories. | MVP | — |
| FR-061 | Add/remove; quantity; stock cap; clear invalid items. | MVP | — |
| FR-062 | Persistent: guest (session) + account; survives reload; **offline-tolerant** local persistence [DESIGN]. | MVP | Merge on login. |
| FR-063 | Per-seller subtotals + grand total preview (shipping/tax shown). | MVP | ETB. |
| FR-064 | **Re-validate price + stock at checkout**; surface changes; block out-of-stock. | MVP | — |
| FR-065 | **Multi-seller order-split preview** at checkout. | MVP | Per SubOrder. |
| FR-066 | Cart expiry [DESIGN]; reserved not held until checkout. | MVP | Reservation at checkout. |

### 1.7 Checkout & order creation (`checkout`, `orders`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-070 | Collect contact (name, +251 phone, email) + **shipping address** (sub-city, kebele, Addis Ababa, landmark/notes). | MVP | Validated. |
| FR-071 | **Delivery method per seller/SubOrder**; cost; ETA. (OQ-06) | MVP | Per-seller shipping. |
| FR-072 | **Payment method** selection; provider-agnostic; set per OQ-01; **no invented capability**; COD evaluated. | MVP | — |
| FR-073 | Clear **ETB total** incl. per-seller shipping + tax; **order-split preview**; terms. | MVP | No hidden fees. |
| FR-074 | **Re-validate** price + stock; block/require re-confirm. | MVP | Atomic. |
| FR-075 | **Idempotent checkout**: `Idempotency-Key`; no double-order/double-charge. | MVP | DB unique; tests. |
| FR-076 | On placement create **Order + per-seller SubOrders + OrderItems**; snapshot prices/titles/SKU. | MVP | Immutable snapshot. |
| FR-077 | **Atomically reserve stock**; release on failure/cancel; commit on confirm. | MVP | Transaction; no oversell. |
| FR-078 | Order number; confirmation; notification. | MVP | — |
| FR-079 | Payment window for `PENDING_PAYMENT`; auto-cancel + release [ASM]. | MVP | — |

### 1.8 Payments & transaction records (`payments`) — MVP

*(No invented provider capabilities; no escrow. `docs/BUSINESS_MODEL.md` §7.)*

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-080 | **Provider-agnostic PaymentProvider**; **single payment per Order**; MVP method(s) per OQ-01. | MVP | Interface; no provider-specific assumptions. |
| FR-081 | Payment states `PENDING→CAPTURED→(PARTIALLY_)REFUNDED`, `FAILED`, `CANCELLED`; map provider states. | MVP | No invented states. |
| FR-082 | **Transaction records** append-only: `PaymentTransaction` (type, amount, currency, provider ids, status, raw payload, time); + order payment summary. | MVP | Immutable. |
| FR-083 | **Idempotent payment webhooks**: signature verify; dedup provider event id; safe reprocess; **no double-capture/refund**. | MVP | `WebhookEvent`. |
| FR-084 | Payment success/failure handling; retry; safe no-partial-charge; **reconciliation**. | MVP | Reports. |
| FR-085 | **Refund** via provider (if supported; verify ASM-08); record transaction; adjust payout/commission; no escrow claim. | MVP | — |
| FR-086 | COD (if enabled ASM-10): order accepted; payment captured on delivery; **remittance** tracking; refund mechanics. | MVP/P1 | No invented provider; COD is platform logic. |
| FR-087 | No card data stored by HN; provider tokenization; PCI scope minimized (`docs/SECURITY.md`). | MVP | — |
| FR-088 | Currency ETB; integer minor units; no floats; rounding rule. | MVP | `docs/BUSINESS_MODEL.md` §8.4. |
| FR-089 | Tax recording (VAT) per SubOrder/item; responsibility per OQ-14/ASM-17; no auto-tax filing MVP. | MVP/P1 | `taxMinor`. |

### 1.9 Orders & fulfillment (`orders`, `delivery`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-100 | **Order** + **SubOrder** model; per-seller split; OrderItem snapshots. | MVP | `docs/USER_FLOWS.md` §4. |
| FR-101 | Order states `PENDING_PAYMENT→PLACED→COMPLETED/CANCELLED`. | MVP | Derived + stored. |
| FR-102 | SubOrder states `AWAITING_PAYMENT→AWAITING_SELLER_CONFIRMATION→CONFIRMED→PREPARING→READY_FOR_PICKUP→OUT_FOR_DELIVERY→DELIVERED→COMPLETED`, `CANCELLED`, dispute overlay. | MVP | State machine. |
| FR-103 | Seller actions on **own** SubOrder: confirm/prepare/ready/out-for-delivery/delivered/cancel. | MVP | RBAC + isolation. |
| FR-104 | Order timeline + **status history**; notifications. | MVP | `OrderEvent`. |
| FR-105 | Order history; order detail. | MVP | Own only; admin all. |
| FR-106 | **Order splitting** per seller; per-seller shipping; per-seller commission/payout. | MVP | `docs/BUSINESS_MODEL.md` §6. |
| FR-107 | Reorder **P1**. | P1 | — |

### 1.10 Cancellation, refunds & disputes (`refunds`, `disputes`) — MVP

*(`docs/BUSINESS_MODEL.md` §9. Exact windows/rules [OQ-11/OQ-12/OQ-13]; values marked [DESIGN-default].)*

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-110 | **Cancellation** by buyer (pre-seller-confirmation [DESIGN-default]; rules OQ-11), seller (pre-fulfillment; reason), admin. | MVP | Eligibility. |
| FR-111 | On cancellation: **restore stock**, **reverse commission pro-rata**, **refund** if paid, adjust payout, notify, audit. | MVP | Consistent. |
| FR-112 | Per-SubOrder cancellation; partial-item cancellation [DESIGN]; others unaffected. | MVP | — |
| FR-113 | **Payment-window** auto-cancel for `PENDING_PAYMENT` + release [ASM]. | MVP | — |
| FR-114 | Cancellation record + reason + actor + audit. | MVP | — |
| FR-115 | **Refund request** (buyer; reason; items/amount; evidence); tracking. | MVP | — |
| FR-116 | **Refund approval** (seller/admin) + **execution** (admin; provider if verified ASM-08); status `REQUESTED→APPROVED→PROCESSING→COMPLETED/REJECTED/FAILED`. | MVP | — |
| FR-117 | Refund types full/partial; **commission reversed pro-rata**; payout adjusted; notify; audit. | MVP | `refundedMinor`. |
| FR-118 | **Refund for non-delivery/cancellation**; COD mechanics ASM-10. | MVP | — |
| FR-119 | Refund records + provider reference. | MVP | Append-only transaction. |
| FR-120 | **Dispute**: buyer opens within window [OQ-12; ASM] on delivered/non-delivered; reason; evidence; per SubOrder. | MVP | — |
| FR-121 | **Payout blocked** while disputed; restored on resolution. | MVP | — |
| FR-122 | Seller can respond + evidence within window. | MVP | — |
| FR-123 | **Admin adjudication**: resolution `REFUND_BUYER / RELEASE_SELLER / PARTIAL_REFUND`; notes; notify; audit; commission/payout adjust. | MVP | — |
| FR-124 | Dispute status `OPEN→SELLER_RESPONSE→UNDER_REVIEW→RESOLVED_*→CLOSED`. | MVP | — |
| FR-125 | **Return logistics** (buyer-shipped returns; restocking; return shipping) **P2** (OQ-13). | P2 | — |
| FR-126 | **No escrow**; no invented provider refund/escrow capability. | MVP | `docs/BUSINESS_MODEL.md` §7.4. |

### 1.11 Commissions & payouts (`commissions`, `payouts`) — MVP

*(`docs/BUSINESS_MODEL.md` §8. No escrow.)*

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-210 | **Platform commission** per SubOrder; computed on item subtotal excl. shipping & taxes [DESIGN]; integer; rounding rule. | MVP | Recorded `Commission`. |
| FR-211 | **Commission config**: platform default rate; per-seller; per-category; optional per-order/item fee; effective-dated; admin-managed. (OQ-05) | MVP | No hardcoded rate. |
| FR-212 | Commission **reversed pro-rata** on cancellation/refund/dispute-refund. | MVP | Recomputed. |
| FR-213 | Commission recorded; seller sees breakdown; transparent. | MVP | No hidden fees. |
| FR-214 | **Seller payout** = net; **payout ledger** append-only; balance derived. | MVP | No stored balance; reconciliation. |
| FR-215 | Payout after SubOrder `COMPLETED` + dispute window [ASM-18]; blocked while disputed. | MVP | — |
| FR-216 | Payout schedule (batch) [ASM-18]; minimum [ASM]; admin **approve + execute** (or provider payout if verified ASM-08; not assumed); record reference; handle failure. (OQ-04) | MVP/P1 | `Payout`. |
| FR-217 | Seller payout account; statements; payout history. | MVP | Secure. |
| FR-218 | **No escrow**; funds-flow verified separately (OQ-02); payout adjusts for refunds. | MVP | `docs/BUSINESS_MODEL.md` §7.4. |
| FR-219 | Tax on commission [OQ-14]; seller VAT [ASM-17]. | P1 | — |

### 1.12 Administration (`admin`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-250 | Seller verification queue; review docs; approve/reject/needs-info; notes. | MVP | — |
| FR-251 | Seller suspend/reactivate/close; reason; audit; block listing/selling. | MVP | — |
| FR-252 | Re-verification triggers. | MVP/P1 | — |
| FR-253 | Seller verification doc access (admin only); secure. | MVP | — |
| FR-258 | Seller data isolation preserved for admin tools. | MVP | — |
| FR-260 | Catalog moderation queue; approve/reject; takedown; restore; reason. | MVP | — |
| FR-261 | Prohibited content policy; reporting. (OQ-16) | MVP | — |
| FR-268 | **Category management**. (OQ-09) | MVP | — |
| FR-270 | Order oversight: view any; timeline; filters. | MVP | — |
| FR-271 | **Manual cancellation**. | MVP | — |
| FR-272 | **Refund execution**. | MVP | — |
| FR-273 | **Dispute adjudication** (FR-123). | MVP | — |
| FR-274 | **Payout block/release**. | MVP | — |
| FR-285 | Order/SubOrder correction (careful; audit). | MVP/P1 | — |
| FR-290 | Payout review; approve; mark paid; record reference; failure; seller balances. | MVP | — |
| FR-291 | Commission config (FR-211). | MVP | — |
| FR-292 | Platform settings: delivery zones/shipping; payment methods; locale; content; policy. | MVP | — |
| FR-300 | **No escrow**; payouts reflect ledger. | MVP | — |
| FR-310 | User management; suspend; roles. | MVP | — |
| FR-311 | **Audit log** (actor, action, entity, before/after, time, IP). | MVP | Immutable. |
| FR-320 | Analytics/reporting basic: GMV, orders, sellers, refunds, disputes, commission, reconciliation. | P1 | — |
| FR-322 | Export reports (CSV) **P1**. | P1 | — |

### 1.13 Notifications (`notifications`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-330 | Channels: **in-app + SMS + email**; **EN/AM**. (ASM-20) | MVP | Provider. |
| FR-331 | Order events: placed; payment; confirmed; preparing; out-for-delivery; delivered; cancellation; refund; dispute; payout. | MVP | Templated. |
| FR-332 | Seller events: new SubOrder; cancellation; dispute; payout; verification; low-stock. | MVP | — |
| FR-333 | Admin events: verification; dispute; payout; etc. | MVP | — |
| FR-334 | Preferences; read state; history. | MVP | — |
| FR-335 | **SMS** for critical (OTP, order, delivery, payment); **fallback** on low connectivity. | MVP | Ethiopia +251. |
| FR-338 | Reliable delivery; retry; no duplicate spam. | MVP | — |

### 1.14 Support (`admin`/`notifications`) — P1

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-340 | Contact HN support; in-app; **P1**; order-linked; Amharic. (OQ-17) | P1 | — |
| FR-341 | Seller↔buyer in-app messaging **P1**. | P1 | — |

### 1.15 Media (`media`) — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-350 | Image upload (product, store, docs separate secure); type/size validation; EXIF strip; **storage**; **CDN**; alt. (OQ-22) | MVP | Secure; not public for docs. |
| FR-351 | Responsive images; low-bandwidth. | MVP | — |

### 1.16 Localization & accessibility — MVP

| ID | Requirement | Pri | Acceptance |
|---|---|---|---|
| FR-360 | **EN + AM** UI; i18n scaffolding; locale per user; content bilingual optional. (OQ-18) | MVP | No hardcoded strings. |
| FR-361 | ETB; +251; **Africa/Addis_Ababa**; local date; Addis Ababa addressing. | MVP | — |
| FR-362 | **WCAG 2.2 AA aspiration**; keyboard; screen reader; contrast; touch targets; focus; reduced motion. (NFR-056) | MVP | — |

---

## 2. Business rules (see `docs/BUSINESS_MODEL.md` for full text; key enforcement)

| ID | Rule |
|---|---|
| BR-01 | Seller must be **verified + ACTIVE** to list/sell. |
| BR-02 | **No overselling**; stock atomically reserved; available never negative. |
| BR-03 | Price in **ETB integer minor units**; no floats; totals exact; rounding half-up; clear shown total. |
| BR-04 | **One Order → per-seller SubOrders**; seller isolation. |
| BR-05 | **Single payment per Order**; per-SubOrder commission/payout. |
| BR-06 | **Commission** on item subtotal excl. shipping/tax [DESIGN]; rate configurable; **reversed pro-rata** on refund/cancel. |
| BR-07 | Cancellation/refund **restores stock** + **reverses commission** + **adjusts payout**; idempotent. |
| BR-08 | **Payout** after `COMPLETED` + dispute window; **blocked while disputed**; net of commission/refunds. |
| BR-09 | **No escrow**; **no invented payment capabilities**; provider verified. |
| BR-10 | **Idempotent** checkout + webhooks; no double-charge/fulfill; **append-only** transactions/ledger. |
| BR-11 | Seller data isolation; RBAC; audit. |
| BR-12 | Cancellation/refund/dispute windows per policy (OQ-11/12/13). |
| BR-13 | Seller/admin actions audit-logged; sensitive data protected; localization. |

---

## 3. Non-functional requirements

### 3.1 Performance & mobile-first (Phase-4) — MVP
| ID | Requirement | Target (to verify; NFR baseline) |
|---|---|---|
| NFR-010 | **Mobile-first** responsive; touch targets ≥44px; no horizontal scroll; works 320px+. | Low-end Android. |
| NFR-011 | **Fast on variable/slow connectivity**: small payloads; **lazy images**; compression; responsive images; minimal JS; **code splitting**; **PWA**; **offline** for cart/browse cache; **retry + idempotency**; graceful degradation; **SMS fallback**. | Works on 3G/slow; **offline-tolerant**. |
| NFR-012 | Core Web Vitals on target device/network. | **[targets to verify]** LCP < 2.5s; INP < 200ms; CLS < 0.1; TTFB budget; (test on throttled 3G/low-end). |
| NFR-013 | Search/cart/checkout latency. | **[targets to verify]** p95. |
| NFR-014 | Asset budget; initial JS budget; image optimization (WebP/AVIF; CDN). | **[targets to verify]**. |
| NFR-015 | **PWA**: installable; service worker; app shell; offline cart; update flow. | — |
| NFR-016 | API efficient; pagination; avoid N+1; caching where safe. | — |

### 3.2 Reliability & data integrity (Phase-4) — MVP
| ID | Requirement |
|---|---|
| NFR-020 | **Reliable inventory + order transactions**: ACID; atomic stock reserve/commit/release; **no oversell**; no double-charge; no double-fulfill; **idempotency**; **append-only** ledger; **reconciliation**. |
| NFR-021 | **Availability** target **[to verify]** ~99.9%; graceful degradation; retry; backups; DR. |
| NFR-022 | **Durability**: PostgreSQL; WAL; **backups + point-in-time recovery**; tested restore; soft delete for orders. |
| NFR-023 | **Concurrency**: row locking; isolation; idempotent; no lost updates on stock/orders. |
| NFR-024 | **Payment webhook reliability**: signed; dedup; replay-safe; ordering-tolerant; reconciliation. |
| NFR-025 | **No invented provider capabilities**; provider verified; **no escrow**. |

### 3.3 Security & privacy (Phase-4) — MVP (`docs/SECURITY.md`)
| ID | Requirement |
|---|---|
| NFR-030 | **Secure RBAC**; least privilege; server-side enforcement. |
| NFR-031 | **Seller data isolation**; tenancy scoping; RLS; isolation tests. |
| NFR-032 | **Secure auth**: strong hashing; rotating refresh; session security; MFA rec; OTP rate-limit. |
| NFR-033 | OWASP basics: injection; XSS; CSRF; secure headers; CORS; SSRF; validation; output encoding; rate limiting; **no card data**; secrets management; audit; input size limits. |
| NFR-034 | **Privacy**: **Personal Data Protection Proclamation No. 1321/2024** [verify]; **data localization (Ethiopia)** [verify provider]; data minimization; purpose; consent; rights; retention; **DPO**; **seller as separate controller** assessment; no PII in logs; encryption at rest/in transit. |
| NFR-035 | **Payment security**: no PAN storage; provider tokenization; **webhook signature**; TLS; PCI scope minimized; **no escrow**. |
| NFR-036 | **Auditability**: audit log; status history; append-only financial records. |

### 3.4 Scalability without premature complexity (Phase-4) — MVP design
| ID | Requirement |
|---|---|
| NFR-040 | **Modular monolith**; clear module boundaries; no microservices now; extraction points noted. |
| NFR-041 | **Stateless app**; horizontal scale; DB connection pooling. |
| NFR-042 | **PostgreSQL**; indexes; pagination; read replicas **later**; caching **later**. |
| NFR-043 | **Async** background jobs (notifications, payouts, reconciliation, media) **later**; **outbox** for reliability. |
| NFR-044 | **Media CDN**; **search engine later**; **multi-region later**; **multi-tenancy isolation** preserved. |

### 3.5 Maintainability & testability (Phase-4) — MVP
| ID | Requirement |
|---|---|
| NFR-050 | **Typed** (TypeScript); lint; format; **modular**; clean layering (controller→service→repo; domain); **no app code in this phase**. |
| NFR-051 | **Testable**: unit + integration + e2e; **isolation tests**; **concurrency tests** for inventory/orders; **webhook tests**; **CI**. |
| NFR-052 | **OpenAPI** generated; contract; API versioning. |
| NFR-053 | Observability: structured logs (redacted); metrics; tracing; health; correlation id; `X-Request-Id`. |
| NFR-054 | Config via env; secrets; `.env` not committed; 12-factor. |
| NFR-055 | **i18n EN/AM**; no hardcoded strings; **accessibility**. |
| NFR-056 | **Accessibility** WCAG 2.2 AA aspiration. |

### 3.6 Operational
| ID | Requirement |
|---|---|
| NFR-060 | Health/readiness; graceful shutdown; deploy; rollback; migrations (Prisma; expand-contract; backup before destructive). |
| NFR-061 | Data export; retention; deletion (rights); **no PII in logs**. |
| NFR-062 | **Time** UTC storage; **Africa/Addis_Ababa** display; **ETB**; **+251**. |

---

## 4. Traceability

- PRD features §7 ↔ FR IDs §1. Scope `docs/PRODUCT_SCOPE.md` ↔ MVP/P1/P2. Flows `docs/USER_FLOWS.md` ↔ FR. Business `docs/BUSINESS_MODEL.md` ↔ BR + payment/commission/dispute rules. Architecture `docs/ARCHITECTURE.md` ↔ NFR + modules. Data `docs/DATABASE_DESIGN.md`. API `docs/API_DESIGN.md`. Security `docs/SECURITY.md`. 
- **Confirmed vs assumption vs open question** preserved (labels + `docs/PRD.md` §12/§13 + `docs/BUSINESS_MODEL.md` §11).

*End of REQUIREMENTS.*
