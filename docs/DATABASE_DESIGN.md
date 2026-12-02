# HN — Database Design

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Phase 3. PostgreSQL + Prisma ORM. **No application code or migration generated in this phase**; schema below is an **illustrative sketch**, not a runnable file.
> Consistent with `docs/ARCHITECTURE.md`, `docs/REQUIREMENTS.md`, `docs/BUSINESS_MODEL.md`, `docs/USER_FLOWS.md`. Labels **[CONFIRMED]/[DESIGN]/[ASSUMPTION]**.

---

## 1. Principles

- **PostgreSQL 16+ [DESIGN]; Prisma.** **ACID.** 
- **Primary keys:** `UUID` (`@db.Uuid`, `gen_random_uuid()`); opaque; not enumerable. 
- **Money:** **integer minor units** `amountMinor: BigInt`; **currency `ETB`**; **no floats**; **half-up** rounding; **1 ETB = 100**. **Serialize BigInt as string** in API. (Prisma `BigInt`.) 
- **Timestamps:** `createdAt`, `updatedAt` UTC `TIMESTAMPTZ`; store UTC; display **Africa/Addis_Ababa**. 
- **Soft delete** `deletedAt` for restorable entities; **orders/financials never hard-deleted**. 
- **Append-only** immutable tables for financials/audit: `PaymentTransaction`, `StockMovement`, `Commission`, `PayoutLedgerEntry`, `OrderEvent`, `OrderStatusHistory`, `AuditLog`, `WebhookEvent`. Corrections = new rows. 
- **Snapshots:** order lines snapshot title/SKU/price; order snapshots shipping address. 
- **Seller tenancy:** `sellerId` on seller-owned tables; **RLS** defense-in-depth + app scoping. 
- **Enums** for status/type. 
- **`citext`/lowercase + unique** for email/slug/sku. 
- **Prisma notes:** `@db.Uuid`, `@db.Text`, `Json`, `BigInt`, enums; raw SQL for `CHECK`, partial indexes, RLS, `SELECT FOR UPDATE`; `$transaction`. **No schema generated now.**

---

## 2. Naming & conventions

- snake_case columns; camelCase in Prisma; plural snake_case tables. 
- `*_id` FKs; `*Minor` money; `*At` timestamps; `is*`/`has*` booleans. 
- Enums `SCREAMING_SNAKE`. 

---

## 3. Entity-Relationship diagram (core; simplified)

```mermaid
erDiagram
    USER ||--o{ ADDRESS : has
    USER ||--o| SELLER : "owns"
    USER ||--o{ CART : has
    USER ||--o{ ORDER : places
    USER ||--o{ NOTIFICATION : receives
    SELLER ||--o{ SELLER_VERIFICATION : has
    SELLER ||--o{ SELLER_DOCUMENT : has
    SELLER ||--o{ PAYOUT_ACCOUNT : has
    SELLER ||--o{ PRODUCT : sells
    SELLER ||--o{ SUB_ORDER : "fulfills"
    SELLER ||--o{ PAYOUT : receives
    SELLER ||--o{ INVENTORY_LOCATION : has
    CATEGORY ||--o{ CATEGORY : "parent"
    CATEGORY ||--o{ PRODUCT : classifies
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT ||--o{ PRODUCT_IMAGE : has
    PRODUCT_VARIANT ||--o{ INVENTORY_ITEM : "tracked"
    INVENTORY_LOCATION ||--o{ INVENTORY_ITEM : at
    INVENTORY_ITEM ||--o{ STOCK_MOVEMENT : ledger
    CART ||--o{ CART_ITEM : has
    CART_ITEM }o--|| PRODUCT_VARIANT : references
    ORDER ||--o{ SUB_ORDER : splits
    ORDER ||--o{ PAYMENT : has
    ORDER }o--|| ADDRESS : shipsTo
    SUB_ORDER ||--o{ ORDER_ITEM : has
    SUB_ORDER ||--o{ COMMISSION : has
    SUB_ORDER ||--o{ SHIPMENT : has
    SUB_ORDER ||--o{ CANCELLATION : has
    SUB_ORDER ||--o{ REFUND : has
    SUB_ORDER ||--o{ DISPUTE : has
    SUB_ORDER ||--o{ ORDER_EVENT : has
    SUB_ORDER ||--o{ PAYOUT_ITEM : paidVia
    ORDER_ITEM }o--|| PRODUCT_VARIANT : snapshot
    PAYMENT ||--o{ PAYMENT_TRANSACTION : has
    REFUND ||--o{ REFUND_ITEM : has
    PAYOUT ||--o{ PAYOUT_ITEM : has
    PAYOUT ||--o{ PAYOUT_LEDGER_ENTRY : has
    DISPUTE ||--o{ DISPUTE_EVIDENCE : has
    DISPUTE ||--o{ DISPUTE_MESSAGE : has
    SELLER ||--o{ COMMISSION_RULE : has
```

---

## 4. Enums

```
UserRole:            BUYER, SELLER, ADMIN
UserStatus:          ACTIVE, SUSPENDED, CLOSED
SellerStatus:        PENDING_VERIFICATION, ACTIVE, SUSPENDED, CLOSED
VerificationStatus:  DRAFT, SUBMITTED, UNDER_REVIEW, APPROVED, REJECTED, NEEDS_INFO
SellerDocumentType:  COMMERCIAL_REGISTRATION, TRADE_LICENSE, TIN, VAT_CERTIFICATE, ID_CARD, PROOF_OF_ADDRESS, BANK_PROOF, FAYDA, OTHER
DocumentStatus:      PENDING, VERIFIED, REJECTED
PayoutAccountType:   BANK, MOBILE_MONEY
PayoutAccountStatus: PENDING, VERIFIED, REJECTED
CategoryStatus:      ACTIVE, INACTIVE
ProductStatus:       DRAFT, ACTIVE, ARCHIVED
ModerationStatus:    PENDING, APPROVED, REJECTED, TAKEDOWN
VariantStatus:       ACTIVE, INACTIVE
CartStatus:          ACTIVE, CONVERTED, ABANDONED
OrderStatus:         PENDING_PAYMENT, PLACED, COMPLETED, CANCELLED
SubOrderStatus:      AWAITING_PAYMENT, AWAITING_SELLER_CONFIRMATION, CONFIRMED, PREPARING,
                     READY_FOR_PICKUP, OUT_FOR_DELIVERY, DELIVERED, COMPLETED, CANCELLED
PaymentStatus:       PENDING, CAPTURED, PARTIALLY_REFUNDED, REFUNDED, FAILED, CANCELLED
PaymentMethod:       MOBILE_MONEY, BANK_TRANSFER, COD, CARD   // which are enabled per provider; NOT assumed
PaymentTransactionType: CHARGE, REFUND, PAYOUT, FEE, COD_REMITTANCE, ADJUSTMENT
CommissionStatus:    PENDING, ACCRUED, REVERSED, PAID, PARTIALLY_REVERSED
PayoutStatus:        PENDING, APPROVED, PROCESSING, PAID, FAILED, CANCELLED
ShipmentStatus:      PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, FAILED, RETURNED
CancellationStatus:  REQUESTED, APPROVED, REJECTED, COMPLETED
CancelledBy:         BUYER, SELLER, ADMIN, SYSTEM
RefundStatus:        REQUESTED, APPROVED, PROCESSING, COMPLETED, REJECTED, FAILED
RefundType:          FULL, PARTIAL
DisputeStatus:       OPEN, SELLER_RESPONSE, UNDER_REVIEW, RESOLVED_REFUND_BUYER, RESOLVED_RELEASE_SELLER, RESOLVED_PARTIAL, CLOSED
DisputeReason:       NOT_RECEIVED, NOT_AS_DESCRIBED, DAMAGED, WRONG_ITEM, PAYMENT_ISSUE, OTHER
DisputeResolution:   REFUND_BUYER, RELEASE_SELLER, PARTIAL_REFUND
NotificationChannel: IN_APP, SMS, EMAIL
StockMovementType:   RESERVE, RELEASE, COMMIT, RESTORE, ADJUST, RETURN, INITIAL
```

---

## 5. Illustrative Prisma-style schema sketch

*(Documentation only; not a generated schema; Prisma syntax simplified; add `@db.*`, `@@index`, `@@unique`, `CHECK` via raw SQL at implementation.)*

```prisma
model User {
  id            String   @id @default(uuid()) @db.Uuid
  email         String?  @unique
  phone         String?  @unique           // +251...
  phoneVerified Boolean  @default(false)
  emailVerified Boolean  @default(false)
  passwordHash  String?
  name          String?
  locale        String   @default("en")    // en | am
  timezone      String   @default("Africa/Addis_Ababa")
  role          UserRole @default(BUYER)
  status        UserStatus @default(ACTIVE)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  deletedAt     DateTime?

  addresses     Address[]
  carts         Cart[]
  orders        Order[]
  seller        Seller?
  notifications Notification[]
  @@index([role, status])
}

model RefreshToken {
  id        String   @id @default(uuid()) @db.Uuid
  userId    String   @db.Uuid
  tokenHash String   @unique
  expiresAt DateTime
  revokedAt DateTime?
  createdAt DateTime @default(now())
  @@index([userId])
}

model OtpCode {
  id        String   @id @default(uuid()) @db.Uuid
  userId    String?  @db.Uuid
  target    String                        // phone/email
  purpose   String                        // LOGIN|VERIFY|RESET
  codeHash  String
  expiresAt DateTime
  attempts  Int      @default(0)
  consumedAt DateTime?
  createdAt DateTime @default(now())
  @@index([target, purpose])
}

model Address {
  id           String @id @default(uuid()) @db.Uuid
  userId       String @db.Uuid
  recipientName String
  phone        String
  line1        String
  line2        String?
  subCity      String                         // Addis Ababa sub-city
  city         String @default("Addis Ababa")
  kebele       String?
  landmark     String?
  notes        String?
  country      String @default("Ethiopia")
  isDefault    Boolean @default(false)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  @@index([userId])
}

model Seller {
  id               String       @id @default(uuid()) @db.Uuid
  userId           String       @unique @db.Uuid
  legalName        String
  businessType     String?
  displayName      String
  slug             String       @unique
  contactPhone     String
  contactEmail     String?
  addressLine      String?
  subCity          String?
  city             String       @default("Addis Ababa")
  tin              String?                    // verify; secure
  vatRegistered    Boolean      @default(false)
  status           SellerStatus @default(PENDING_VERIFICATION)
  commissionRateBps Int?                       // per-seller override
  storeLogoKey     String?
  storeBio         String?
  createdAt        DateTime     @default(now())
  updatedAt        DateTime     @updatedAt

  products         Product[]
  subOrders        SubOrder[]
  verifications    SellerVerification[]
  documents        SellerDocument[]
  payoutAccounts   PayoutAccount[]
  payouts          Payout[]
  locations        InventoryLocation[]
  commissionRules  CommissionRule[]
  @@index([status])
}

model SellerVerification {
  id          String             @id @default(uuid()) @db.Uuid
  sellerId    String             @db.Uuid
  status      VerificationStatus @default(DRAFT)
  submittedAt DateTime?
  reviewedAt  DateTime?
  reviewedBy  String?            @db.Uuid   // admin user id
  notes       String?
  createdAt   DateTime           @default(now())
  updatedAt   DateTime           @updatedAt
  @@index([sellerId, status])
}

model SellerDocument {
  id          String             @id @default(uuid()) @db.Uuid
  sellerId    String             @db.Uuid
  type        SellerDocumentType
  storageKey  String                          // PRIVATE object storage; not public
  status      DocumentStatus     @default(PENDING)
  verifiedBy  String?            @db.Uuid
  verifiedAt  DateTime?
  uploadedAt  DateTime           @default(now())
  @@index([sellerId, type])
}

model PayoutAccount {
  id            String             @id @default(uuid()) @db.Uuid
  sellerId      String             @db.Uuid
  type          PayoutAccountType
  providerName  String?                       // bank name / mobile money provider
  accountHolder String
  accountNumber String                          // sensitive; masked in API; encrypted at rest
  verified      Boolean            @default(false)
  status        PayoutAccountStatus @default(PENDING)
  isDefault     Boolean            @default(false)
  createdAt     DateTime           @default(now())
  updatedAt     DateTime           @updatedAt
  @@index([sellerId])
}

model Category {
  id        String         @id @default(uuid()) @db.Uuid
  parentId  String?        @db.Uuid
  nameEn    String
  nameAm    String?
  slug      String         @unique
  sortOrder Int            @default(0)
  status    CategoryStatus @default(ACTIVE)
  createdAt DateTime       @default(now())
  updatedAt DateTime       @updatedAt
  children  Category[]    @relation("CatTree")
  parent    Category?     @relation("CatTree", fields:[parentId], references:[id])
  products  Product[]
  @@index([parentId, sortOrder])
}

model Product {
  id               String           @id @default(uuid()) @db.Uuid
  sellerId         String           @db.Uuid
  categoryId       String           @db.Uuid
  title            String
  titleAm          String?
  description      String?
  descriptionAm    String?
  brand            String?
  condition        String?
  status           ProductStatus    @default(DRAFT)
  moderationStatus ModerationStatus @default(PENDING)
  slug             String
  createdAt        DateTime         @default(now())
  updatedAt        DateTime         @updatedAt
  deletedAt        DateTime?
  variants         ProductVariant[]
  images           ProductImage[]
  @@unique([sellerId, slug])
  @@index([sellerId, status, moderationStatus])
  @@index([categoryId, status])
}

model ProductVariant {
  id                 String        @id @default(uuid()) @db.Uuid
  productId          String        @db.Uuid
  sku                String                          // unique per seller
  name               String?
  attributes         Json          @default("{}")     // {size,color,...}
  priceMinor         BigInt                          // ETB minor units
  compareAtPriceMinor BigInt?
  barcode            String?
  isDefault          Boolean       @default(false)
  status             VariantStatus @default(ACTIVE)
  createdAt          DateTime      @default(now())
  updatedAt          DateTime      @updatedAt
  inventoryItems     InventoryItem[]
  @@index([productId])
  // unique seller SKU enforced via composite on (sellerId, sku) at impl (denorm sellerId or trigger)
}

model ProductImage {
  id        String @id @default(uuid()) @db.Uuid
  productId String @db.Uuid
  variantId String? @db.Uuid
  storageKey String
  altText   String?
  sortOrder Int    @default(0)
  createdAt DateTime @default(now())
  @@index([productId, sortOrder])
}

model InventoryLocation {
  id        String  @id @default(uuid()) @db.Uuid
  sellerId  String  @db.Uuid
  name      String
  line1     String?
  subCity   String?
  city      String  @default("Addis Ababa")
  isDefault Boolean @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  @@index([sellerId])
}

model InventoryItem {
  id             String  @id @default(uuid()) @db.Uuid
  variantId      String  @db.Uuid
  locationId     String  @db.Uuid
  onHand         Int     @default(0)
  reserved       Int     @default(0)
  reorderLevel   Int     @default(0)
  updatedAt      DateTime @updatedAt
  // available = onHand - reserved (DB-generated or app); CHECK (onHand>=0); CHECK (reserved>=0); CHECK (reserved<=onHand) etc.
  @@unique([variantId, locationId])
  @@index([variantId])
}

model StockMovement {            // append-only inventory ledger
  id             String @id @default(uuid()) @db.Uuid
  variantId      String @db.Uuid
  locationId     String @db.Uuid
  type           StockMovementType
  quantityDelta  Int                            // onHand delta
  reservedDelta  Int    @default(0)
  referenceType  String?                         // ORDER|SUB_ORDER|ADJUSTMENT|RETURN
  referenceId    String? @db.Uuid
  actorUserId    String? @db.Uuid
  note           String?
  createdAt      DateTime @default(now())
  @@index([variantId, createdAt])
  @@index([referenceType, referenceId])
}

model Cart {
  id        String     @id @default(uuid()) @db.Uuid
  userId    String?    @db.Uuid
  sessionId String?                            // guest
  currency  String     @default("ETB")
  status    CartStatus @default(ACTIVE)
  expiresAt DateTime?
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
  items     CartItem[]
  @@index([userId]); @@index([sessionId])
}

model CartItem {
  id             String @id @default(uuid()) @db.Uuid
  cartId         String @db.Uuid
  variantId      String @db.Uuid
  sellerId       String @db.Uuid                 // denorm for grouping/isolation
  quantity       Int
  unitPriceMinor BigInt                          // snapshot for display; re-validated at checkout
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  @@unique([cartId, variantId])
  @@index([cartId])
}

model Order {
  id                String      @id @default(uuid()) @db.Uuid
  orderNumber       String      @unique               // human, e.g. HN-XXXX
  userId            String?     @db.Uuid              // null guest
  guestEmail        String?
  guestPhone        String?
  status            OrderStatus @default(PENDING_PAYMENT)
  currency          String      @default("ETB")
  subtotalMinor     BigInt      @default(0)
  shippingMinor     BigInt      @default(0)
  taxMinor          BigInt      @default(0)
  discountMinor     BigInt      @default(0)
  totalMinor        BigInt      @default(0)
  paidMinor         BigInt      @default(0)
  refundedMinor     BigInt      @default(0)
  shippingAddress   Json                              // snapshot
  contactPhone      String
  contactEmail      String?
  notes             String?
  paymentMethod     PaymentMethod?
  idempotencyKey    String?    @unique
  placedAt          DateTime?
  paymentDeadlineAt DateTime?
  createdAt         DateTime    @default(now())
  updatedAt         DateTime    @updatedAt
  subOrders         SubOrder[]
  payments          Payment[]
  events            OrderEvent[]
  @@index([userId, createdAt]); @@index([status])
}

model SubOrder {                  // per-seller order
  id                String          @id @default(uuid()) @db.Uuid
  orderId           String          @db.Uuid
  sellerId          String          @db.Uuid
  subOrderNumber    String          @unique
  status            SubOrderStatus  @default(AWAITING_PAYMENT)
  subtotalMinor     BigInt          @default(0)
  shippingMinor     BigInt          @default(0)
  taxMinor          BigInt          @default(0)
  discountMinor     BigInt          @default(0)
  totalMinor        BigInt          @default(0)
  commissionMinor   BigInt          @default(0)
  refundedMinor     BigInt          @default(0)
  netPayoutMinor    BigInt          @default(0)   // derived cache; ledger authoritative
  shippingAddress   Json
  confirmedAt       DateTime?
  deliveredAt       DateTime?
  completedAt       DateTime?
  cancelledAt       DateTime?
  payoutStatus      PayoutStatus    @default(PENDING)
  createdAt         DateTime        @default(now())
  updatedAt         DateTime        @updatedAt
  order             Order           @relation(fields:[orderId], references:[id])
  seller            Seller          @relation(fields:[sellerId], references:[id])
  items             OrderItem[]
  commissions       Commission[]
  shipments         Shipment[]
  events            OrderEvent[]
  @@index([orderId]); @@index([sellerId, status]); @@index([sellerId, createdAt])
}

model OrderItem {
  id                String @id @default(uuid()) @db.Uuid
  orderId           String @db.Uuid
  subOrderId        String @db.Uuid
  sellerId          String @db.Uuid
  variantId         String? @db.Uuid                 // nullable if variant removed
  productId         String? @db.Uuid
  productTitle      String                           // snapshot
  variantTitle      String?                          // snapshot
  sku               String                           // snapshot
  unitPriceMinor    BigInt                           // snapshot
  quantity          Int
  lineTotalMinor    BigInt                           // snapshot
  taxMinor          BigInt    @default(0)
  commissionMinor   BigInt    @default(0)
  refundedQuantity  Int       @default(0)
  createdAt         DateTime  @default(now())
  @@index([subOrderId]); @@index([orderId]); @@index([sellerId])
}

model OrderEvent {                // append-only timeline
  id         String @id @default(uuid()) @db.Uuid
  orderId    String @db.Uuid
  subOrderId String? @db.Uuid
  type       String                                  // PLACED, PAID, CONFIRMED, ...
  message    String?
  actorType  String?                                 // BUYER|SELLER|ADMIN|SYSTEM
  actorId    String? @db.Uuid
  metadata   Json   @default("{}")
  createdAt  DateTime @default(now())
  @@index([orderId, createdAt]); @@index([subOrderId, createdAt])
}

model Payment {
  id                String        @id @default(uuid()) @db.Uuid
  orderId           String        @db.Uuid
  userId            String?       @db.Uuid
  provider          String                         // provider name; verified; no invented
  method            PaymentMethod
  status            PaymentStatus @default(PENDING)
  amountMinor       BigInt
  currency          String        @default("ETB")
  providerPaymentId String?
  providerReference String?
  idempotencyKey    String?       @unique
  capturedAt        DateTime?
  createdAt         DateTime      @default(now())
  updatedAt         DateTime      @updatedAt
  transactions      PaymentTransaction[]
  @@index([orderId]); @@index([provider, providerPaymentId])
}

model PaymentTransaction {        // append-only
  id                    String @id @default(uuid()) @db.Uuid
  paymentId             String @db.Uuid
  orderId               String @db.Uuid
  type                  PaymentTransactionType
  amountMinor           BigInt
  currency              String @default("ETB")
  provider              String?
  providerTransactionId String?
  providerStatus        String?
  rawProviderPayload    Json   @default("{}")
  createdAt             DateTime @default(now())
  @@index([paymentId, createdAt]); @@index([orderId])
  @@unique([provider, providerTransactionId])
}

model WebhookEvent {              // idempotent webhook ingestion
  id               String @id @default(uuid()) @db.Uuid
  provider         String
  providerEventId  String
  type             String
  payload          Json
  signatureValid   Boolean @default(false)
  receivedAt       DateTime @default(now())
  processedAt      DateTime?
  processingError  String?
  @@unique([provider, providerEventId])
  @@index([provider, type])
}

model IdempotencyKey {
  id            String @id @default(uuid()) @db.Uuid
  key           String @unique
  userId        String? @db.Uuid
  endpoint      String
  requestHash   String
  responseCode  Int?
  responseBody  Json?
  createdAt     DateTime @default(now())
  expiresAt     DateTime
  @@index([userId]); @@index([expiresAt])
}

model CommissionRule {
  id             String @id @default(uuid()) @db.Uuid
  scope          String                              // PLATFORM|SELLER|CATEGORY
  sellerId       String? @db.Uuid
  categoryId     String? @db.Uuid
  rateBps        Int                                 // basis points
  perOrderFeeMinor BigInt @default(0)
  perItemFeeMinor  BigInt @default(0)
  effectiveFrom  DateTime
  effectiveTo    DateTime?
  createdAt      DateTime @default(now())
  @@index([scope, sellerId, categoryId, effectiveFrom])
}

model Commission {                 // append-only per SubOrder (+ item link)
  id             String           @id @default(uuid()) @db.Uuid
  subOrderId     String           @db.Uuid
  orderItemId    String?          @db.Uuid
  sellerId       String           @db.Uuid
  baseMinor      BigInt                            // item subtotal excl shipping/tax
  rateBps        Int
  amountMinor    BigInt
  reversedMinor  BigInt           @default(0)
  status         CommissionStatus @default(ACCRUED)
  createdAt      DateTime         @default(now())
  @@index([subOrderId]); @@index([sellerId, status])
}

model Payout {                     // seller payout batch
  id               String       @id @default(uuid()) @db.Uuid
  sellerId         String       @db.Uuid
  status           PayoutStatus @default(PENDING)
  amountMinor      BigInt
  currency         String       @default("ETB")
  periodStart      DateTime?
  periodEnd        DateTime?
  payoutAccountId  String?      @db.Uuid
  provider         String?
  providerPayoutId String?
  reference        String?                         // manual reference
  initiatedAt      DateTime?
  paidAt           DateTime?
  failureReason    String?
  createdAt        DateTime     @default(now())
  updatedAt        DateTime     @updatedAt
  items            PayoutItem[]
  @@index([sellerId, status]); @@index([status])
}

model PayoutItem {
  id            String @id @default(uuid()) @db.Uuid
  payoutId      String @db.Uuid
  subOrderId    String @db.Uuid
  amountMinor   BigInt
  createdAt     DateTime @default(now())
  @@index([payoutId]); @@index([subOrderId])
}

model PayoutLedgerEntry {          // append-only seller balance ledger
  id            String @id @default(uuid()) @db.Uuid
  sellerId      String @db.Uuid
  type          String                            // ACCRUAL|COMMISSION|REFUND|PAYOUT|ADJUSTMENT
  amountMinor   BigInt                            // +/- ; balance = SUM
  currency      String @default("ETB")
  referenceType String?
  referenceId   String? @db.Uuid
  payoutId      String? @db.Uuid
  createdAt     DateTime @default(now())
  @@index([sellerId, createdAt])
}

model ShippingMethod {
  id          String @id @default(uuid()) @db.Uuid
  sellerId    String? @db.Uuid                    // null = platform
  name        String
  costMinor   BigInt @default(0)
  estimatedDays Int?
  isActive    Boolean @default(true)
  createdAt   DateTime @default(now())
  @@index([sellerId])
}

model DeliveryZone {
  id        String @id @default(uuid()) @db.Uuid
  name      String
  regions   Json                                  // sub-cities/kebeles; Addis Ababa
  costMinor BigInt @default(0)
  isActive  Boolean @default(true)
}

model Shipment {
  id                String         @id @default(uuid()) @db.Uuid
  subOrderId        String         @db.Uuid
  status            ShipmentStatus @default(PENDING)
  carrier           String?
  trackingNumber    String?
  proofOfDelivery   String?
  shippedAt         DateTime?
  deliveredAt       DateTime?
  createdAt         DateTime       @default(now())
  updatedAt         DateTime       @updatedAt
  @@index([subOrderId])
}

model Cancellation {
  id          String             @id @default(uuid()) @db.Uuid
  orderId     String?            @db.Uuid
  subOrderId  String?            @db.Uuid
  status      CancellationStatus @default(REQUESTED)
  cancelledBy CancelledBy
  reason      String?
  requestedBy String?            @db.Uuid
  approvedBy  String?            @db.Uuid
  createdAt   DateTime           @default(now())
  completedAt DateTime?
  @@index([orderId]); @@index([subOrderId])
}

model Refund {
  id               String       @id @default(uuid()) @db.Uuid
  orderId          String       @db.Uuid
  subOrderId       String       @db.Uuid
  paymentId        String?      @db.Uuid
  type             RefundType   @default(FULL)
  status           RefundStatus @default(REQUESTED)
  amountMinor      BigInt
  currency         String       @default("ETB")
  reason           String?
  requestedBy      String?      @db.Uuid
  approvedBy       String?      @db.Uuid
  provider         String?
  providerRefundId String?
  createdAt        DateTime     @default(now())
  completedAt      DateTime?
  items            RefundItem[]
  @@index([subOrderId, status]); @@index([orderId])
}

model RefundItem {
  id               String @id @default(uuid()) @db.Uuid
  refundId         String @db.Uuid
  orderItemId      String @db.Uuid
  quantity         Int
  amountMinor      BigInt
  @@index([refundId])
}

model Dispute {
  id             String           @id @default(uuid()) @db.Uuid
  orderId        String           @db.Uuid
  subOrderId     String           @db.Uuid
  openedBy       String           @db.Uuid               // buyer
  reason         DisputeReason
  description    String?
  status         DisputeStatus    @default(OPEN)
  resolution     DisputeResolution?
  resolutionNotes String?
  sellerResponse String?
  resolvedBy     String?          @db.Uuid               // admin
  createdAt      DateTime         @default(now())
  updatedAt      DateTime         @updatedAt
  sellerRespondBy DateTime?
  evidence       DisputeEvidence[]
  messages       DisputeMessage[]
  @@index([subOrderId, status]); @@index([status]); @@index([orderId])
}

model DisputeEvidence {
  id         String @id @default(uuid()) @db.Uuid
  disputeId  String @db.Uuid
  uploadedBy String @db.Uuid
  storageKey String?
  note       String?
  createdAt  DateTime @default(now())
  @@index([disputeId])
}

model DisputeMessage {
  id         String @id @default(uuid()) @db.Uuid
  disputeId  String @db.Uuid
  authorId   String @db.Uuid
  authorType String                                // BUYER|SELLER|ADMIN
  body       String
  createdAt  DateTime @default(now())
  @@index([disputeId, createdAt])
}

model Notification {
  id        String @id @default(uuid()) @db.Uuid
  userId    String @db.Uuid
  channel   NotificationChannel
  type      String
  title     String
  body      String
  data      Json   @default("{}")
  readAt    DateTime?
  sentAt    DateTime?
  createdAt DateTime @default(now())
  @@index([userId, readAt, createdAt])
}

model NotificationPreference {
  id        String @id @default(uuid()) @db.Uuid
  userId    String @unique @db.Uuid
  prefs     Json   @default("{}")
  updatedAt DateTime @updatedAt
}

model FileAsset {
  id         String @id @default(uuid()) @db.Uuid
  ownerType  String
  ownerId    String? @db.Uuid
  storageKey String
  mimeType   String
  sizeBytes  Int
  isPublic   Boolean @default(false)
  createdAt  DateTime @default(now())
}

model AuditLog {                    // append-only
  id          String @id @default(uuid()) @db.Uuid
  actorUserId String? @db.Uuid
  action      String
  entityType  String
  entityId    String?
  before      Json?
  after       Json?
  ip          String?
  userAgent   String?
  createdAt   DateTime @default(now())
  @@index([entityType, entityId]); @@index([actorUserId, createdAt]); @@index([createdAt])
}

model PlatformSetting {
  key       String @id
  value     Json
  updatedAt DateTime @updatedAt
  updatedBy String? @db.Uuid
}
```

*(Secondary/finer entities like `OrderStatusHistory`, `Translation`, `Dispute` indexes, `Cart` merging, `MediaModeration`, `ReconciliationReport` are noted in §9; omitted from sketch for brevity. `OrderStatusHistory` append-only mirrors `OrderEvent`.)*

---

## 6. Key constraints & integrity rules

- **PK/FK**; `ON DELETE RESTRICT` for order/financial refs; cascade only for pure child rows (e.g., CartItem). 
- **CHECKs:** `CHECK (onHand >= 0)`, `CHECK (reserved >= 0)`, `CHECK (reserved <= onHand)` (or available>=0); `CHECK (quantity > 0)`; `CHECK (amountMinor >= 0)` for charges; `CHECK (priceMinor >= 0)`; `CHECK (refundedMinor <= totalMinor)`; `CHECK (reversedMinor <= amountMinor)`; currency='ETB'. 
- **Uniqueness:** `User.email/phone`; `Seller.slug`; `Seller` one per user; `Product(sellerId, slug)`; **SKU unique per seller**; `Category.slug`; `Order.orderNumber`; `SubOrder.subOrderNumber`; `Order.idempotencyKey`; `Payment.idempotencyKey`; **`PaymentTransaction(provider, providerTransactionId)`**; **`WebhookEvent(provider, providerEventId)`**; `InventoryItem(variantId, locationId)`; `IdempotencyKey.key`. 
- **No negative available**; **no oversell**; reservation release/commit atomic. 
- **Append-only** financials/audit (revoke UPDATE/DELETE; corrections as new rows). 
- **Tenancy `sellerId`** + **RLS**. 

---

## 7. Indexing (hot paths)

- `Product(sellerId,status,moderationStatus)`, `Product(categoryId,status)`, `Product(slug)`. 
- `ProductVariant(productId)`, **SKU per seller**, `InventoryItem(variantId,locationId)`. 
- `Cart(userId|sessionId)`, `CartItem(cartId,variantId)`. 
- `Order(orderNumber)`, `Order(userId,createdAt)`, `Order(status)`, **`Order(idempotencyKey)`**. 
- `SubOrder(orderId)`, `SubOrder(sellerId,status)`, `SubOrder(sellerId,createdAt)`. 
- `OrderItem(subOrderId)`, `OrderItem(orderId)`, `OrderItem(sellerId)`. 
- `Payment(orderId)`, `Payment(provider,providerPaymentId)`, `PaymentTransaction(paymentId,createdAt)`, `PaymentTransaction(provider,providerTransactionId)`. 
- `WebhookEvent(provider,providerEventId)`. `IdempotencyKey(key)`. 
- `Commission(subOrderId)`, `Commission(sellerId,status)`. `Payout(sellerId,status)`, `PayoutLedgerEntry(sellerId,createdAt)`. 
- `Dispute(subOrderId,status)`, `Dispute(status)`. `Refund(subOrderId,status)`. 
- `Notification(userId,readAt,createdAt)`. `AuditLog(entityType,entityId,createdAt)`. 
- **Full-text search** GIN on product title/description (+ Amharic). 

---

## 8. Seller data isolation implementation

- `sellerId` on Seller-owned tables; service-layer scoping; **RLS policies** (`seller_id = current_setting('app.seller_id')`); admin role bypass carefully; **isolation tests**. (`docs/SECURITY.md`.) 

---

## 9. Data lifecycle, retention, privacy

- **Snapshots** preserve order integrity despite later product changes. **Archive** products; never hard-delete orders. 
- **Append-only** financial/audit. 
- **Retention** per policy + **Personal Data Protection No. 1321/2024** [verify]; data minimization; **localization**; **rights** (access/correction/erasure where compatible with legal retention); **DPO**; no PII logs. 
- **Verification docs** secure private; access-controlled; retention. 
- **PII** fields identified; encryption at rest; masked in API. 
- **Backups/PITR; migrations.** 

---

## 10. Money & rounding

- `amountMinor BigInt`, `currency 'ETB'`, `1 ETB=100`. **No floats.** **Half-up.** Commission `rateBps`. Per-line rounding then sum. **Serialize string.** **Reconciliation.** 

---

## 11. Migration strategy

- Prisma `migrate`; **expand-contract**; **backup** before destructive; **no destructive on orders/financial**; review; **no schema generated now.** 

---

## 12. Scale notes (no premature complexity)

- Indexes; pagination; no N+1; **read replicas later**; **partitioning** large append-only tables later; **RLS**; **archive**. 

*End of DATABASE_DESIGN.*
