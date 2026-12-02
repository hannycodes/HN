# HN — Technical Architecture

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Phase 3. Consistent with `docs/REQUIREMENTS.md`, `docs/DATABASE_DESIGN.md`, `docs/API_DESIGN.md`, `docs/SECURITY.md`, `docs/BUSINESS_MODEL.md`.
> **No application code is generated in this phase.** Diagrams are Mermaid. Labels **[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]**.

---

## 1. Goals & constraints (from Phase 4 + requirements)

- **Mobile-first; reliable under variable internet.** 
- **Secure RBAC; seller data isolation.** 
- **Reliable inventory & order transactions** (atomic, no oversell, no double-charge/fulfill, idempotent, append-only financials, reconciliation). 
- **Maintainable & testable.** 
- **Future scalability WITHOUT premature complexity.** 
- **Multi-vendor + multi-category + order splitting + commissions + payouts + disputes.** 
- **No invented payment-provider capabilities; no escrow.** 
- **Ethiopia context; data localization [verify]; ETB; EN/AM; +251.** 
- **Proposed stack to evaluate then finalize** (task): React + TS + Vite; Tailwind; Node + NestJS; PostgreSQL; Prisma; REST; **modular monolith**.

---

## 2. Stack evaluation & final recommendation

We evaluate each proposed choice honestly; identify trade-offs; **finalize**. We **challenge** weak choices rather than rubber-stamp.

| Area | Proposal | Evaluation | Trade-offs | **Decision** |
|---|---|---|---|---|
| **Frontend** | React + TypeScript | Large ecosystem; typed; component model; good for complex multi-role UI; pairs with Vite; PWA-friendly. | Bundle size; state mgmt discipline; a11y must be built; i18n setup. | **Accept.** |
| **Build** | Vite | Fast dev/HMR; ESM; simple; good production build; plugin ecosystem. | SPA (not SSR) — acceptable MVP; SEO can be added later if needed. | **Accept.** |
| **CSS** | Tailwind CSS | Utility-first; fast mobile-first responsive; small final CSS via purge; consistent design tokens. | Class verbosity; need component discipline; theming via tokens. | **Accept.** |
| **Backend** | Node.js + NestJS | TS end-to-end; **strong modular structure** (modules/DI/guards/pipes/interceptors); good for modular monolith; testable; async I/O fits API. | Heavier than minimal Express; learning curve; decorator complexity; must avoid over-abstraction. | **Accept.** |
| **Database** | PostgreSQL | ACID; strong **concurrency** (`SELECT FOR UPDATE`, serializable); **excellent for money + inventory + order transactions**; JSONB; full-text search; RLS; mature. | Need care with money (integer minor units); tenancy/RLS discipline; ops. | **Accept.** |
| **ORM** | Prisma | Type-safe; clean DX; migrations; good Postgres support. | **BigInt money serialization** (serialize string); transactions API; RLS + raw SQL sometimes; migration discipline; Prisma Client generation at impl time. | **Accept** with caveats (§2.1). |
| **API** | REST | Simple; cacheable; widely understood; good for MVP; OpenAPI; pairs with idempotency. | Chatty vs GraphQL; no realtime built-in (add SSE/WS later); over/under-fetching manageable. | **Accept REST.** Reject GraphQL for MVP (challenge §2.3). |
| **Architecture** | Modular monolith | Simplest reliable start; clear module boundaries; **transactions across modules in one DB**; easy to test; **extract later**. | Discipline to avoid spaghetti; single deployable; must enforce boundaries. | **Accept.** Reject microservices for MVP (challenge §2.3). |

### 2.1 Specific challenges / caveats

- **Prisma + money:** store **integer minor units**; Prisma `BigInt`; **serialize as string** in JSON; never float; rounding half-up. Prisma doesn't manage DB-level CHECKs/triggers well — add **raw SQL constraints + DB transactions**; Prisma `$transaction` for atomicity. Prisma Client generated at implementation (not now). 
- **Prisma + tenancy/RLS:** app-level scoping **and** Postgres **Row-Level Security** as defense-in-depth; RLS may need raw SQL + careful connection role. **Seller data isolation is a hard requirement.** 
- **Prisma + migrations:** expand-contract; backup; never destructive on order/financial data; `prisma migrate`. 
- **NestJS:** enforce **thin controllers → services → repositories**; don't leak Prisma types; keep **domain logic in services**; avoid premature CQRS. 
- **Single payment + order splitting across modules:** keep `orders`/`payments`/`commissions`/`payouts` consistent via **one DB transaction + outbox**, not distributed transactions. 
- **No premature microservices.** **No premature event bus.** **No premature cache.** **No premature search engine.** 

### 2.2 Could we reconsider anything? (honesty)
- **NestJS vs lighter:** if team prefers, Fastify + NestJS adapter; NestJS itself OK. Not a risk. 
- **Prisma vs raw SQL / TypeORM / Drizzle:** Prisma chosen per task; **for inventory/order concurrency we will use explicit `SELECT ... FOR UPDATE` + `$transaction` + DB constraints** rather than relying on ORM magic; note in DATABASE_DESIGN. 
- **REST vs GraphQL:** REST chosen; revisit only if clients need flexible queries. 
- **SPA vs SSR/RSC:** SPA + PWA chosen; **SEO not a hard MVP need**; could add prerendering later. 
- **PWA vs native:** PWA first; native later (`docs/PRODUCT_SCOPE.md`). 

### 2.3 Challenges to weak proposals
- **"Modular monolith then microservices"** — don't promise microservices; **extract only when needed** (scale, org, failure isolation); keep monolith clean. 
- **GraphQL** — extra complexity; REST sufficient. 
- **Over-engineering** infra (Kafka, k8s, service mesh, multi-region) — **not now**; keep Docker + Postgres + app. 
- **Building custom payments/escrow** — **no**; use **licensed PSP**; **no escrow**; provider-agnostic. 
- **Custom search engine** — Postgres FTS first. 

---

## 3. High-level architecture

```mermaid
flowchart TB
    subgraph Clients
        W[Web SPA\nReact+TS+Vite+Tailwind\nPWA\nMobile-first EN/AM]
    end
    subgraph Edge
        CDN[CDN + static assets\nmedia]
        LB[TLS terminator / reverse proxy\nrate limiting]
    end
    subgraph App[Modular Monolith - Node.js + NestJS]
        API[REST API v1\nControllers -> Services -> Repositories]
        AUTH[Auth + RBAC + Seller isolation]
        MODS[Modules:\nidentity, sellers, catalog, categories, inventory,\ncart, checkout, orders, payments, commissions, payouts,\ndelivery, refunds, disputes, notifications, search, media,\nadmin, audit, analytics, i18n, health]
        JOBS[Background workers\noutbox, notifications, payouts, reconciliation, media]
        PAY[PaymentProvider abstraction\nNO invented capability; NO escrow]
        NOTIF[Notification providers\nSMS + email + in-app]
    end
    subgraph Data
        PG[(PostgreSQL\nACID; integer-money; RLS)]
        OBJ[(Object storage\nimages + private docs)]
        CACHE[(Cache - later)]
    end
    PSP[Licensed Payment Provider(s)\nwebhooks signed]
    SMS[SMS provider]
    EMAIL[Email provider]

    W --> CDN
    W --> LB --> API
    API --> AUTH
    API --> MODS
    MODS --> PG
    MODS --> OBJ
    MODS --> PAY --> PSP
    PSP -- webhook --> API
    JOBS --> PG
    JOBS --> NOTIF --> SMS & EMAIL
    JOBS --> OBJ
    CDN --> OBJ
```

**Deployment (MVP):** one app container (NestJS) + PostgreSQL + object storage + CDN; **workers** separate process same codebase; **migrations** on deploy; **TLS**; **secrets**; **health**. **No k8s/multi-region.** **Docker.** Hosting region per **data localization [verify]** (§9).

---

## 4. Modular monolith — module boundaries

Single deployable; **enforced boundaries** (no cross-module table access; communicate via service interfaces; shared kernel for types/money; one DB). Modules:

| Module | Responsibility | Owns tables (see DATABASE_DESIGN) |
|---|---|---|
| `identity` | users, auth, sessions, OTP, roles, password, MFA rec | `User`, `RefreshToken`, `OtpCode`, `AuditLog`(link) |
| `sellers` | store, onboarding, verification, payout account, seller status | `Seller`, `SellerVerification`, `SellerDocument`, `PayoutAccount` |
| `categories` | taxonomy | `Category` |
| `catalog` | products, variants, images, moderation, status | `Product`, `ProductVariant`, `ProductImage` |
| `inventory` | stock, reservation, ledger, locations | `InventoryLocation`, `InventoryItem`, `StockMovement` |
| `cart` | cart, items, persistence | `Cart`, `CartItem` |
| `checkout` | validation, atomic reserve, order creation orchestration | (uses orders+inventory tx) |
| `orders` | Order, SubOrder, OrderItem, events, state machine, splitting | `Order`, `SubOrder`, `OrderItem`, `OrderEvent`, `OrderStatusHistory` |
| `payments` | Payment, transactions, provider abstraction, webhooks, idempotency, reconciliation | `Payment`, `PaymentTransaction`, `WebhookEvent`, `IdempotencyKey` |
| `commissions` | commission rules + records | `CommissionRule`, `Commission` |
| `payouts` | seller balance (derived), payout, items, account use | `Payout`, `PayoutItem`, `PayoutLedgerEntry` |
| `delivery` | shipping methods, zones, shipments, COD | `ShippingMethod`, `DeliveryZone`, `Shipment` |
| `refunds` | cancellation + refund | `Cancellation`, `Refund`, `RefundItem` |
| `disputes` | dispute + evidence + resolution | `Dispute`, `DisputeEvidence`, `DisputeMessage` |
| `notifications` | templates, sending, prefs, history | `Notification`, `NotificationPreference` |
| `search` | indexing + query (Postgres FTS MVP) | (reads catalog) |
| `media` | uploads, storage, CDN, access control | `FileAsset`, `ProductImage`(link) |
| `admin` | admin workflows (uses other modules; RBAC `admin`) | — |
| `audit` | audit log | `AuditLog` |
| `analytics` | read models / reports | (derived) |
| `i18n` | locales, translations | `Translation`(optional) |
| `health` | health/readiness | — |

**Shared kernel:** `Money` (integer minor + currency), IDs, error types, `Result`, request context (auth, tenant/sellerId, request-id), validation, **outbox** event type. 

**Cross-module writes** that must be atomic (checkout, cancellation, refund, dispute resolution) happen in **one DB transaction** invoking multiple module services; **side effects** (notifications, payouts, provider calls) go **through outbox after commit**. 

**Extraction points (later, not now):** `payments`, `notifications`, `search`, `media`, `payouts`, `analytics`. 

---

## 5. Request flow & layers

```
HTTP → AuthGuard (RBAC + seller isolation) → ValidationPipe → Controller(thin)
      → Service(domain + tx) → Repository(Prisma) → PostgreSQL
      → Interceptors (serialize, audit, request-id) → Response envelope / problem+json
      → Outbox → Workers (notify/payout/reconcile/media)
```
Controllers contain no business logic. Services own transactions. Repositories own data access. DTOs at boundary; domain separate. (`docs/API_DESIGN.md`.)

---

## 6. Order splitting & payment orchestration (core)

### 6.1 Checkout (atomic; idempotent; no oversell)

```mermaid
sequenceDiagram
    actor Buyer
    participant API as NestJS
    participant DB as PostgreSQL
    participant PSP as PaymentProvider
    Buyer->>API: POST /checkout (Idempotency-Key, cart, address, delivery, paymentMethod)
    API->>DB: BEGIN
    API->>DB: load cart; re-validate price + verified seller + active product
    API->>DB: lock inventory rows (SELECT ... FOR UPDATE); check available
    API->>DB: compute per-seller SubOrders + shipping + tax + commission
    API->>DB: reserve stock (reserved += qty); create Order + SubOrders + OrderItems; create Payment(PENDING); insert outbox
    API->>DB: COMMIT
    API->>PSP: create payment (whole Order total) [provider-agnostic]
    PSP-->>API: checkout ref / instructions OR COD accepted
    API-->>Buyer: order + payment instructions
    Note over PSP,API: signed idempotent webhook
    PSP->>API: webhook payment captured
    API->>DB: BEGIN; dedup WebhookEvent; verify sig; mark Payment CAPTURED; commit stock; mark SubOrders AWAITING_SELLER_CONFIRMATION; outbox; COMMIT
```

**Idempotency-Key** stored unique; replays return same result. **No double-charge.** **Reservation** released on cancel/timeout/failure. 

### 6.2 Cancellation / refund (atomic; reverse commission; adjust payout)

Single DB transaction: validate state → cancel SubOrder/Order → **restore stock** → create `Cancellation`/`Refund` → **reverse commission pro-rata** → adjust payout eligibility → outbox; **provider refund called** (if supported; verified) then `PaymentTransaction` recorded; **idempotent**. 

### 6.3 Dispute resolution

Transaction: set dispute resolved → apply refund/release/partial → adjust commission + payout block → outbox; audit. 

### 6.4 Payout

Compute net from append-only ledgers (not stored balance) → create `Payout` + `PayoutItem` → admin approve → execute (provider payout if verified; else record manual) → `PayoutLedgerEntry`; **no escrow**. 

---

## 7. Concurrency, consistency & reliability (Phase-4 core)

- **ACID PostgreSQL.** **Isolation:** default Read Committed + explicit `SELECT ... FOR UPDATE` on inventory + order rows; `SERIALIZABLE` where needed; retry on serialization failure. 
- **No overselling:** lock inventory row; check `available`; reserve; `CHECK (reserved >= 0)`; `CHECK (onHand >= 0)`; unique constraints; **concurrency tests**. 
- **Idempotency:** `IdempotencyKey` unique (endpoint + key); **webhook `WebhookEvent.providerEventId` unique**; replay-safe; provider event ordering tolerant. 
- **Append-only financials:** `PaymentTransaction`, `Commission`, `PayoutLedgerEntry`, `StockMovement`, `OrderEvent`, `AuditLog` immutable; corrections are new entries. 
- **Outbox:** events written in same tx; workers deliver (notifications, provider calls, payouts); **at-least-once + idempotent consumers**. 
- **Exactly-once effect** for checkout + webhooks; no double-fulfill. 
- **No distributed transactions** in MVP; PSP interaction **after** DB commit + reconciliation. 
- **No escrow; no invented provider capability.** 

---

## 8. Multi-tenancy & seller data isolation (Phase-4)

- **Tenant = Seller.** Every seller-owned row carries `sellerId`. 
- **App-level scoping:** every seller query filtered by authenticated `sellerId`; no cross-seller reads/writes. 
- **Postgres Row-Level Security** as defense-in-depth **[DESIGN; implement carefully]**. 
- **RBAC:** `buyer`/`seller`/`admin`; least privilege; **admin separate**; seller can't act as another seller. 
- **Order visibility:** buyer own; seller own SubOrders; admin all. **Payments:** buyer own + seller own SubOrder amounts (not other sellers); admin all. 
- **Verification docs:** seller own + admin; never public. 
- **Tests:** **isolation test suite** (seller A can't read/write seller B; can't see other's SubOrders/payouts; admin-only routes). (`docs/SECURITY.md`.)

---

## 9. Cross-cutting concerns

- **Auth/Security:** `docs/SECURITY.md`. JWT access + rotating refresh; httpOnly secure SameSite cookies or Bearer; CSRF; rate limit; helmet; CORS; secure headers; secrets; **no PAN**; **no PII logs**. 
- **i18n:** EN + AM; server returns keys/structured + localized; dates EAT; ETB; +251. 
- **Money:** integer minor; ETB; half-up; no floats. 
- **Time:** UTC; EAT display. 
- **Logging/observability:** structured; correlation `X-Request-Id`; redacted; metrics; tracing; health. 
- **Caching:** none at first; read-through later for categories/catalog; **never cache seller-private/financial**. 
- **Search:** Postgres FTS MVP; engine later (OQ-21). 
- **Media:** object storage; CDN; signed uploads; validation; private docs. (OQ-22) 
- **Background jobs:** outbox worker; notifications; payouts; reconciliation; media; **separate process, same code**; **no Kafka**. 
- **Realtime:** none MVP; **SSE/WebSocket later**; polling + push notifications. 
- **Feature flags/config:** env + DB settings; payment method enablement; commission config; **no hardcoded rates**. 
- **Errors:** `problem+json`. 

---

## 10. Data architecture

- **PostgreSQL**; Prisma. **ER + schema:** `docs/DATABASE_DESIGN.md`. 
- **Money integer minor; ETB.** **Snapshots** on orders. **Append-only ledgers.** **Soft delete.** **UUID PKs.** 
- **Backups + PITR; restore tested; migrations; expand-contract; no destructive on financial.** 
- **Data localization [verify]; minimization; retention; rights; seller controller;** `docs/SECURITY.md`. 
- **Indexes; pagination; no N+1.** 

---

## 11. Scalability path (no premature complexity)

**Now:** modular monolith; one Postgres; workers; CDN; indexes. **Later, only when measured:** 
- **Read replicas**; **connection pooling**; **caching** (read-through); 
- **Search engine**; **async event bus** (extract outbox consumers); 
- **Extract modules** to services (payments/notifications/search/media/payouts); 
- **Multi-region**; **read models/CQRS**; **sharding** (rare); 
- **Horizontal app scaling** (stateless). 
**Guardrails:** measure; don't add infra without need. 

---

## 12. Testing strategy (maintainable & testable; Phase-4)

- **Unit:** domain logic (money, commission, state machines, splitting, rounding). 
- **Integration:** API + DB (real Postgres); **concurrency tests** for inventory/orders; **webhook tests** (sig/dedup/order); **transaction tests**. 
- **Isolation tests:** **seller data isolation**; RBAC. 
- **E2E:** buyer→multi-seller→pay→track; seller fulfill; admin; cancel/refund/dispute; payout (Playwright) on mobile viewport. 
- **Contract:** OpenAPI. **PWA/offline.** **a11y.** **Perf.** 
- **CI** lint + typecheck + test. *(No tests in this doc phase; structure enables.)*

---

## 13. Mobile-first & variable-connectivity (Phase-4)

- Responsive; **touch**; **PWA**; app shell; **service worker**; **offline** cart + cached browsing; **small payloads**; **lazy/responsive images**; **compression**; **retry + idempotency**; **graceful degradation**; **SMS**; **low-end Android**; **EN/AM**; **a11y**. 

---

## 14. Frontend architecture

- **One SPA** initially (buyer + seller + admin routes); role-based guards; code splitting; shared design system (Tailwind tokens); **PWA**; **i18n EN/AM**; **TanStack Query/RTK Query-style server-state** [impl detail]; form validation; error boundaries; offline. Could split apps later. *(No code generated.)*

---

## 15. Payment provider abstraction **[no invented capability; no escrow]**

```
interface PaymentProvider {
  createPayment(...); getPaymentStatus(...); refundPayment(...);   // only if provider supports
  createPayout(...);                                               // only if provider supports; NOT assumed
  verifyWebhook(...); handleWebhook(...);
}
```
- Concrete provider chosen later (**OQ-01**); verified; sandbox; **not escrow**; **not assuming split/escrow/payout/settlement/fees**; COD is platform logic. **No provider-specific capability asserted.** 

---

## 16. Confirmed vs assumption vs open question (architecture)

- **[CONFIRMED]:** stack direction (to finalize per §2), modular monolith, Phase-4 qualities, no app code, no invented payment capability, no escrow, reliable transactions, seller isolation, RBAC, mobile-first. 
- **[DESIGN]:** modules, outbox, idempotency, RLS, integer money, PWA, payout ledger, single payment + split. 
- **[ASSUMPTION]:** hosting region/data localization; PSP; provider capabilities; perf targets; delivery; ASM list. 
- **[OPEN QUESTION]:** OQ list (payments/licensing/delivery/tax/data/fayda/etc.). 

*End of ARCHITECTURE.*
