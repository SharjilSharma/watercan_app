# Water Can Delivery App — Implementation Plan

*For handoff to a development agent. Assumes the companion Project Description document for business context, decisions, and rationale. This plan focuses on what to build, in what order, and how the pieces fit together. Scoped to a single-shop pilot first (Phase 1–3), with the multi-vendor marketplace as a later phase (Phase 4+).*

---

## 1. Recommended Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Mobile app (owner/delivery + customer) | React Native (Expo) | Single codebase for owner/delivery with role-based navigation; separate lightweight app for customers |
| Backend API | Node.js + Express (or NestJS) | REST API; NestJS if the team wants stronger structure/DI out of the box |
| Database | PostgreSQL | Relational integrity matters here (orders, container queues, payments) — avoid a NoSQL default |
| ORM | Prisma | Type-safe schema, migrations, good fit with Postgres |
| Auth | JWT + refresh tokens | Separate token scopes for owner / delivery boy / customer roles |
| Real-time location | Socket.IO or Firebase Realtime DB | For live delivery boy location on the owner's map |
| Push notifications | Firebase Cloud Messaging (FCM) | OTP alerts, order status, failed-delivery alerts |
| SMS/OTP delivery | MSG91 or Twilio | DLT-compliant SMS in India — MSG91 is commonly cheaper for Indian SMS volume |
| Payments | Razorpay | Standard UPI integration; evaluate Razorpay Route later for split settlement |
| Maps / geocoding | Google Maps Platform (Maps SDK, Geocoding, Directions) | Address capture, live tracking, geo-fence radius checks |
| File/image storage | AWS S3 or Cloudinary | For delivery photo-proof uploads |
| Hosting | Railway / Render (pilot) → AWS/GCP (scale) | Start cheap and simple, migrate once real traffic justifies it |

---

## 2. System Architecture Overview

Three client surfaces talking to one backend:

- **Owner/Delivery app** (role-based single app) — owner dashboard, delivery boy delivery-list view
- **Customer app** — marketplace browse, ordering, repeat-order flow, order tracking
- **Backend API** — single source of truth for orders, containers, users, billing, and notifications

Core backend modules (can live in one codebase initially — no need for microservices at pilot scale):

- Auth & Identity (owner / delivery boy / customer, role-based tokens)
- Shop & Delivery Boy Management (owner-issued one-time codes, shop profile)
- Order Management (create, assign, status lifecycle, recurring/scheduled generation)
- Delivery Verification (OTP generation/check, geo-fence check, photo proof, owner override)
- Container/Deposit Ledger (per-can queue, 30-day timers, forfeiture)
- Billing & Payments (Razorpay integration, invoices/ledger for recurring customers)
- Notifications (push + SMS for OTP, order status, failed-delivery alerts)

---

## 3. Core Database Schema

*Baseline schema — treat as a starting point, adjust as implementation details emerge.*

### `users`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| role | enum | owner \| delivery_boy \| customer |
| name | string | |
| phone | string | unique per role scope |
| password_hash | string | nullable for delivery_boy (code-based login instead) |
| created_at | timestamp | |

### `shops`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| owner_id | UUID (FK -> users) | |
| name | string | |
| address | string | |
| lat / lng | float | for map + distance ranking |
| rating | float | computed/aggregated |
| service_radius_km | float | defines delivery area |

### `delivery_boys`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| user_id | UUID (FK -> users) | |
| shop_id | UUID (FK -> shops) | |
| invite_code | string | one-time, consumed on first login |
| code_status | enum | unused \| consumed \| revoked |
| current_lat / current_lng | float | updated live during active deliveries |

### `products`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| shop_id | UUID (FK -> shops) | |
| can_size_litres | float | for fair price-per-litre comparison in ranking |
| price | decimal | |
| security_deposit | decimal | refundable amount per can |
| stock_available | boolean | |

### `orders`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| customer_id | UUID (FK -> users) | |
| shop_id | UUID (FK -> shops) | |
| delivery_boy_id | UUID (FK, nullable) | assigned at dispatch |
| type | enum | on_demand \| recurring |
| quantity | int | |
| status | enum | placed \| assigned \| out_for_delivery \| delivered \| failed \| cancelled |
| otp | string | generated at dispatch, hashed at rest |
| delivered_at | timestamp | nullable |
| delivery_lat / delivery_lng | float | captured at delivery-mark time, for geo-fence check |
| proof_photo_url | string | nullable, fallback proof |
| failure_reason | string | nullable |
| manual_override_by | UUID (nullable) | owner_id if manually closed |
| manual_override_reason | string | nullable, required if manual_override_by is set |
| created_at | timestamp | |

### `recurring_subscriptions`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| customer_id | UUID (FK -> users) | |
| shop_id | UUID (FK -> shops) | |
| quantity_per_delivery | int | |
| frequency | enum | daily (extendable later) |
| active | boolean | |
| next_run_at | timestamp | used by nightly job to auto-generate next day's order |

### `container_ledger`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| customer_id | UUID (FK -> users) | |
| shop_id | UUID (FK -> shops) | |
| order_id | UUID (FK -> orders) | order that issued this specific can |
| status | enum | outstanding \| returned \| forfeited |
| issued_at | timestamp | |
| due_at | timestamp | issued_at + 30 days |
| returned_at | timestamp | nullable |
| deposit_amount | decimal | |

> **Note:** each row represents one physical can, not one order — this is what makes the per-can queue and independent 30-day timers possible. An order for 3 cans creates 3 `container_ledger` rows.

### `payments`
| Field | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| order_id | UUID (FK -> orders) | |
| amount | decimal | |
| platform_fee | decimal | |
| gateway_txn_id | string | |
| status | enum | pending \| success \| failed \| refunded |

---

## 4. Core API Endpoints (starting set)

### Auth
```
POST /auth/owner/login
POST /auth/delivery/login        { shop_code, invite_code }
POST /auth/customer/login        { phone, otp }
POST /auth/refresh
```

### Shop & Delivery Boy Management
```
POST  /shops                                (owner creates shop profile)
POST  /shops/:id/delivery-boys/invite       (owner generates one-time code)
GET   /shops/:id/delivery-boys
PATCH /shops/:id/delivery-boys/:id/revoke
```

### Orders
```
POST  /orders                               (customer places order)
GET   /orders/:id
PATCH /orders/:id/assign                   { delivery_boy_id }
PATCH /orders/:id/start-delivery           (delivery boy)
POST  /orders/:id/verify-otp                { otp }
PATCH /orders/:id/mark-failed              { reason }
PATCH /orders/:id/owner-override           { reason }
PATCH /orders/:id/resolve                  { action: redeliver|cancel|sorry_note }
GET   /orders?customer_id=&status=&shop_id=
```

### Recurring Subscriptions
```
POST  /subscriptions
PATCH /subscriptions/:id/pause
PATCH /subscriptions/:id/resume
(Nightly job reads active subscriptions and auto-creates next day's order)
```

### Containers / Deposits
```
GET   /customers/:id/containers?status=outstanding
PATCH /containers/:id/return
PATCH /containers/:id/exchange             (marks old returned + issues new with fresh timer)
(Nightly job scans due_at < now AND status=outstanding -> marks forfeited)
```

### Marketplace / Discovery
```
GET /shops/nearby?lat=&lng=&sort=price|rating|distance|speed
```

### Payments
```
POST /payments/create-order               (Razorpay order creation)
POST /payments/webhook                     (gateway confirms payment)
```

---

## 5. Build Phases

### Phase 1 — Core pilot (single shop)
- Auth for owner + delivery boy (code-based invite login)
- Order creation (manual, by owner/customer) and assignment to delivery boy
- OTP generation + verification flow to close a delivery
- Owner override path (separate, logged, reason required)
- Failed-delivery flow: mark failed → alert owner + customer real phone numbers → in-app resolve action
- Basic owner dashboard: today's orders, statuses, simple map of delivery boy location

### Phase 2 — Containers, billing, recurring
- Container ledger: issue on delivery, return/exchange actions, 30-day timer + forfeiture job
- Recurring subscriptions + nightly auto-order generation
- Basic billing ledger per customer (especially for recurring/monthly customers)
- Payment integration (Razorpay) for on-demand orders

### Phase 3 — Customer app polish
- Customer-facing order tracking (status, live delivery boy location)
- Repeat-order flow with edit-then-confirm
- Push notifications for OTP, dispatch, delivery, failed-delivery

### Phase 4 — Marketplace expansion (post-pilot)
- Multi-shop discovery/browse UI with price/rating/distance/speed ranking and re-sort
- Price-per-litre normalization across differing can sizes
- Photo-proof fallback delivery confirmation for non-smartphone customers
- Number-masking integration for owner/customer calls
- Payment split-settlement evaluation (e.g. Razorpay Route)

---

## 6. Cross-Cutting Concerns for the Agent to Keep in Mind

- **OTP security**: store OTPs hashed, expire after a short window (e.g. 30–60 min from dispatch), rate-limit verification attempts.
- **Geo-fence check**: capture delivery boy's GPS at the moment of OTP entry; flag (not necessarily block) deliveries marked far from the customer's registered address for owner review.
- **Idempotency**: order status transitions and payment webhooks should be idempotent — a retried webhook or double-tap on "mark delivered" must not double-process.
- **Container ledger integrity**: every order for N cans must create exactly N `container_ledger` rows; the forfeiture job should run once daily and be safe to re-run without double-forfeiting.
- **Role-based access control**: delivery boy tokens must never be able to hit owner-only endpoints (pricing edits, override, billing) — enforce at the API middleware layer, not just hidden in the UI.
- **Audit trail**: every status change on an order (who changed it, when, from/to what) should be logged, given how dispute-prone failed deliveries and overrides are.
