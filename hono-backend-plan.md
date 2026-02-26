# Finomic Backend — Hono + Cloudflare Workers + D1

## Context

The frontend (Next.js 15) is feature-complete with 13 pages (Dashboard, Bank Accounts, Transactions, P2P, Credit Cards, EMIs, Budgets, Analytics, Reports, Uploads, Notifications, Account, Help). The current backend lives inside Next.js as 7 API routes with critical security issues (IDOR, non-atomic transfers, no rate limiting). This plan builds a standalone backend that replaces all Next.js API routes.

**Repo**: `expense-tracker-api` (separate repo from frontend)

---

## Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Framework | **Hono** on Cloudflare Workers | 0ms cold starts, 100K req/day free, native TS |
| Database | **Cloudflare D1** (SQLite) | 5GB free, 5M reads/day, native Workers binding |
| Auth | **Supabase Auth** (JWT) | Already in use on FE, verify via JWKS endpoint |
| Rate Limit | **Cloudflare KV** | 100K reads/day free, token bucket pattern |
| Validation | **Zod** + `@hono/zod-validator` | Same as frontend, shared mental model |
| CI/CD | **GitHub Actions** | Auto-deploy on push to main |

**Total cost: $0/month**

---

## 1. Project Structure

```
expense-tracker-api/
├── src/
│   ├── index.ts                    # Hono app, CORS, global middleware, route mounting
│   ├── middleware/
│   │   ├── auth.ts                 # JWT verification via Supabase JWKS
│   │   ├── rateLimit.ts            # KV-based token bucket (30 req/min)
│   │   └── logger.ts               # Request logging (method, path, duration, userId)
│   ├── routes/
│   │   ├── accounts.ts             # /api/v1/accounts
│   │   ├── transactions.ts         # /api/v1/transactions
│   │   ├── misc-transactions.ts    # /api/v1/misc-transactions
│   │   ├── credit-cards.ts         # /api/v1/credit-cards
│   │   ├── emis.ts                 # /api/v1/emis
│   │   ├── budgets.ts              # /api/v1/budgets
│   │   ├── notifications.ts        # /api/v1/notifications
│   │   ├── uploads.ts              # /api/v1/uploads
│   │   ├── users.ts                # /api/v1/users
│   │   └── stats.ts                # /api/v1/stats/*
│   ├── db/
│   │   ├── schema.sql              # All CREATE TABLE + indexes
│   │   ├── seed.sql                # Optional dev seed data
│   │   └── migrations/             # Incremental D1 migrations
│   ├── lib/
│   │   ├── d1.ts                   # D1 query helpers (paginate, batch)
│   │   └── responses.ts            # ApiSuccessResponse, ApiErrorResponse classes
│   ├── schemas/
│   │   ├── account.ts              # Zod: createAccount, updateAccount
│   │   ├── transaction.ts          # Zod: createTransaction (income/expense/transfer)
│   │   ├── misc-transaction.ts     # Zod: createMiscTransaction (borrow/lend)
│   │   ├── credit-card.ts          # Zod: createCreditCard, createCCTransaction
│   │   ├── emi.ts                  # Zod: createEMI, recordEMIPayment
│   │   ├── budget.ts               # Zod: createBudget, updateBudget
│   │   ├── notification.ts         # Zod: markRead, markBulkRead
│   │   ├── upload.ts               # Zod: bulkImport (rows array)
│   │   └── user.ts                 # Zod: updateProfile, updatePreferences
│   └── types/
│       └── index.ts                # Shared types, enums (mirrors FE types.ts)
├── wrangler.toml
├── tsconfig.json
├── package.json
├── vitest.config.ts
└── .github/workflows/deploy.yml
```

---

## 2. D1 Database Schema

### Existing Tables (migrated from Supabase PostgreSQL → D1 SQLite)

```sql
-- Users (synced from Supabase Auth)
CREATE TABLE user_profiles (
  id TEXT PRIMARY KEY,                -- Supabase Auth user.id
  username TEXT,
  email TEXT NOT NULL UNIQUE,
  fullName TEXT,
  phoneNumber TEXT,
  profileImage TEXT,
  isOnboarded INTEGER DEFAULT 0,
  createdAt TEXT DEFAULT (datetime('now'))
);

-- Bank Accounts
CREATE TABLE accounts (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  accountName TEXT NOT NULL,
  accountType TEXT NOT NULL,          -- SAVINGS | CURRENT | SALARY | CASH | E-WALLET | E-ACCOUNT | CREDIT_CARD
  amount REAL DEFAULT 0,
  createdAt TEXT DEFAULT (datetime('now'))
);

-- Regular Transactions (Income / Expense / Transfer)
CREATE TABLE transactions (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  accountId TEXT NOT NULL REFERENCES accounts(id),
  transactionType TEXT NOT NULL,      -- INCOME | EXPENSE | TRANSFER
  category TEXT NOT NULL,
  amount REAL NOT NULL,
  note TEXT,
  toAccount TEXT REFERENCES accounts(id),
  createdAt TEXT DEFAULT (datetime('now'))
);

-- P2P Transactions (Borrow / Lend)
CREATE TABLE misc_transactions (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  accountId TEXT NOT NULL REFERENCES accounts(id),
  transactionType TEXT NOT NULL,      -- BORROW | LEND
  transactionSubType TEXT NOT NULL,   -- TAKEN | RETURNED | GIVEN | RECEIVED
  personName TEXT NOT NULL,
  category TEXT NOT NULL,
  amount REAL NOT NULL,
  note TEXT,
  status TEXT DEFAULT 'PENDING',      -- PENDING | COMPLETED | CANCELLED | SETTLED | SENT | RECEIVED
  returnAt TEXT,
  settledAt TEXT,
  createdAt TEXT DEFAULT (datetime('now'))
);
```

### New Tables

```sql
-- Credit Cards
CREATE TABLE credit_cards (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  accountId TEXT REFERENCES accounts(id),
  bankName TEXT NOT NULL,
  cardNetwork TEXT NOT NULL,          -- Visa | Mastercard | Rupay | Amex
  cardNumber TEXT NOT NULL,           -- Last 4 digits only (e.g. "4521")
  cardHolderName TEXT NOT NULL,
  creditLimit REAL NOT NULL,
  availableCredit REAL NOT NULL,
  usedCredit REAL DEFAULT 0,
  dueDate INTEGER NOT NULL,           -- Day of month (1-31)
  outstandingBalance REAL DEFAULT 0,
  minPaymentDue REAL DEFAULT 0,
  rewardsPoints INTEGER DEFAULT 0,
  isPrimary INTEGER DEFAULT 0,
  gradientColor TEXT DEFAULT 'from-blue-500 to-indigo-600',
  createdAt TEXT DEFAULT (datetime('now'))
);

-- Credit Card Transactions
CREATE TABLE credit_card_transactions (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  cardId TEXT NOT NULL REFERENCES credit_cards(id) ON DELETE CASCADE,
  category TEXT NOT NULL,
  amount REAL NOT NULL,
  note TEXT,
  rewardPoints INTEGER DEFAULT 0,
  createdAt TEXT DEFAULT (datetime('now'))
);

-- EMIs
CREATE TABLE emis (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  linkedAccountId TEXT REFERENCES accounts(id),
  linkedCardId TEXT REFERENCES credit_cards(id),
  name TEXT NOT NULL,
  description TEXT,
  emiType TEXT NOT NULL,              -- CREDIT_CARD | PERSONAL_LOAN | HOME_LOAN | CAR_LOAN | EDUCATION_LOAN | OTHER
  lenderName TEXT NOT NULL,
  principalAmount REAL NOT NULL,
  interestRate REAL NOT NULL,
  interestType TEXT NOT NULL,         -- FLAT | REDUCING
  totalInterest REAL NOT NULL,
  processingFee REAL DEFAULT 0,
  gst REAL DEFAULT 0,
  totalCost REAL NOT NULL,
  monthlyInstallment REAL NOT NULL,
  tenure INTEGER NOT NULL,
  paidInstallments INTEGER DEFAULT 0,
  remainingInstallments INTEGER NOT NULL,
  startDate TEXT NOT NULL,
  endDate TEXT NOT NULL,
  nextDueDate TEXT NOT NULL,
  status TEXT DEFAULT 'ACTIVE',       -- ACTIVE | COMPLETED | OVERDUE | UPCOMING
  totalAmountPaid REAL DEFAULT 0,
  outstandingBalance REAL NOT NULL,
  createdAt TEXT DEFAULT (datetime('now'))
);

-- EMI Payments
CREATE TABLE emi_payments (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  emiId TEXT NOT NULL REFERENCES emis(id) ON DELETE CASCADE,
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  installmentNumber INTEGER NOT NULL,
  paymentDate TEXT NOT NULL,
  principalAmount REAL NOT NULL,
  interestAmount REAL NOT NULL,
  taxType TEXT DEFAULT 'GST',         -- GST | IGST | IST
  taxAmount REAL DEFAULT 0,
  totalPaid REAL NOT NULL,
  note TEXT,
  createdAt TEXT DEFAULT (datetime('now'))
);

-- Budgets
CREATE TABLE budgets (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  category TEXT NOT NULL,
  budgetAmount REAL NOT NULL,
  month INTEGER NOT NULL,             -- 1-12
  year INTEGER NOT NULL,
  isEnabled INTEGER DEFAULT 1,
  createdAt TEXT DEFAULT (datetime('now')),
  UNIQUE(userId, category, month, year)
);

-- Notifications
CREATE TABLE notifications (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  type TEXT NOT NULL,                 -- income | alert | reminder | security | transfer
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  read INTEGER DEFAULT 0,
  createdAt TEXT DEFAULT (datetime('now'))
);

-- User Preferences
CREATE TABLE user_preferences (
  userId TEXT PRIMARY KEY REFERENCES user_profiles(id) ON DELETE CASCADE,
  currency TEXT DEFAULT 'INR',
  dateFormat TEXT DEFAULT 'DD/MM/YYYY',
  defaultPeriod TEXT DEFAULT 'Monthly',
  emailNotifications INTEGER DEFAULT 1,
  budgetAlerts INTEGER DEFAULT 1,
  emiReminders INTEGER DEFAULT 0,
  transactionAlerts INTEGER DEFAULT 0,
  updatedAt TEXT DEFAULT (datetime('now'))
);

-- Upload History
CREATE TABLE uploads (
  id TEXT PRIMARY KEY DEFAULT (lower(hex(randomblob(16)))),
  userId TEXT NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  uploadType TEXT NOT NULL,           -- transactions | p2p | credit-card | emi
  fileName TEXT NOT NULL,
  rowCount INTEGER NOT NULL,
  successCount INTEGER DEFAULT 0,
  errorCount INTEGER DEFAULT 0,
  status TEXT DEFAULT 'PROCESSING',   -- PROCESSING | COMPLETED | FAILED
  createdAt TEXT DEFAULT (datetime('now'))
);
```

### Indexes

```sql
CREATE INDEX idx_accounts_userId ON accounts(userId);
CREATE INDEX idx_transactions_userId ON transactions(userId);
CREATE INDEX idx_transactions_accountId ON transactions(accountId);
CREATE INDEX idx_transactions_createdAt ON transactions(createdAt);
CREATE INDEX idx_transactions_type ON transactions(transactionType);
CREATE INDEX idx_misc_transactions_userId ON misc_transactions(userId);
CREATE INDEX idx_misc_transactions_type ON misc_transactions(transactionType);
CREATE INDEX idx_credit_cards_userId ON credit_cards(userId);
CREATE INDEX idx_cc_transactions_userId ON credit_card_transactions(userId);
CREATE INDEX idx_cc_transactions_cardId ON credit_card_transactions(cardId);
CREATE INDEX idx_emis_userId ON emis(userId);
CREATE INDEX idx_emis_status ON emis(status);
CREATE INDEX idx_emi_payments_emiId ON emi_payments(emiId);
CREATE INDEX idx_budgets_userId_month_year ON budgets(userId, month, year);
CREATE INDEX idx_notifications_userId ON notifications(userId);
CREATE INDEX idx_notifications_read ON notifications(userId, read);
CREATE INDEX idx_uploads_userId ON uploads(userId);
```

---

## 3. API Endpoints

### Auth Middleware

All endpoints below require `Authorization: Bearer <supabase-jwt>` header. The auth middleware:
1. Extracts token from header
2. Verifies via Supabase JWKS endpoint (`https://<project>.supabase.co/.well-known/jwks.json`)
3. Sets `userId` from JWT `sub` claim on context — **eliminates all IDOR vulnerabilities**

### 3.1 Accounts

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/accounts` | List user's accounts |
| POST | `/api/v1/accounts` | Create account |
| PUT | `/api/v1/accounts/:id` | Update account |
| DELETE | `/api/v1/accounts/:id` | Delete account (soft: check for transactions) |

### 3.2 Transactions

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/transactions` | List transactions (supports `?page=1&limit=20&type=INCOME`) |
| POST | `/api/v1/transactions` | Create transaction (atomically updates account balances via D1 batch) |
| DELETE | `/api/v1/transactions/:id` | Delete + reverse balance update (D1 batch) |

**Atomic transfer fix**: Use `db.batch([insertTxn, updateDebitAccount, updateCreditAccount])` — D1 batch is atomic. If any statement fails, all roll back.

### 3.3 P2P / Misc Transactions

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/misc-transactions?transactionType=BORROW` | List borrow OR lend transactions |
| POST | `/api/v1/misc-transactions` | Create P2P transaction + update account balance (D1 batch) |
| PUT | `/api/v1/misc-transactions/:id/settle` | Mark as settled |

### 3.4 Credit Cards

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/credit-cards` | List user's credit cards |
| POST | `/api/v1/credit-cards` | Add credit card |
| PUT | `/api/v1/credit-cards/:id` | Update card details |
| DELETE | `/api/v1/credit-cards/:id` | Remove card |
| GET | `/api/v1/credit-cards/:id/transactions` | List card transactions |
| POST | `/api/v1/credit-cards/:id/transactions` | Add card transaction (updates usedCredit, availableCredit atomically) |

### 3.5 EMIs

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/emis` | List all EMIs |
| POST | `/api/v1/emis` | Create EMI |
| PUT | `/api/v1/emis/:id` | Update EMI |
| DELETE | `/api/v1/emis/:id` | Delete EMI |
| GET | `/api/v1/emis/:id/payments` | List payments for an EMI |
| POST | `/api/v1/emis/:id/payments` | Record payment (updates paidInstallments, totalAmountPaid, outstandingBalance, nextDueDate atomically) |

### 3.6 Budgets

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/budgets?month=2&year=2026` | List budgets for a month/year (with spent amounts from transactions) |
| POST | `/api/v1/budgets` | Create/update budget (upsert on userId+category+month+year) |
| DELETE | `/api/v1/budgets/:id` | Delete budget |

**Spent calculation**: JOIN with `transactions` table to compute spent per category for the given month/year.

### 3.7 Notifications

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/notifications?page=1&limit=20` | List notifications (paginated) |
| GET | `/api/v1/notifications/unread-count` | Get unread count (for bell badge) |
| PUT | `/api/v1/notifications/:id/read` | Mark single as read |
| PUT | `/api/v1/notifications/read-all` | Mark all as read |
| DELETE | `/api/v1/notifications` | Delete selected (body: `{ ids: string[] }`) |

### 3.8 Uploads (Bulk Import)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/uploads/transactions` | Bulk import transactions (validated rows array) |
| POST | `/api/v1/uploads/p2p` | Bulk import P2P transactions |
| POST | `/api/v1/uploads/credit-card` | Bulk import CC transactions |
| POST | `/api/v1/uploads/emi` | Bulk import EMIs |
| GET | `/api/v1/uploads` | List upload history |

Each endpoint: validates every row with Zod, inserts valid rows via `db.batch()`, returns success/error counts, creates upload history record.

### 3.9 Users

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/users/me` | Get current user profile (from JWT) |
| PUT | `/api/v1/users/me` | Update profile (fullName, phoneNumber, username) |
| GET | `/api/v1/users/me/preferences` | Get user preferences |
| PUT | `/api/v1/users/me/preferences` | Update preferences (currency, dateFormat, notification toggles) |
| DELETE | `/api/v1/users/me` | Delete account + cascade all data |

### 3.10 Stats / Analytics

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/stats/accounts` | Account balances by type (savings, current, creditCard, total) |
| GET | `/api/v1/stats/transactions` | Current + last month overview (income, expenses, savings, remaining) |
| GET | `/api/v1/stats/misc-transactions?transactionType=BORROW` | P2P stats (sent, received, remaining) |
| GET | `/api/v1/stats/credit-cards` | Total limit, used, available, next EMI due |
| GET | `/api/v1/stats/emis` | Total liability, monthly outflow, active count, next due date |
| GET | `/api/v1/stats/budgets?month=2&year=2026` | Budget vs actual per category |
| GET | `/api/v1/analytics/spending-by-category?period=monthly` | Category breakdown for charts |
| GET | `/api/v1/analytics/monthly-trend?months=6` | Income vs expense trend (6/12 months) |
| GET | `/api/v1/analytics/top-expenses?limit=5` | Top spending categories |

---

## 4. Middleware Stack

```
Request → CORS → Rate Limit → Auth → Logger → Route Handler → Response
```

- **CORS**: Allow only `https://finomic.vercel.app` + `http://localhost:3000`
- **Rate Limit**: 30 req/min per userId (KV: `rate:{userId}` → counter + TTL)
- **Auth**: Verify Supabase JWT → set `userId` on context
- **Logger**: Log `{ method, path, userId, status, durationMs }` per request
- **Error Handler**: Global catch → `ApiErrorResponse` (never leak stack traces)

---

## 5. Security Fixes (All Resolved)

| Current Issue | Resolution |
|---------------|------------|
| IDOR (userId from query params) | userId derived from JWT `sub` claim — never from client |
| Non-atomic transfers | D1 `db.batch()` — all statements atomic |
| No auth middleware | All routes behind `authMiddleware` |
| Hardcoded credentials | Removed — real Supabase JWT verification |
| No input validation | Zod on every POST/PUT body |
| No rate limiting | KV-based token bucket (30 req/min) |
| Hardcoded production URL | `CORS_ORIGIN` env var |
| SQL injection risk | D1 parameterized `.bind()` — no string interpolation |

---

## 6. Frontend Changes (After Backend is Deployed)

### 6.1 `src/lib/axiosInstance.ts`
- Change `baseURL` to `process.env.NEXT_PUBLIC_API_URL` (Workers URL)
- Add request interceptor to attach `Authorization: Bearer <token>` from Supabase session

### 6.2 Redux Slices
- Remove `userId` param from all thunk API calls
- Backend extracts userId from JWT — frontend never sends it
- Files: `UserSlice.ts`, `AccountSlice.ts`, `TransactionSlice.ts` + any new slices

### 6.3 Delete `src/app/api/` directory
- All 7 route files + stats routes removed
- Server actions for auth remain (login/signup stay client-side via Supabase Auth)

### 6.4 Add `src/middleware.ts`
- Next.js middleware for frontend route protection
- Redirect unauthenticated users from `/(dashboard)/**` to `/auth/sign-in`
- Redirect authenticated users from `/(auth)/**` to `/dashboard`

---

## 7. Implementation Phases

### Phase 1: Foundation (Week 1)
**Deliverable**: Backend skeleton with auth + 3 core endpoints working locally

1. Scaffold Hono project (`npm create hono@latest -- --template cloudflare-workers`)
2. Install deps: `@supabase/supabase-js zod @hono/zod-validator`
3. Write `wrangler.toml` with D1 + KV bindings
4. Write full `schema.sql` (all 12 tables + indexes)
5. Run `wrangler d1 execute` to create tables
6. Implement `middleware/auth.ts` (JWT verification via Supabase JWKS)
7. Implement `lib/responses.ts` (ApiSuccessResponse, ApiErrorResponse)
8. Implement `routes/accounts.ts` (GET + POST)
9. Implement `routes/users.ts` (GET /me)
10. Implement `routes/stats.ts` (GET /stats/accounts)
11. Write Zod schemas for accounts + users
12. Test with `wrangler dev` + Postman

### Phase 2: Core Transactions (Week 2)
**Deliverable**: All original 7 endpoints ported with security fixes

1. Implement `routes/transactions.ts` — atomic balance updates via `db.batch()`
2. Implement `routes/misc-transactions.ts` — P2P with atomic balance updates
3. Implement `routes/stats.ts` — transaction stats + P2P stats
4. Write Zod schemas for transactions + misc-transactions
5. Implement `middleware/rateLimit.ts` (KV token bucket)
6. Implement `middleware/logger.ts`
7. Add CORS configuration
8. Deploy to Cloudflare Workers (`wrangler deploy`)

### Phase 3: New Feature Endpoints (Week 3)
**Deliverable**: All new feature APIs live

1. Implement `routes/credit-cards.ts` — CRUD + card transactions
2. Implement `routes/emis.ts` — CRUD + payments with installment tracking
3. Implement `routes/budgets.ts` — CRUD + spent calculation (JOIN with transactions)
4. Implement `routes/notifications.ts` — CRUD + unread count + mark read
5. Implement `routes/uploads.ts` — Bulk import with validation + history
6. Implement remaining stats endpoints (credit-cards, emis, budgets)
7. Implement analytics endpoints (spending-by-category, monthly-trend, top-expenses)
8. Write all remaining Zod schemas

### Phase 4: Frontend Migration (Week 4)
**Deliverable**: Frontend fully connected to external backend

1. Update `axiosInstance.ts` — new baseURL + JWT interceptor
2. Update all Redux thunks — remove userId params
3. Delete `src/app/api/` directory
4. Add `src/middleware.ts` for route protection
5. Replace dummy data in new features with API calls (add new Redux slices for credit-cards, emis, budgets, notifications)
6. End-to-end testing: login → dashboard → create transaction → verify balance update

### Phase 5: Polish & CI/CD (Week 5)
**Deliverable**: Production-ready with automated deployment

1. Set up GitHub Actions — lint, type-check, test, deploy on push
2. Write unit tests for Zod schemas + response helpers (Vitest)
3. Write integration tests for auth middleware + key routes
4. Set up Sentry for error monitoring
5. Set up UptimeRobot for availability monitoring
6. Create `.env.example` + deployment documentation

---

## 8. Verification

After each phase:
1. `wrangler dev` — starts locally with no errors
2. Auth middleware rejects requests without valid JWT
3. All endpoints return data matching frontend TypeScript types
4. POST routes reject invalid payloads (Zod validation errors returned)
5. Transfer operations are atomic (kill process mid-transfer → no partial state)
6. Rate limiter blocks after 30 req/min
7. CORS blocks requests from non-allowed origins

Final E2E:
- Sign up → login → create account → add transaction → check dashboard stats → verify balance updated → create budget → check analytics → bulk import → verify notifications
