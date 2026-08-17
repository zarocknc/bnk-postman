# BNK Postman Collections

Postman collections and environment for testing the **BNK microservices platform**. All requests are routed through the **API Gateway** (`http://localhost:8080`).

## Prerequisites

| Service | Port | Required for |
|---------|------|-------------|
| MongoDB | 27017 | All services |
| bnk-config-server | 8888 | All services (native config) |
| bnk-eureka-server | 8761 | Part II+ (service discovery) |
| bnk-gateway-server | 8080 | All collections (API Gateway) |
| bnk-client-service | 8081 | Part I-II |
| bnk-account-service | 8082 | Part I-II |
| bnk-credit-service | 8083 | Part I-III |
| bnk-creditcard-service | 8084 | Part I-II |
| bnk-transaction-service | 8085 | Part I-III |
| bnk-report-service | 8086 | Part I-II |
| bnk-auth-service | 9001 | Part III |
| bnk-debitcard-service | 8087 | Part III |
| bnk-yanki-service | 8088 | Part III |
| Kafka + Zookeeper | 9092/2181 | Part III (event-driven) |

## Import

1. Open Postman → **Import** → **File** → select all 3 files from `postman/`.
2. Select the **BNK Local** environment (top-right dropdown).

## Auth Flow (Part III)

The JWT token is **auto-captured** by the Postman test scripts:

1. **Register**: Run `Auth → Register User` (creates account with BCrypt password).
2. **Login**: Run `Auth → Login (captures JWT)` — the `accessToken` is automatically saved to `{{jwt_token}}`.
3. All subsequent requests use the `Bearer {{jwt_token}}` auth header at the collection level.

For Parts I-II, the Bearer token is configured but the auth-service may not be running. Requests will work without it if the gateway security filter is permissive.

## Chained Variables

Environment variables are auto-populated by test scripts for chaining:

| Variable | Set by | Used by |
|----------|--------|---------|
| `jwt_token` | Auth → Login | All requests (Bearer auth) |
| `refresh_token` | Auth → Login | Auth → Refresh Token |
| `client_id` | Clients → Create Client | All dependent services |
| `account_id` | Accounts → Create Account | Transactions, Debit Cards, Reports |
| `credit_id` | Credits → Create Credit | Transactions, Credit Rules |
| `creditcard_id` | Credit Cards → Create Credit Card | Transactions, Reports |
| `debitcard_id` | Debit Cards → Create Debit Card | Yanki → Link Debit Card |
| `yanki_wallet_id` | Yanki → Enroll Wallet | Yanki → Link Debit Card |
| `transaction_id` | Transactions → Register Deposit | Transactions → Get/Update/Delete |

## Collections

### BNK Part I-II (`BNK-PartI-II.postman_collection.json`)

| Folder | # Requests | Endpoints |
|--------|-----------|-----------|
| **Clients** | 5 | `POST/GET/GET/{id}/PUT/{id}/DELETE/{id}` `/clients` |
| **Accounts** | 10 | CRUD + `PUT /{id}/balance` + VIP/PYME/PLAZO_FIJO variants `/accounts` |
| **Credits** | 8 | CRUD + `PUT /{id}/balance` (payment) `/credits` |
| **Credit Cards** | 8 | CRUD + `POST /{id}/consume` + `POST /{id}/pay` `/creditcards` |
| **Transactions** | 13 | Register (DEPOSIT/WITHDRAW/PAYMENT/CONSUME) + `POST /transfer` + `POST /credit-payment` + CRUD `/transactions` |
| **Reports** | 4 | `GET /{clientId}/balances` + `GET /{clientId}/movements` + `GET /report` + `GET /{clientId}/last-movements` `/reports` |

### BNK Part III (`BNK-PartIII.postman_collection.json`)

| Folder | # Requests | Endpoints |
|--------|-----------|-----------|
| **Auth** | 4 | `POST /auth/register` + `POST /auth/login` + `POST /auth/refresh` + `GET /auth/validate` |
| **Debit Cards** | 6 | `POST /debit-cards` + `GET /{id}` + `GET ?clientId=` + `POST /{id}/movements` (DEBIT/CREDIT) + `GET /{id}/movements` |
| **Yanki** | 5 | `POST /yanki/enroll` + `POST /yanki/wallets/{id}/link-debit-card` + `POST /yanki/transfer` + `GET /yanki/wallets/{id}` + `GET /yanki/wallets?phoneNumber=` |
| **Credit Rules** | 2 | `POST /credits/check-overdue` + `POST /transactions/credit-payment` |

## Endpoint Summary (Real Paths)

| Service | Base Path | Methods |
|--------|-----------|---------|
| bnk-client-service | `/clients` | POST, GET, GET/{id}, PUT/{id}, DELETE/{id} |
| bnk-account-service | `/accounts` | POST, GET, GET/{id}, PUT/{id}, DELETE/{id}, PUT/{id}/balance |
| bnk-credit-service | `/credits` | POST, GET, GET/{id}, PUT/{id}, DELETE/{id}, PUT/{id}/balance, POST /check-overdue |
| bnk-creditcard-service | `/creditcards` | POST, GET, GET/{id}, PUT/{id}, DELETE/{id}, POST/{id}/consume, POST/{id}/pay |
| bnk-transaction-service | `/transactions` | POST, GET, GET/{id}, PUT/{id}, DELETE/{id}, POST /transfer, POST /credit-payment |
| bnk-report-service | `/reports` | GET, GET/{clientId}/balances, GET/{clientId}/movements, GET/{clientId}/last-movements |
| bnk-auth-service | `/auth` | POST /register, POST /login, POST /refresh, GET /validate |
| bnk-debitcard-service | `/debit-cards` | POST, GET, GET/{id}, POST/{id}/movements, GET/{id}/movements |
| bnk-yanki-service | `/yanki` | POST /enroll, POST /wallets/{id}/link-debit-card, POST /transfer, GET /wallets/{id}, GET /wallets |
