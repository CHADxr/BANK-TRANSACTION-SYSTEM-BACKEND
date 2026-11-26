# Bank Transaction System Backend

A double-entry ledger-based banking backend API built with **Node.js**, **Express 5**, and **MongoDB (Mongoose)**. Account balances are never stored as mutable fields—every balance is derived dynamically by aggregating immutable `CREDIT` and `DEBIT` entries in the ledger.

---

## Table of Contents

- [Features](#features)
- [Architecture & System Design](#architecture--system-design)
- [Project Structure](#project-structure)
- [Data Models](#data-models)
- [API Endpoints](#api-endpoints)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Author & License](#author--license)

---

## Features

- **Authentication & Token Revocation:**
  - User registration and login with `bcryptjs` password hashing and `jsonwebtoken` (3-day JWT expiry).
  - Supports authentication via HTTP cookie (`token`) or `Authorization: Bearer <token>` header.
  - Logout blacklists active tokens in MongoDB with a 3-day TTL index (`tokenBlackList`).
- **Ledger-Derived Balances:**
  - Account balances are computed on demand via a MongoDB aggregation pipeline (`totalCredit - totalDebit`) in `accountSchema.methods.getBalance`.
- **Immutable Double-Entry Ledger:**
  - Every transfer creates paired `DEBIT` and `CREDIT` ledger entries inside an ACID MongoDB session (`mongoose.startSession()`).
  - Ledger fields are marked `immutable: true` and Mongoose pre-hooks reject update and delete operations (`findOneAndUpdate`, `updateOne`, `updateMany`, `deleteOne`, `deleteMany`, `remove`, `findOneAndDelete`, `findOneAndReplace`).
- **Idempotent Transactions:**
  - Unique `idempotencyKey` prevents duplicate transfers on retries and returns the existing transaction status (`COMPLETED`, `PENDING`, `FAILED`, or `REVERSED`).
- **System User Seeding:**
  - Dedicated `/api/transactions/system/initial-funds` endpoint guarded by `authSystemUserMiddleware` (`user.systemUser === true`) to fund user accounts from a system account.
- **Email Notifications:**
  - Sends registration and transaction status emails via Nodemailer using Gmail OAuth2.

---

## Architecture & System Design

### High-Level Request Flow

```mermaid
flowchart LR
    Client["Client (REST / Postman)"] --> Express["Express App (src/app.js)"]
    Express --> AuthRouter["/api/auth"]
    Express --> AccountRouter["/api/accounts"]
    Express --> TxRouter["/api/transactions"]

    AccountRouter --> AuthMW["authMiddleware"]
    TxRouter --> AuthMW
    TxRouter --> SysMW["authSystemUserMiddleware"]

    AuthMW --> Blacklist[("tokenBlackList")]
    AuthMW --> UserDB[("users")]
    SysMW --> UserDB

    AuthRouter --> AuthCtrl["auth.controller"]
    AccountRouter --> AccCtrl["account.controller"]
    TxRouter --> TxCtrl["transaction.controller"]

    AuthCtrl --> EmailSvc["email.service (Gmail OAuth2)"]
    TxCtrl --> EmailSvc

    AccCtrl --> AccountDB[("accounts")]
    AccCtrl --> LedgerDB[("ledgers")]
    TxCtrl --> TxSession["MongoDB ACID Session"]
    TxSession --> TxDB[("transactions")]
    TxSession --> LedgerDB
```

### 10-Step Transaction Execution Flow

When `POST /api/transactions/` is called (`src/controllers/transaction.controller.js`):

1. **Validate Request:** Ensure `fromAccount`, `toAccount`, `amount`, and `idempotencyKey` are provided and both accounts exist.
2. **Idempotency Check:** Look up `idempotencyKey` in `transactions`; if present, return the existing state (`COMPLETED`, `PENDING`, `FAILED`, or `REVERSED`) without re-executing.
3. **Account Status Check:** Verify both `fromAccount` and `toAccount` have `status === "ACTIVE"`.
4. **Balance Derivation:** Aggregate `CREDIT - DEBIT` from `ledgers` for `fromAccount` and reject if `balance < amount`.
5. **Create Pending Transaction:** Start a MongoDB session/transaction and create a `Transaction` document with `status: "PENDING"`.
6. **Create DEBIT Entry:** Insert a `DEBIT` ledger entry for `fromAccount` within the session.
7. **Create CREDIT Entry:** Insert a `CREDIT` ledger entry for `toAccount` within the session.
8. **Mark Completed:** Update the transaction status to `COMPLETED` within the session.
9. **Commit Session:** Commit the MongoDB transaction and end the session.
10. **Send Notification:** Send a confirmation email to `req.user.email` via `emailService.sendTransactionEmail`.

---

## Project Structure

```text
BANK-TRANSACTION-SYSTEM-BACKEND/
├── server.js                              # Entry point: loads .env, connects to MongoDB, starts server on port 3000
├── package.json                           # Dependencies, npm scripts, author & repository metadata
├── package-lock.json                      # Locked dependency tree
├── .gitignore                             # Ignores /.env and /node_modules
└── src/
    ├── app.js                             # Express app setup, JSON & cookie-parser middleware, route mounting
    ├── config/
    │   └── db.js                          # Mongoose connection helper (process.env.MONGO_URI)
    ├── middleware/
    │   └── auth.middleware.js             # JWT verification, blacklist check, and systemUser authorization
    ├── models/
    │   ├── user.model.js                  # User schema, bcrypt pre-save hook, password comparison method
    │   ├── account.model.js               # Account schema (ACTIVE/FROZEN/CLOSED, INR default) & getBalance()
    │   ├── transaction.model.js           # Transaction schema with status enum & unique idempotencyKey
    │   ├── ledger.model.js                # Immutable double-entry ledger schema with modification-blocking hooks
    │   └── blackList.model.js             # JWT blacklist schema with 3-day MongoDB TTL index
    ├── controllers/
    │   ├── auth.controller.js             # Register, login, and logout (token blacklisting) handlers
    │   ├── account.controller.js          # Create account, list user accounts, get account balance
    │   └── transaction.controller.js      # User-to-user transfers & system initial-funds seeding
    ├── routes/
    │   ├── auth.routes.js                 # /api/auth routes
    │   ├── account.routes.js              # /api/accounts routes
    │   └── transaction.routes.js          # /api/transactions routes
    └── services/
        └── email.service.js               # Nodemailer Gmail OAuth2 transporter and email templates
```

---

## Data Models

| Model | Collection | Key Fields & Constraints |
| :--- | :--- | :--- |
| **User** | `users` | `email` (unique, lowercase, regex-validated), `name`, `password` (minlength 6, `select: false`, bcrypt hashed), `systemUser` (Boolean, default `false`, `immutable: true`, `select: false`) |
| **Account** | `accounts` | `user` (ObjectId -> `user`, indexed), `status` (`ACTIVE` \| `FROZEN` \| `CLOSED`, default `ACTIVE`), `currency` (default `"INR"`), compound index `{ user: 1, status: 1 }` |
| **Transaction** | `transactions` | `fromAccount` (ObjectId -> `account`), `toAccount` (ObjectId -> `account`), `status` (`PENDING` \| `COMPLETED` \| `FAILED` \| `REVERSED`), `amount` (`min: 0`), `idempotencyKey` (unique, indexed) |
| **Ledger** | `ledgers` | `account` (ObjectId -> `account`, immutable), `amount` (Number, immutable), `transaction` (ObjectId -> `transaction`, immutable), `type` (`CREDIT` \| `DEBIT`, immutable) |
| **TokenBlacklist** | `tokenblacklists` | `token` (unique string), `createdAt` TTL index (`expireAfterSeconds: 259200` / 3 days) |

---

## API Endpoints

### Health Check

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | Returns `"Ledger Service is up and running"` |

### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Body / Headers | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | `{ email, name, password }` | `201` User + JWT (sets `token` cookie) / `422` Duplicate email |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | `200` User + JWT (sets `token` cookie) / `401` Invalid credentials |
| `POST` | `/api/auth/logout` | Optional Token | Cookie `token` or `Authorization: Bearer <token>` | `200` Blacklists token & clears cookie |

### Accounts (`/api/accounts`)

> All account endpoints require a valid JWT via `token` cookie or `Authorization: Bearer <token>`.

| Method | Endpoint | Auth | Description | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/accounts/` | User JWT | Creates a new `ACTIVE` account (`INR`) for `req.user` | `201` `{ account }` |
| `GET` | `/api/accounts/` | User JWT | Lists all accounts belonging to `req.user` | `200` `{ accounts }` |
| `GET` | `/api/accounts/balance/:accountId` | User JWT | Computes current balance from ledger entries | `200` `{ accountId, balance }` / `404` Not found |

### Transactions (`/api/transactions`)

| Method | Endpoint | Auth | Body | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/transactions/` | User JWT | `{ fromAccount, toAccount, amount, idempotencyKey }` | `201` Completed / `200` Idempotent replay / `400` Validation or balance error / `500` Previously failed or reversed |
| `POST` | `/api/transactions/system/initial-funds` | System User JWT (`systemUser: true`) | `{ toAccount, amount, idempotencyKey }` | `201` Initial funds completed / `400` Invalid account or missing fields |

---

## Environment Variables

Create a `.env` file in the root directory with the following variables:

| Variable | Description |
| :--- | :--- |
| `MONGO_URI` | MongoDB connection string (must support multi-document transactions, e.g., MongoDB Atlas or a local replica set) |
| `JWT_SECRET` | Secret key used to sign and verify JWT tokens |
| `EMAIL_USER` | Gmail address used as the Nodemailer sender |
| `CLIENT_ID` | Google OAuth2 client ID for Gmail API |
| `CLIENT_SECRET` | Google OAuth2 client secret for Gmail API |
| `REFRESH_TOKEN` | Google OAuth2 refresh token for Gmail API |

> **Note:** The HTTP server listens on port `3000` by default in `server.js`.

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended)
- **MongoDB** running as a replica set or **MongoDB Atlas** cluster (required for `mongoose.startSession()` transactions)
- **Google OAuth2 credentials** configured for Gmail if email notifications are enabled

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/CHADxr/BANK-TRANSACTION-SYSTEM-BACKEND.git
   cd BANK-TRANSACTION-SYSTEM-BACKEND
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the project root and populate the variables listed in [Environment Variables](#environment-variables).

4. **Start the server:**
   ```bash
   # Development (with nodemon)
   npm run dev

   # Production
   npm start
   ```

---

## Author & License

- **Author:** VinitxDev (`pandeyvinit9555@gmail.com`)
- **Repository:** [CHADxr/BANK-TRANSACTION-SYSTEM-BACKEND](https://github.com/CHADxr/BANK-TRANSACTION-SYSTEM-BACKEND)
- **License:** ISC
