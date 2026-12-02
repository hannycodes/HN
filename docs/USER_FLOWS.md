# HN — User Flows

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Consistent with `docs/PRD.md`, `docs/REQUIREMENTS.md`, `docs/BUSINESS_MODEL.md`. Labels: **[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]**.
> Diagrams are Mermaid. State names match `docs/DATABASE_DESIGN.md` enums + `docs/API_DESIGN.md` transitions. MVP scope per `docs/PRODUCT_SCOPE.md`; deferred steps marked **(P1/P2)**.

## 0. Shared context

- **Roles:** `buyer`, `seller`, `admin`. A user may be a buyer and a seller. Seller sees only own data (isolation). Admin is platform staff.
- **Currency/locale:** ETB; +251; Africa/Addis_Ababa; **EN + AM**; Addis Ababa addressing (sub-city, kebele).
- **Mobile-first**; **guest browse**; **guest checkout [DESIGN, OQ-07]**; reliable on **variable connectivity** (retry, idempotency, offline cart).
- **Order splitting:** one **Order** → per-seller **SubOrder**. See §4.
- **No escrow; no invented payment-provider capabilities.** Payment shown generically; actual method/provider = OQ-01. COD evaluated [ASM-10].

---

## 1. Buyer journey

### 1.1 Happy-path overview

```mermaid
flowchart TD
    A[Open HN\nmobile, EN/AM] --> B[Browse home / categories]
    B --> C[Search + filters + sort]
    C --> D[Product page\nprice, variants, stock, seller, delivery]
    D --> E[Add to multi-seller cart]
    E --> F{More shopping?}
    F -- yes --> B
    F -- no --> G[View cart\ngrouped by seller, totals]
    G --> H[Checkout]
    H --> I[Shipping address + contact\nAddis Ababa, +251]
    I --> J[Choose delivery per seller]
    J --> K[Choose payment method]
    K --> L[Review order split + clear ETB total\nprice/stock re-validated]
    L --> M[Pay]
    M --> N{Payment result}
    N -- success --> O[Order confirmation\nOrder + SubOrders created]
    N -- failure --> P[Retry / change method\nnothing charged; nothing oversold]
    P --> K
    O --> Q[Track per-seller SubOrder + notifications]
    Q --> R[Delivery]
    R --> S[Delivered]
    S --> T{Within dispute window?}
    T -- issue --> U[Open dispute / request refund]
    T -- ok --> V[SubOrder completed\nseller payout eligible]
```

### 1.2 Detailed steps

1. **Discover [MVP]:** home; category tree; **search** (keyword; Amharic/English); filters (category, price min/max, seller, in-stock); sort (relevance, price, newest). Works **guest**. Low-bandwidth; lazy images. 
2. **Product [MVP]:** images; title (EN/AM); ETB price; **variant** selector (e.g., size/color → SKU); **stock**; seller store + verified badge; delivery info; return/cancellation info; **add to cart** (qty; stock check). 
3. **Cart [MVP]:** **multi-seller**; grouped by seller; per-line qty/remove; subtotals per seller; **clear grand total preview**; **stock re-check**; price changes surfaced; **persisted** (guest session + account; survives reload/offline [DESIGN]); **multi-seller split preview**. 
4. **Checkout [MVP]:** 
   - **Contact**: name, **+251 phone**, email (guest or account). 
   - **Shipping address**: recipient, phone, address line, **sub-city**, **city Addis Ababa**, **kebele**, landmark/notes; saved addresses (account); default. 
   - **Delivery per seller/SubOrder**: method; cost; ETA; (model OQ-06). 
   - **Payment method**: provider-agnostic; set per OQ-01; **no invented capability**; COD evaluated. 
   - **Summary**: per-seller SubOrder subtotals + shipping + tax + total **ETB**; **order-split preview**; terms. 
   - **Validation**: **re-fetch price + stock**; block if out-of-stock/price-changed (inform). **Idempotency-Key**; prevent double-submit. 
5. **Payment [MVP]:** provider-agnostic redirect/webhook **or** COD; **payment pending → captured/failed**; **transaction recorded**; **no escrow**; retry; safe failure (no partial charge without record; reconciliation). **Idempotent webhook.** 
6. **Confirmation [MVP]:** order number; per-seller SubOrders; totals; what happens next; notification (in-app + SMS + email). 
7. **Tracking [MVP]:** **Order** + per-seller **SubOrder** timeline; statuses; notifications; order history; **cancel/refund/dispute** entry points. 
8. **After delivery [MVP/P1]:** confirm receipt (optional); **dispute window**; **refund request**; **review (P1)**. 

### 1.3 Buyer order timeline (per SubOrder)

See §5 state machine. Buyer sees coarse status; admin/seller see detail.

---

## 2. Seller journey

### 2.1 Onboarding & verification [MVP]

```mermaid
flowchart TD
    A[Seller registers\nname, contact, +251] --> B[Create store\ndisplay name, slug, profile]
    B --> C[Provide business info\nlegal name, type]
    C --> D[Upload documents\ncommercial registration / trade license\nTIN, VAT cert if any, ID, proof]
    D --> E[Fayda optional\nlegal-gated ASM-13]
    E --> F[Add payout account\nbank or mobile money ASM-18]
    F --> G[Accept seller terms]
    G --> H[Submit for verification]
    H --> I{Admin review}
    I -- approve --> J[Seller ACTIVE\ncan list]
    I -- needs info --> K[Seller NEEDS_INFO\nresubmit]
    K --> I
    I -- reject --> L[Seller REJECTED]
    J --> M[List products]
    J --> N{Material change?}
    N -- yes --> O[Re-verification]
    O --> I
```

**Verification states [DESIGN]:** `DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED | REJECTED | NEEDS_INFO`; seller status `PENDING_VERIFICATION → ACTIVE → SUSPENDED → CLOSED`. **Cannot list until `ACTIVE`.** Documents & requirements = `docs/BUSINESS_MODEL.md` §4. **Legal-gated [OQ-08/ASM-12].** Seller data isolation enforced.

### 2.2 Catalog & inventory [MVP]

```mermaid
flowchart TD
    A[Seller dashboard] --> B[Create product\npick category EN/AM, title, description, images]
    B --> C[Add variants\neach: SKU, price ETB, attributes, stock]
    C --> D[Set inventory per SKU\non-hand; low-stock; single location ASM-22]
    D --> E[Save DRAFT / Publish]
    E --> F{Admin moderation OQ-10}
    F -- ok --> G[Product ACTIVE\nsearchable/buyable]
    F -- reject/takedown --> H[Rejected / inactive]
    G --> I[Manage stock\nadjust +/-, reason; ledger]
    G --> J[Edit price/title; archive]
    I --> G
```

- **SKU** unique per seller; **variant** = purchasable unit; **no oversell**; **stock ledger**; **reserved vs on-hand**. 
- Seller sees **only own products**. 

### 2.3 Order handling (per SubOrder) [MVP]

```mermaid
flowchart TD
    A[SubOrder received\npayment captured or COD accepted] --> B{Seller action}
    B -- confirm --> C[CONFIRMED\nstock committed]
    B -- cancel --> X[CANCELLED\nstock restored; refund triggered; commission reversed]
    C --> D[PREPARING]
    D --> E[READY_FOR_PICKUP]
    E --> F[OUT_FOR_DELIVERY]
    F --> G[DELIVERED]
    G --> H[COMPLETED\ndispute window passed / no dispute; payout eligible]
    G --> I[Dispute opened\npayout blocked]
    I --> J[Seller responds + evidence]
    J --> K[Admin resolves]
    K --> H
    K --> X
    C --> X
```

- Seller acts **only on own SubOrders**. Notifications on each change. Cancellation → **stock restore + refund + commission reversal**. Dispute → **payout blocked**. 

### 2.4 Payouts [MVP]

- Per-SubOrder net = subtotal − commission − refunds − adjustments (shipping/tax handled per `docs/BUSINESS_MODEL.md` §8). 
- Payout after SubOrder **COMPLETED** + dispute window **[ASM]**; batched schedule **[ASM-18]**; **minimum** **[ASM]**. 
- Seller views balance, pending, history, statement; payout account. **Admin executes** (or provider payout if verified ASM-08; **not assumed**). **No escrow.** 

---

## 3. Administrator journey

```mermaid
flowchart TD
    A[Admin login\nMFA recommended] --> B[Dashboard\nKPIs, queues]
    B --> C[Seller verification queue]
    C --> C1[Review docs + info]
    C1 --> C2[Approve / Reject / Needs-info]
    C2 --> C3[Suspend / Reactivate / Close]
    B --> D[Catalog moderation]
    D --> D1[Approve / Reject / Takedown / Restore]
    D --> D2[Manage categories / taxonomy]
    B --> E[Order oversight]
    E --> E1[View any Order + SubOrders + timeline]
    E1 --> E2[Manual cancellation]
    E1 --> E3[Execute refund]
    E1 --> E4[Block / release payout]
    B --> F[Dispute queue]
    F --> F1[Review evidence both sides]
    F1 --> F2[Resolve: refund buyer / release seller / partial]
    F2 --> F3[Adjust commission + payout; notify]
    B --> G[Payouts]
    G --> G1[Review pending; approve; mark paid; record ref; handle failure]
    B --> H[Commission config\nrate; per-seller; per-category; effective-dated]
    B --> I[User management\nview; suspend; roles]
    B --> J[Platform settings\nzones/shipping; payment; locale; content]
    B --> K[Audit log\nsecurity + sensitive actions]
    B --> L[Reports\nGMV; orders; sellers; refunds; disputes; commission; reconciliation]
```

- **Every sensitive admin action audit-logged.** 
- **No escrow;** payouts reflect recorded ledger; provider funds-flow verified separately (OQ-02). 

---

## 4. Order fulfillment journey (end-to-end, multi-seller)

### 4.1 Multi-seller order splitting [CONFIRMED core]

```mermaid
sequenceDiagram
    actor Buyer
    participant HN
    participant PSP as Payment Provider (licensed)
    participant SA as Seller A
    participant SB as Seller B
    participant Delivery

    Buyer->>HN: Checkout cart (A items + B items)
    HN->>HN: Validate price + stock (atomic reserve)
    HN->>HN: Create Order + split SubOrder A + SubOrder B
    HN->>HN: Compute shipping/tax per SubOrder + commission
    HN->>PSP: Create payment (whole Order total) [provider-agnostic; no invented capability]
    PSP-->>HN: Webhook payment captured (idempotent) OR COD accepted
    HN->>HN: Commit stock; mark Order placed; SubOrders awaiting seller
    par SubOrder A
        HN->>SA: Notify new SubOrder A
        SA->>HN: Confirm -> prepare -> ready -> out-for-delivery
        SA->>Delivery: Fulfill A
        Delivery->>Buyer: Deliver A
        SA->>HN: Mark delivered A
    and SubOrder B
        HN->>SB: Notify new SubOrder B
        SB->>HN: Confirm -> prepare -> ready -> out-for-delivery
        SB->>Delivery: Fulfill B
        Delivery->>Buyer: Deliver B
        SB->>HN: Mark delivered B
    end
    HN->>Buyer: Notifications per SubOrder
    Note over HN: Each SubOrder independently cancellable/refundable/disputable
    HN->>HN: After dispute window + no dispute -> SubOrder COMPLETED
    HN->>HN: Accrue seller payout net of commission
    HN->>SA: Payout (schedule) [no escrow; provider flow verified]
    HN->>SB: Payout (schedule)
```

### 4.2 Per-SubOrder fulfillment steps [MVP]
`AWAITING_PAYMENT → AWAITING_SELLER_CONFIRMATION → CONFIRMED → PREPARING → READY_FOR_PICKUP → OUT_FOR_DELIVERY → DELIVERED → COMPLETED`, with exits `CANCELLED`, and dispute overlay + `RETURN_*` **(P2)**. (COD variant: no `AWAITING_PAYMENT`; payment capture on delivery; then proceed.)

### 4.3 Cancellation flow [MVP] (`docs/BUSINESS_MODEL.md` §9.2)

```mermaid
flowchart TD
    A[Cancellation request\nbuyer / seller / admin] --> B{Eligible state?}
    B -- no --> Z[Reject + reason]
    B -- yes --> C[Cancel SubOrder/Order]
    C --> D[Restore reserved/on-hand stock]
    D --> E[Reverse commission pro-rata]
    E --> F{Payment captured?}
    F -- yes --> G[Issue refund via provider\nrecord PaymentTransaction\nadjust payout]
    F -- COD/not yet --> H[No charge / stop collection;\nadjust remittance]
    G --> I[Notify buyer + seller; audit]
    H --> I
```

### 4.4 Refund flow [MVP] (`docs/BUSINESS_MODEL.md` §9.3)

```mermaid
flowchart TD
    A[Buyer requests refund\nor seller/admin initiates] --> B[Create Refund request\nreason + items/amount]
    B --> C{Approve?}
    C -- seller approves --> D[Admin executes refund]
    C -- admin approves --> D
    C -- reject --> Z[Rejected + reason]
    D --> E[Provider refund\nrecord transaction\n**no invented capability**]
    E --> F[Reverse commission pro-rata; adjust payout; notify; audit]
```

### 4.5 Dispute flow [MVP] (`docs/BUSINESS_MODEL.md` §9.4)

```mermaid
flowchart TD
    A[Buyer opens dispute\nwithin window; reason + evidence] --> B[Payout blocked on SubOrder]
    B --> C[Notify seller + admin]
    C --> D[Seller responds + evidence\nwithin window]
    D --> E[Admin reviews both sides]
    E --> F{Resolution}
    F -- refund buyer --> G[Refund + reverse commission; seller payout reduced; notify; audit]
    F -- release seller --> H[No refund; payout proceeds; notify; audit]
    F -- partial --> I[Partial refund + partial reversal; notify; audit]
```

---

## 5. Order & SubOrder state machines

### 5.1 Order (top-level, customer order) [DESIGN]
```
PENDING_PAYMENT → PLACED → COMPLETED
        \            → CANCELLED
         → CANCELLED
```
- `PENDING_PAYMENT`: created; awaiting capture (or COD acceptance); reservation held; **auto-cancel + release stock after payment window** [ASM]. 
- `PLACED`: payment captured / COD accepted; SubOrders active. 
- `COMPLETED`: all SubOrders terminal. 
- `CANCELLED`: fully cancelled. 
- *(Refunds tracked per SubOrder + Payment; not a separate Order state. Payment state separate. Dispute separate.)*

### 5.2 SubOrder (per-seller) [DESIGN]
```mermaid
stateDiagram-v2
    [*] --> AWAITING_PAYMENT
    AWAITING_PAYMENT --> AWAITING_SELLER_CONFIRMATION: payment captured / COD accepted
    AWAITING_PAYMENT --> CANCELLED: payment failed / window expired / cancel
    AWAITING_SELLER_CONFIRMATION --> CONFIRMED: seller confirms
    AWAITING_SELLER_CONFIRMATION --> CANCELLED: seller/admin cancels / timeout [ASM]
    CONFIRMED --> PREPARING
    PREPARING --> READY_FOR_PICKUP
    READY_FOR_PICKUP --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    OUT_FOR_DELIVERY --> CONFIRMED: delivery failed -> reschedule
    DELIVERED --> COMPLETED: dispute window passed / no dispute
    CONFIRMED --> CANCELLED
    PREPARING --> CANCELLED
    DELIVERED --> DISPUTED: dispute opened (overlay; payout blocked)
    DISPUTED --> COMPLETED: resolved release seller
    DISPUTED --> CANCELLED: resolved refund buyer
    COMPLETED --> [*]
    CANCELLED --> [*]
```
- `CANCELLED`, `COMPLETED` terminal. `DISPUTED` overlay; resolution returns to `COMPLETED`/`CANCELLED`. **Refunds** tracked on `refundedMinor`; **payout** separate. Return logistics **(P2)**. *(DISPUTED shown as conceptual overlay; persisted as dispute record + payout block; see DATABASE_DESIGN.)*

### 5.3 Payment [DESIGN] (not provider-specific)
```
PENDING → CAPTURED → (PARTIALLY_)REFUNDED
        \ → FAILED
         → CANCELLED
```
COD: `PENDING → CAPTURED` on delivery + remittance tracking [ASM-10]. Exact provider states mapped to HN states; **no invented provider capability**; `AUTHORIZED`/`CAPTURED` split only if provider supports (verify).

### 5.4 Payout [DESIGN]
```
PENDING → APPROVED → PROCESSING → PAID
            \ → FAILED → (retry / CANCELLED)
```
No escrow; provider flow verified (OQ-02/OQ-04).

---

## 6. Edge cases & failure handling [DESIGN]

- **Out of stock at checkout:** block; inform; keep cart. 
- **Price changed:** inform; require re-confirm. 
- **Payment failure / timeout:** no partial charge without record; reservation released; retry; reconciliation. **Idempotent.** 
- **Webhook duplicate/out-of-order:** dedup by provider event id; idempotent; verify signature. 
- **Seller cancels after payment:** refund + restore stock + reverse commission. 
- **Partial cancellation/refund of items:** adjust SubOrder + commission pro-rata; others unaffected. 
- **Seller suspended with active orders:** finish in-flight; block new listings. [DESIGN] 
- **Buyer disputes:** payout blocked; admin resolves. 
- **COD not received / refused:** SubOrder cancel/refund handling; remittance adjust [ASM-10]. 
- **Delivery failed:** reschedule; cancel; refund. 
- **Network flakiness:** idempotency keys; safe retry; offline cart; SMS; graceful degradation. 
- **Double-submit checkout:** prevented by idempotency + DB constraints. 

---

## 7. Notifications per event [MVP; channels in-app + SMS + email; EN/AM; ASM-20]

Buyer: order placed; payment success/fail; SubOrder confirmed; preparing; out-for-delivery; delivered; cancellation; refund; dispute update; payment issue. Seller: new SubOrder; payment; cancellation; dispute; payout; verification result; stock low. Admin: verification submitted; dispute; payout; etc. (Detail `docs/REQUIREMENTS.md` FR-330+.)

---

## 8. Cross-cutting

- **Seller data isolation** on every seller step. **RBAC**. **Audit** on sensitive actions. **Idempotency**. **i18n EN/AM**. **Mobile-first** + variable connectivity. See `docs/SECURITY.md`, `docs/ARCHITECTURE.md`, `docs/REQUIREMENTS.md`.

*End of USER_FLOWS.*
