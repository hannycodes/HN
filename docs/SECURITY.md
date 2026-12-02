# HN — Security & Privacy

> **Product:** HN · **Status:** Draft for review · **Last updated:** 2026-12-02
> Phase 3. Consistent with `docs/ARCHITECTURE.md`, `docs/REQUIREMENTS.md`, `docs/BUSINESS_MODEL.md`, `docs/DATABASE_DESIGN.md`, `docs/API_DESIGN.md`. 
> **Security requirement [CONFIRMED]:** secure RBAC + **seller data isolation** + reliable transactions + secure handling of PII/financial data. **No invented payment-provider capabilities; no escrow.** **Not legal advice.**
> Labels **[CONFIRMED]/[DESIGN]/[ASSUMPTION]/[OPEN QUESTION]**. **Legal facts flagged "verify".**

---

## 1. Security principles

1. **Least privilege; defense in depth.** 2. **Secure by default.** 3. **No secrets in code/repo; no PII/credentials in logs.** 4. **Verify, don't trust input** (server-side). 5. **RBAC + seller isolation.** 6. **Append-only audit + financials.** 7. **No payment card data stored; provider tokenization.** 8. **Encrypt in transit + at rest.** 9. **Idempotent + safe retry.** 10. **Minimize data; purpose; retention; rights; localization.** 11. **Fail safe; no silent harm.** 12. **OWASP.** 13. **Verify third-party (PSP/KYC/SMS) + webhooks.** 

---

## 2. Threat model (summary)

**Assets:** buyer PII; seller PII + **verification docs** + **payout/bank details**; product data; **order/financial records**; **payment** data (no PAN); platform **secrets**; admin access; inventory integrity; availability; reputation. 

**Actors/threats:** credential stuffing; account takeover; session hijack; **horizontal privilege escalation (seller A → seller B data)**; vertical (buyer→seller→admin); **IDOR**; **mass assignment**; **injection** (SQL/NoSQL/command); **XSS**; **CSRF**; **SSRF**; **insecure deserialization**; **path traversal**; **file upload** attacks; **CSRF on webhooks**; **webhook spoofing/replay**; **payment tampering**; **price/stock manipulation**; **idempotency replay**; **oversell race**; **double-charge/refund**; **fraud/collusion**; **COD fraud**; **business-logic abuse**; **data exfiltration**; **cross-seller leakage**; **PII in logs**; **supply-chain**; **secrets leakage**; **DoS/rate-abuse**; **insider/admin abuse**; **misconfigured CORS/CSP**. 

**Mitigations** below. **Rate limit + monitor + audit + alert.** 

---

## 3. Authentication

- **Passwords:** argon2id (or bcrypt); no plaintext; no reversible; no password in logs; policy (length; block common; no composition theater); reset flow (time-limited; no enumeration; invalidate sessions). 
- **Sessions/tokens:** **short-lived JWT access** + **rotating refresh** (opaque stored hashed; reuse detection → revoke family); **httpOnly, secure, SameSite** cookies **or** `Authorization: Bearer`; **logout revocation**; **session list/revoke**; **secure refresh rotation**. 
- **OTP** (+251 SMS/email) rate-limited + expiring + attempt cap; **phone/email verification**; **no enumeration**. 
- **MFA** for `admin` + seller payout changes **[recommended; FR-021; ASM]**; TOTP; recovery. 
- **Fayda OIDC (OAuth2/OIDC eSignet) optional legal-gated** **[ASM-13]**; **not assumed**; **not mandatory**; sensitive data careful. 
- **No `any` trust of `role` from client**; server-derived. **CSRF** if cookie auth. 

---

## 4. Authorization — RBAC + seller data isolation **[CONFIRMED]**

### 4.1 Roles
`buyer`, `seller`, `admin`. (Seller staff P1; admin sub-roles P1.) A user may be buyer + seller. **Server-enforced.**

### 4.2 RBAC matrix (summary; full in `docs/REQUIREMENTS.md`)

| Capability | Buyer | Seller (own) | Admin |
|---|---|---|---|
| Browse/search/public products | ✓ | ✓ | ✓ |
| Own cart/orders/addresses | ✓ | — | ✓ (view) |
| Checkout/pay own order | ✓ | ✓ (as buyer) | — |
| Create/manage **own** store/products/inventory | — | ✓ | ✓ |
| View **own** SubOrders; fulfill own | — | ✓ | ✓ |
| Cancel own order / request own refund | ✓ | ✓ (own SubOrder) | ✓ |
| Respond to dispute (own SubOrder) | ✓ (own) | ✓ | ✓ |
| View own commissions/payouts | — | ✓ | ✓ |
| **View other seller's data** | ✗ | **✗** | ✓ |
| Seller verification review | ✗ | view own status | ✓ |
| Catalog moderation/takedown | ✗ | ✗ | ✓ |
| **Refund execution** | ✗ | (approve own; execute admin) | ✓ |
| **Dispute adjudication** | ✗ | respond | ✓ |
| **Payout approve/execute** | ✗ | view own | ✓ |
| **Commission config** | ✗ | view | ✓ |
| Platform settings/users/audit | ✗ | ✗ | ✓ |
| Payment provider webhook endpoint | n/a | n/a | **signed provider only** |

### 4.3 **Seller data isolation [CONFIRMED]**
- **Tenancy `sellerId`;** every seller-owned table. 
- **Scoping:** authenticated `sellerId` injected; **all** seller queries filtered; **can't** read/write other sellers; **can't** access other sellers' SubOrders/payouts/docs/products. **403.** 
- **Defense in depth:** Postgres **Row-Level Security** **[DESIGN]** + app scoping + **separate admin**. 
- **SubOrder/Payment visibility:** buyer own; **seller sees own SubOrder portion only** (not other sellers' items/totals); **admin all**. 
- **Verification docs/payout details:** seller own + admin; **never public**; **masked**. 
- **Tests:** automated **isolation suite** (A can't read/write B; no cross-tenant; admin gating). (`docs/ARCHITECTURE.md`.)

---

## 5. Data protection & privacy (Ethiopia context; **verify legally**)

### 5.1 Applicable law **[checked public sources 2026-12-02; NOT legal advice; verify]**
- **Personal Data Protection Proclamation No. 1321/2024** (Ethiopia; in force 2024-07-24). 
- Principles: **lawful, fair, transparent; purpose limitation; data minimization; accuracy; storage limitation; integrity & confidentiality; data sovereignty.** 
- **Lawful bases:** consent (free, informed, specific, clear, active) or contract/fulfillment etc. 
- **Sensitive personal data** rules (e.g., biometric/ID like **Fayda**, health); processing restrictions; **cross-border sensitive transfer needs approval**. 
- **Data localization / sovereignty [verify]:** personal data collected/obtained locally **stored on Ethiopian servers/data centers**; hosting provider region must be verified; cross-border transfer rules. **[ASM-14/OQ-15/OQ-23]** 
- **Rights:** informed; access; correction; erasure (balanced with legal retention); consent withdrawal; complaint. 
- **DPO** appointment; **registered representative** assessment; **seller as separate controller** assessment. **Supervisory authority name verify.** 
- **Sellers** process buyer data for fulfillment; HN processor/controller split; contracts; minimization. 

### 5.2 Data handling **[DESIGN]**
- **PII identified;** minimize; purpose; **no PII in logs**; encrypt at rest + TLS in transit; **mask** API outputs; **separate** sensitive (payout, docs, Fayda). 
- **Retention** schedule; **deletion/anonymization** where compatible with **order/financial legal retention**; **backups**; **export**. 
- **Localization** verify. **No PII to unneeded third parties;** PSP needs minimal; SMS minimal. 

---

## 6. Payment security **[CONFIRMED no invented provider capability; no escrow]**

- **No PAN storage;** no CVV; provider **tokenization**; HN stores only provider tokens/refs; **PCI-DSS scope minimized** (ideally SAQ-A with hosted provider checkout; **verify provider**). **Not claiming PCI compliance.** 
- **TLS;** **signed webhooks** (`POST /webhooks/payments/{provider}`; verify; constant-time; **reject unverified**); **idempotent**; **dedup**; **replay-safe**; **no trusting client amounts**; **server re-validates totals**. 
- **Amount integrity:** server-computed; integer minor; re-validate price/stock; **no client total trust**. 
- **Idempotency** checkout/payment/refund/payout. **Reconciliation.** 
- **No invented provider capability;** provider verified; **no escrow**; funds-flow/licensing verified (**OQ-02/ASM-09**); **not claiming** provider split/escrow/payout/settlement. 
- **Payout security:** verified payout account; **masked**; admin approve; **MFA**; audit; no auto-payout to unverified; change-payout re-verification. 
- **COD** risk **[ASM-10]**; no invented. 

---

## 7. Application security (OWASP)

- **Injection:** **parameterized** Prisma; no raw string concat; validate; **NoSQL n/a**; command injection n/a; safe file paths. 
- **XSS:** output encode; React escaping; **CSP**; no `dangerouslySetInnerHTML` on untrusted; sanitize rich text. 
- **CSRF:** SameSite + CSRF token if cookie auth; **webhooks use signature not CSRF**. 
- **CORS:** allowlist; no `*` with credentials; methods/headers. 
- **SSRF:** restrict outbound; allowlist; block internal; validate URLs. 
- **AuthN/Z:** above. **IDOR:** ownership checks. **Mass assignment:** explicit DTOs; no bind-all. **Rate limiting.** **Input size limits.** **Security headers** (HSTS, CSP, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame-ancestors). **TLS.** **Error handling no leakage.** **Dependency scanning;** secret scanning; **lockfiles;** supply-chain. **File upload:** type/size; store outside webroot; signed; scan; EXIF strip; private docs. **Open redirect.** **Business-logic** checks. 

---

## 8. Reliable transactions & integrity security **[CONFIRMED]**

- **ACID;** atomic **inventory reserve/commit/release**; **no oversell**; **no double-charge/fulfill**; **idempotency**; **append-only** financials; **audit**; **reconciliation**. (`docs/ARCHITECTURE.md`, `docs/DATABASE_DESIGN.md`.) 
- **Race protection**; **constraints**; **no floats money**; **server-authoritative**; **no trusting client**. 

---

## 9. Fraud & abuse **[DESIGN + ASSUMPTION; scope MVP minimal]**

- **Seller fraud:** verification; **re-verification**; payout verification; **takedown**; **suspension**; **fake listings**; **price manipulation** checks; **document checks**. 
- **Buyer fraud:** **COD** risk **[ASM-10]**; **refund abuse**; **dispute abuse**; **velocity**; **account verification**; **new-account limits** **[ASM]**; **audit**. 
- **Payment fraud:** provider + HN checks; **not inventing**; **no escrow**. 
- **Admin abuse:** least privilege; **audit**; **MFA**; review. 
- **Rate limits.** **Monitoring.** **No claims of advanced ML fraud MVP.** 

---

## 10. Logging, monitoring, incident response

- **Structured logs; redact PII/secrets/PAN; correlation `X-Request-Id`.** 
- **Audit log** (sensitive + admin + security events; append-only). 
- **Metrics/alerts; health;** suspicious; **no PII.** 
- **Incident response:** detect; contain; eradicate; recover; notify (incl. data-protection authority per law **verify**); post-mortem; **no hiding**. 
- **Retention**; secure log storage. 

---

## 11. Secure SDLC & operations

- **Secrets** env/secret manager; no commit; rotate; no in `docs`. **`.env` ignored.** 
- **Dependency scanning;** SAST/DAST; **least-privilege DB**; **backups/PITR;** restore tested; **migrations**; **TLS**; **hardened**; **no debug in prod**; **secure headers**; **CI security checks.** 
- **Data localization** verify; **region**. 

---

## 12. Compliance checklist (to verify with counsel; not asserted)

- **PDP No. 1321/2024** [verify]; localization; DPO; rights; breach notification. 
- **Payments:** **NBE** licensing/funds-flow; **no escrow claimed**; provider contracts; PCI scope. **OQ-02/ASM-09.** 
- **Tax:** **VAT 15% [ASM-17]**; seller responsibility; platform remittance; commission tax **OQ-14**; verify. 
- **Consumer protection**; prohibited goods **OQ-16**. 
- **Seller onboarding legal** **OQ-08**; **Fayda** **ASM-13**. 
- **Content/IP**; **accessibility**; **terms/privacy/seller agreement**. 

---

## 13. Seller data isolation test plan (mandatory)

Cross-seller read/write denial; admin separation; SubOrder/Payout/Doc scoping; **RLS**; injection; IDOR; role escalation. 

---

## 14. Confirmed vs assumption vs open question

- **[CONFIRMED]** secure RBAC; **seller isolation**; reliable transactions; no invented payment capability; **no escrow**; secure handling. 
- **[DESIGN]** token model; RLS; PCI scope minimization; audit; retention baseline. 
- **[ASSUMPTION]** provider; PSP; hosting/localization; Fayda; MFA; **no claiming compliance**. 
- **[OPEN QUESTION]** OQ-02 funds-flow/licensing; OQ-15 data protection details; OQ-23 hosting; payment provider. 

*End of SECURITY.*
