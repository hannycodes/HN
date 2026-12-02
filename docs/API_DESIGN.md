# HN — REST API Design

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Phase 3. **REST**, versioned, JSON. Node + NestJS. **No application code generated.** 
> Consistent with `docs/ARCHITECTURE.md`, `docs/DATABASE_DESIGN.md`, `docs/SECURITY.md`, `docs/REQUIREMENTS.md`. Labels **[CONFIRMED]/[DESIGN]/[ASSUMPTION]**.
> **No invented payment-provider capabilities; no escrow.** Payment webhook contract is HN-side; provider specifics verified (OQ-01/ASM-08).

---

## 1. Conventions

- **Base:** `https://api.<host>/api/v1`. **Version** in path `v1`. **HTTPS only.** 
- **JSON** `application/json`; **`application/problem+json`** errors. **UTF-8.** 
- **Naming:** kebab-case paths; camelCase JSON; plural resources. 
- **Auth:** `Authorization: Bearer <accessToken>` + rotating refresh; **httpOnly secure cookie** option; **RBAC**; **seller scoping**; **CSRF** if cookies. (`docs/SECURITY.md`.) 
- **IDs:** UUID. **Money:** integer minor units `amountMinor`; **BigInt serialized as string**; `currency:"ETB"`. 
- **Times:** ISO-8601 UTC. 
- **Idempotency:** `Idempotency-Key` header on **POST/PUT/PATCH/DELETE** that create/mutate (checkout, payment, cancel, refund, payout, stock adjust, webhook-adjacent). Replay returns same result. 
- **Correlation:** `X-Request-Id` in/out. 
- **Pagination:** `?cursor=&limit=` (cursor preferred) or `?page=&pageSize=`; response `{ data, pageInfo:{ nextCursor, hasMore, total? } }`. 
- **Filtering/sorting:** `?filter[field]=`, `?sort=field,-createdAt`, `?search=`. 
- **Rate limiting:** per-IP + per-user + per-route; `429`. 
- **Concurrency:** `ETag`/`If-Match` optional; `409` on conflict; stock conflicts `409`. 
- **Locale:** `Accept-Language: en|am`; `X-Locale`. **OpenAPI** generated; **semantic** resource model. 

### 1.1 Response envelope
```json
{ "data": { }, "meta": { "requestId": "...", "...": "..." } }
```
Lists: `{ "data": [...], "pageInfo": { "nextCursor": "...", "hasMore": true }, "meta": {...} }`.

### 1.2 Errors (`application/problem+json`)
```json
{ "type":"https://hn/errors/out-of-stock", "title":"Out of stock", "status":409,
  "detail":"...", "instance":"/api/v1/checkout", "code":"OUT_OF_STOCK",
  "retryable":false, "requestId":"...", "errors":[{"field":"items[0].quantity","message":"..."}] }
```
**Codes:** `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `OUT_OF_STOCK`, `PRICE_CHANGED`, `IDEMPOTENCY_CONFLICT`, `PAYMENT_FAILED`, `SELLER_NOT_VERIFIED`, `RATE_LIMITED`, `PRECONDITION_FAILED`, `INTERNAL`. **No internal leakage.**

### 1.3 HTTP status
`200/201/202/204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, `503`.

---

## 2. Authentication & authorization endpoints

```
POST   /auth/register                 {email|phone, password, name, locale} -> tokens
POST   /auth/login                    {email|phone, password} -> tokens
POST   /auth/logout
POST   /auth/refresh                  rotate refresh; revoke old
POST   /auth/forgot-password
POST   /auth/reset-password
POST   /auth/otp/request              {target, purpose} (rate-limited)
POST   /auth/otp/verify               {target, code}
POST   /auth/verify-email | /auth/verify-phone
GET    /auth/me                       current user + roles + seller summary
PATCH  /auth/me                       profile/locale
POST   /auth/mfa/enroll  | /auth/mfa/verify        [recommended; admin; P1]
```
**RBAC guards:** `buyer`, `seller` (+ `sellerId` scope), `admin`. **Seller scoping** injected; seller can't access other sellers. **Admin-only** `/admin/*`.

---

## 3. Resource endpoints (REST)

> Seller routes `/seller/*` require `seller` + isolation; admin `/admin/*` require `admin`. Buyer `/me/*`. Guest where noted.

### 3.1 Addresses
```
GET/POST /me/addresses ; GET/PATCH/DELETE /me/addresses/{id} ; POST /me/addresses/{id}/default
```

### 3.2 Catalog & categories
```
GET /categories ; GET /categories/{id} ; GET /categories/tree
GET /products?search&category&minPrice&maxPrice&seller&inStock&sort&cursor&limit
GET /products/{id} | /products/{slug}
GET /products/{id}/variants
GET /sellers/{slug} ; GET /sellers/{slug}/products
```
**Search** `GET /search?q=&...`. 

### 3.3 Seller onboarding (`/seller`)
```
POST /seller/register ; GET /seller/me ; PATCH /seller/me
GET/PUT /seller/store
POST /seller/documents (multipart) ; GET /seller/documents ; DELETE /seller/documents/{id}
GET/POST /seller/payout-accounts ; PATCH/DELETE /seller/payout-accounts/{id}
POST /seller/verification/submit
PATCH /seller/terms/accept
```

### 3.4 Seller catalog & inventory (`/seller`, isolated)
```
GET/POST /seller/products ; GET/PATCH /seller/products/{id} ; DELETE(archive) /seller/products/{id}
POST /seller/products/{id}/variants ; PATCH/DELETE /seller/products/{id}/variants/{vid}
POST /seller/products/{id}/images (multipart) ; DELETE .../images/{img}
GET /seller/inventory ; GET /seller/inventory/{variantId}
PATCH /seller/inventory/{variantId} {onHand}        // set
POST  /seller/inventory/{variantId}/adjust {delta, reason}   // Idempotency-Key; ledger
GET /seller/inventory/movements?variantId=
```

### 3.5 Cart (guest + account)
```
GET /cart ; POST /cart/items {variantId, quantity} ; PATCH /cart/items/{id} {quantity}
DELETE /cart/items/{id} ; DELETE /cart ; POST /cart/merge
```
Guest cart via `X-Cart-Session` / cookie; merge on login.

### 3.6 Checkout & orders
```
POST /checkout/quote      {cart, address, deliverySelections, paymentMethod} -> re-validate; totals; split preview; shipping; tax; commission summary
POST /checkout            {Idempotency-Key, ...} -> create Order + SubOrders + Payment; payment instructions   // atomic; no oversell
GET  /orders/{id} | /orders/by-number/{n} ; GET /me/orders ; GET /orders/{id}/timeline
POST /orders/{id}/cancel  {reason}        // buyer-eligible; Idempotency-Key
GET  /guest/orders/{orderNumber}?phone=   // guest lookup [DESIGN; OQ-07]
```

### 3.7 Payments
```
POST /payments/{orderId}/...                // initiate via chosen provider; provider-agnostic
GET  /payments/{id} ; GET /orders/{id}/payments ; GET /orders/{id}/transactions
POST /payments/{id}/retry
POST /webhooks/payments/{provider}          // provider -> HN; SIGNED; idempotent; returns 200 fast
```
**Payment notes:** **no invented provider capability**; provider verified; **no escrow**; **no PAN**; COD is platform logic [ASM-10]; exact provider endpoints abstracted behind `PaymentProvider`. HN exposes its own `Payment`/`PaymentTransaction` reads.

### 3.8 Seller order handling (`/seller`, isolated; own SubOrders only)
```
GET /seller/sub-orders?status=&cursor= ; GET /seller/sub-orders/{id}
POST /seller/sub-orders/{id}/confirm
POST /seller/sub-orders/{id}/prepare
POST /seller/sub-orders/{id}/ready
POST /seller/sub-orders/{id}/ship          {carrier, trackingNumber}
POST /seller/sub-orders/{id}/delivered     {proofOfDelivery?}
POST /seller/sub-orders/{id}/cancel        {reason}    // Idempotency-Key; restore stock; reverse commission; refund
```
Allowed transitions validated server-side (`docs/USER_FLOWS.md` §5).

### 3.9 Cancellation, refunds & disputes
```
POST /orders/{orderId}/cancel  |  /orders/{orderId}/sub-orders/{subId}/cancel     {reason} // Idempotency-Key
GET  /orders/{id}/cancellations
POST /orders/{orderId}/sub-orders/{subId}/refunds/request  {reason, items?, amountMinor?, evidence} // buyer
GET  /refunds/{id} ; GET /orders/{id}/refunds
POST /seller/sub-orders/{id}/refunds/{refundId}/approve|reject
POST /orders/{orderId}/sub-orders/{subId}/disputes  {reason, description, evidence}   // buyer
GET  /disputes/{id} ; POST /disputes/{id}/messages ; POST /disputes/{id}/evidence
POST /seller/disputes/{id}/respond  {sellerResponse, evidence}
```

### 3.10 Commissions & payouts (`/seller`, isolated; **no escrow**)
```
GET /seller/commissions?subOrder=&cursor=
GET /seller/balance                     // derived from payout ledger
GET /seller/payouts ; GET /seller/payouts/{id} ; GET /seller/payouts/{id}/statement
```
Seller **cannot** create payouts; admin executes.

### 3.11 Notifications
```
GET /me/notifications?unread= ; POST /me/notifications/{id}/read ; POST /me/notifications/read-all
GET/PATCH /me/notification-preferences
```

### 3.12 Media
```
POST /media/uploads (signed) ; POST /media/{id} ; GET /media/{id}(signed for private docs)
```

---

## 4. Admin endpoints (`/admin`, `admin` role, audit-logged)

```
// sellers / verification
GET /admin/sellers?status= ; GET /admin/sellers/{id}
PATCH /admin/sellers/{id}/status {status, reason}              // ACTIVE/SUSPENDED/CLOSED
GET /admin/seller-verifications?status= ; GET /admin/sellers/{id}/documents (secure)
POST /admin/seller-verifications/{id}/approve|reject|needs-info {notes}
POST /admin/sellers/{id}/reverify
// catalog / moderation / categories
GET /admin/products ; POST /admin/products/{id}/approve|reject|takedown|restore {reason}
CRUD /admin/categories ; PATCH order
POST /admin/products/{id}/report...   (reporting P1)
// orders / disputes / refunds
GET /admin/orders ; GET /admin/orders/{id} ; GET /admin/sub-orders...
POST /admin/orders/{id}/cancel | /admin/sub-orders/{id}/cancel {reason}     // Idempotency-Key
POST /admin/refunds/{id}/approve ; POST /admin/refunds/{id}/execute {reference}  // Idempotency-Key
POST /admin/refunds {orderId, subOrderId, amountMinor, reason}             // initiate
GET /admin/disputes ; POST /admin/disputes/{id}/resolve {resolution, notes, refundAmountMinor?}
POST /admin/sub-orders/{id}/payout-block | /payout-release
// payouts / commissions / users / settings
GET /admin/payouts ; POST /admin/payouts/{id}/approve ; POST /admin/payouts/{id}/mark-paid {reference}
POST /admin/payouts/{id}/fail {reason} ; POST /admin/payouts/run {period}  // generate batch
GET/POST/PATCH /admin/commission-rules
GET/PATCH /admin/settings
GET/PATCH /admin/users/{id} ; POST /admin/users/{id}/suspend
GET /admin/audit-log
GET /admin/reconciliation ; GET /admin/reports/... (P1)
```

---

## 5. Order splitting API flow **[core]**

```mermaid
sequenceDiagram
    actor Buyer
    participant API
    actor SellerA
    actor SellerB
    Buyer->>API: POST /checkout/quote (multi-seller cart, address, delivery)
    API-->>Buyer: re-validated totals + split preview per seller + shipping + tax
    Buyer->>API: POST /checkout (Idempotency-Key, paymentMethod)
    API-->>Buyer: 201 Order{orderNumber, subOrders[], payment{instructions}, totals}
    Note over Buyer,API: pay; signed idempotent webhook -> CAPTURED
    par per seller
        SellerA->>API: POST /seller/sub-orders/{a}/confirm -> prepare -> ready -> ship -> delivered
    and
        SellerB->>API: POST /seller/sub-orders/{b}/confirm -> prepare -> ready -> ship -> delivered
    end
    Buyer->>API: GET /orders/{id} (per-SubOrder timeline)
    API-->>SellerA: GET /seller/balance / payouts (own; isolated; no escrow)
    API-->>SellerB: GET /seller/balance / payouts (own; isolated; no escrow)
```

**Order-splitting response example [shape, not data]:**
```json
{ "data": { "orderNumber":"HN-XXXX", "status":"PENDING_PAYMENT", "currency":"ETB",
  "totals":{"subtotalMinor":"...","shippingMinor":"...","taxMinor":"...","totalMinor":"..."},
  "subOrders":[
    {"subOrderNumber":"...","sellerId":"...","status":"AWAITING_PAYMENT","subtotalMinor":"...","shippingMinor":"...","taxMinor":"...","commissionMinor":"...","items":[...]},
    {"subOrderNumber":"...","sellerId":"...","status":"AWAITING_PAYMENT","...":"..."} ],
  "payment":{"provider":"...","method":"...","status":"PENDING","amountMinor":"...","instructions":{ } }
}}
```
*(Money strings; commission exposed; **no escrow**.)*

---

## 6. Idempotency

- `Idempotency-Key` unique; store request hash + response; replay returns stored; conflict `409 IDEMPOTENCY_CONFLICT`. **Checkout, payment, cancel, refund, payout, stock adjust, webhook.** `IdempotencyKey` table. 

---

## 7. Webhooks (inbound, signed, idempotent) **[no invented provider capability]**

- `POST /webhooks/payments/{provider}`. **Verify signature** (provider secret; constant-time); **reject unverified**; **dedup `WebhookEvent(provider, providerEventId)`**; **ordering-tolerant**; **fast 200**; **async processing**; **reconciliation**. HN maps provider events to `PaymentStatus`. **No assumed provider event names/schema**; adapter per provider. COD remittance webhook/endpoint per provider [ASM-10]. 

---

## 8. Seller data isolation (API)

- Seller routes scoped to authenticated `sellerId`; can't pass another seller id; **403**; SubOrders filtered `sellerId`; payouts/docs own; admin separate. **RLS** + tests. 

---

## 9. Versioning, deprecation, rate limiting, security

- `v1`; additive changes; `Deprecation`/`Sunset`. **Rate limits**; **429**. **RBAC**; **CSRF**; **secure headers**; **CORS**; **no PII logs**; **`docs/SECURITY.md`.**

---

## 10. OpenAPI & testing

- OpenAPI 3 generated from code; contract tests; schema validation; examples; SDKs later. 

---

## 11. Confirmed vs design vs assumption

- **[CONFIRMED]** REST; provider-agnostic payments; no invented capability; no escrow; RBAC; isolation; idempotency; order splitting. **[DESIGN]** envelope/errors/routes/state transitions. **[ASSUMPTION]** provider; exact payment methods; hosting. 

*End of API_DESIGN.*
