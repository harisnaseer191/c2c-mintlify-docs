# C2C Mobile API Reference

**Base URL**: `https://<host>/api`  
**Auth**: Bearer JWT from `POST /api/auth/member-login`  
**Content-Type**: `application/json`

> **Always use `https://`** — the server redirects HTTP (port 80) to HTTPS (port 443) with a 301. HTTP clients that follow the redirect convert POST to GET, causing a 405. Use HTTPS directly to avoid this.

---

## Table of Contents

1. [Authentication](#authentication)
2. [Member Profile](#member-profile)
3. [Orders](#orders)
4. [Realtime Order Delivery](#realtime-order-delivery)
5. [Availability](#availability)
6. [Payment Accounts](#payment-accounts)
7. [Recharge Requests](#recharge-requests)
8. [Withdrawal Requests](#withdrawal-requests)
9. [Platform Accounts](#platform-accounts)
10. [Error Format](#error-format)
11. [Pagination Format](#pagination-format)
12. [Enum Reference](#enum-reference)

---

## Authentication

### Login (Member)

```
POST /api/auth/member-login
```

No authentication required.

**Request**
```json
{
  "phoneNumber": "03001234567",
  "password": "YourPassword123"
}
```

**Response 200**
```json
{
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "def50200...",
    "expiresAt": "2026-06-07T12:00:00Z"
  }
}
```

**Response 401** — Invalid credentials  
**Response 423** — Account locked (5 failed attempts → 15-minute lockout)

---

### Refresh Token

```
POST /api/auth/refresh
```

No authentication required.

**Request**
```json
{
  "refreshToken": "def50200..."
}
```

**Response 200** — Same shape as login response.

---

### Logout

```
POST /api/auth/logout
```

**Auth**: Bearer JWT required.

**Request**
```json
{
  "refreshToken": "def50200..."
}
```

**Response 200**
```json
{ "message": "Success." }
```

---

### Change Password

```
POST /api/auth/change-password
```

**Auth**: Bearer JWT required.

**Request**
```json
{
  "currentPassword": "OldPassword",
  "newPassword": "NewPassword123"
}
```

**Response 200**
```json
{ "message": "Success." }
```

---

## Member Profile

### Get My Profile

```
GET /api/member/me
```

**Auth**: Bearer JWT required.

**Response 200**
```json
{
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "userId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "fullName": "Ali Hassan",
    "phoneNumber": "03001234567",
    "country": "PK",
    "currency": "PKR",
    "payLimit": 50000.00,
    "drawLimit": 30000.00,
    "availableBalance": 12500.00,
    "frozenBalance": 2000.00,
    "isOnline": true,
    "collectionsEnabled": true,
    "withdrawalsEnabled": false,
    "status": "Active",
    "activePaymentAccounts": [
      {
        "id": "8c6b1c3a-...",
        "walletType": "JazzCash",
        "accountNumber": "03001234567",
        "accountHolderName": "Ali Hassan",
        "isActive": true,
        "status": "Approved",
        "accountTypeLabel": "JazzCash Account Number",
        "orderLimit": 20,
        "amountLimit": 50000.00,
        "limitPeriod": "Daily",
        "limitsSetAt": "2026-11-10T09:00:00+05:00",
        "receiveUsage": {
          "ordersReceived": 12, "amountReceived": 30000.00, "ordersOpen": 2, "amountOpen": 5000.00,
          "ordersLeft": 6, "amountLeft": 15000.00, "isFull": false,
          "periodStartedAt": "2026-11-10T00:00:00+05:00", "resetsAt": "2026-11-11T00:00:00+05:00"
        }
      }
    ],
    "createdAt": "2026-01-15T09:00:00Z",
    "withdrawalRequestsEnabled": false,
    "receiveLimitsRequired": false
  }
}
```

`activePaymentAccounts` are the accounts deposits are paid into now, each with its [receive limits](#receive-limits)
and what counts against them (`receiveUsage`). `receiveLimitsRequired` is `true` while one of them has no limits yet
(`limitsSetAt: null`): turning Collections on asks for them first (see [Update Availability](#update-availability)).

`withdrawalRequestsEnabled` says whether the member can send a new [withdrawal request](#withdrawal-requests). It is
`false` for now (server setting `MemberFinance:WithdrawalRequestsEnabled`). While it is `false`, or absent, the app
shows a notice on the Withdraw tab instead of the form — "Withdrawal requests are not available right now. To withdraw
your balance, use Payin/Collection…" with a **Go to Collections** button — and keeps the request history below it.

`withdrawalsEnabled` is something else: the member's **Receive Withdrawals** switch, which decides whether they are
given new withdrawal *orders* to pay out (see [Update Availability](#update-availability)). It is never `true`
together with `collectionsEnabled`. The app shows it as a switch on the Payment List and locks each of the two
switches, with the reason, while the other is on.

**Response 401** — Not authenticated  
**Response 404** — No member record found for this account

---

## Orders

### List My Orders

```
GET /api/member/orders
```

**Auth**: Bearer JWT required.

**Query Parameters**

| Parameter  | Type     | Default | Description                              |
|------------|----------|---------|------------------------------------------|
| `page`     | int      | 1       | Page number (ignored when `cursor` is given) |
| `pageSize` | int      | 20      | Items per page (1–100)                   |
| `cursor`   | string   | —       | The previous page's `nextCursor`: returns the orders after it. Opaque — pass it back unchanged |
| `search`   | string   | —       | Part of an identifier the member sees on an order, any case (max 100 characters) — see below |
| `statuses` | string[] | —       | Filter by status (repeatable query param). Only [`OrderStatus`](#orderstatus) values; any other value is refused with `400` |
| `orderType`| string   | —       | `Deposit` or `Withdrawal`                |
| `fromDate` | datetime | —       | Filter from date (ISO 8601)              |
| `toDate`   | datetime | —       | Filter to date (ISO 8601)                |
| `paymentAccountId` | uuid | —   | Only the orders on one of the member's own accounts: deposits paid into it, withdrawals paid out of it |

The list is the member's **whole** order history — every type and status — newest first (`createdAt` descending,
ties broken by `id`, so the order never changes between requests). Search, filters and paging all run on the server
over that whole history, never only over a page the app has loaded.

**Paging.** For a list that loads more as the member scrolls, ask for the first page without `cursor`, then pass each
response's `nextCursor` as `cursor` to get the next one, until `nextCursor` is `null`. A cursor page starts strictly
after the last order the member already has, so orders created in the meantime never repeat an order or skip one
(with `page` numbers, a new order pushes the last order of page 1 onto page 2). Keep the same filters and `search` while
following a cursor; when they change, start again without one. To show new orders, fetch the first page again.
`page` still works for a numbered list. An invalid `cursor` is refused with `400`.

**The account a deposit was paid into.** Every deposit with a member carries the member's own receiving account —
`paymentAccountId`, `accountNumber`, `accountHolderName`, `accountTypeLabel`, `walletType`, `bankName` — so a list can
show which of the member's accounts (and so which wallet app) to check for the payment. The member app shows it in full
under **Received in** on every deposit card. Filtering by stage uses `statuses`: the app offers "Waiting for customer
payment" (`AwaitingCustomerPayment`), "Needs your confirmation" (`AwaitingMemberConfirmation`), "Needs your payment"
(`AwaitingMemberPayout`), "Needs your action / overdue" (`Assigned`, `Frozen`), "Under admin review" (`ManualReview`),
"Completed", "Rejected" and "Cancelled or expired", besides whole outcomes.

**Search** matches part of any of these, ignoring case: `orderReference`, `txnRefNo`, `memberTxnRefNo`,
`customerSubmittedTxnRef`, `payerIdentifier` (the customer's account of a deposit) and `customerAccountNumber` (the
customer's account of a withdrawal). It never matches the merchant's own reference or customer id, and never another
member's orders.

**Example**
```
GET /api/member/orders?statuses=Assigned&statuses=Frozen&page=1&pageSize=10
GET /api/member/orders?search=ORD-2026&orderType=Withdrawal&pageSize=20
GET /api/member/orders?orderType=Deposit&statuses=AwaitingCustomerPayment&paymentAccountId=8c6b1c3a-...
GET /api/member/orders?search=ORD-2026&orderType=Withdrawal&pageSize=20&cursor=NjM5MjU1NzM...
```

**Response 200**
```json
{
  "data": {
    "items": [
      {
        "id": "abc123...",
        "memberId": "3fa85f64...",
        "memberName": "Ali Hassan",
        "paymentAccountId": "8c6b1c3a...",
        "accountNumber": "03001234567",
        "accountHolderName": "Ali Hassan",
        "bankName": null,
        "walletType": "JazzCash",
        "orderType": "Deposit",
        "status": "AwaitingCustomerPayment",
        "currency": "PKR",
        "amount": 5000.00,
        "commissionAmount": null,
        "commissionRate": 0.025,
        "expectedCommission": 125.00,
        "orderReference": "ORD-20260607-001",
        "txnRefNo": null,
        "memberTxnRefNo": null,
        "customerSubmittedTxnRef": null,
        "customerSubmittedTxnRefAt": null,
        "proofKind": "PayerWalletNumber",
        "payerIdentifier": "03009876543",
        "payerIdentifierKind": "PayerWalletNumber",
        "payerWalletProvider": "JazzCash",
        "payerIdentifierLabel": "Customer's JazzCash account number",
        "payerIdentifierSubmittedAt": "2026-06-07T10:00:00Z",
        "customerIdentifier": "CUST-1",
        "merchantApiKeyId": "…",
        "merchantApiKeyName": "Store key",
        "merchantName": "QA Store",
        "cancellationReason": null,
        "customerAccountNumber": null,
        "customerAccountHolderName": null,
        "customerWalletType": null,
        "accountKind": "AccountNumber",
        "accountTypeLabel": "JazzCash Account Number",
        "evidence": [],
        "allowedActions": ["Confirm", "Reject"],
        "assignedAt": "2026-06-07T10:00:00Z",
        "expiresAt": "2026-06-07T10:13:00Z",
        "confirmedAt": null,
        "cancelledAt": null,
        "frozenAt": null,
        "queuedAt": null,
        "createdAt": "2026-06-07T09:58:00Z",
        "updatedAt": "2026-06-07T10:00:00Z"
      }
    ],
    "totalCount": 42,
    "page": 1,
    "pageSize": 20,
    "totalPages": 3,
    "hasNextPage": true,
    "hasPreviousPage": false,
    "nextCursor": "NjM5MjU1NzM5MjAwMDAwMDAwLjNmYTg1ZjY0NTcxNzQ1NjJiM2ZjMmM5NjNmNjZhZmE2"
  }
}
```

`totalCount` is the number of orders matching the filters and `search` in the whole history. `nextCursor` is `null` on
the last page; follow it rather than `hasNextPage` when paging by cursor.

---

### The Order object — two parties, never mixed

Every order returned to the member app (list items, order detail, action responses) has the same fields. An order
has **two parties**, and their accounts are separate fields:

| Fields | Whose | Deposit | Withdrawal |
|---|---|---|---|
| `paymentAccountId`, `accountNumber`, `accountHolderName`, `bankName`, `walletType`, `accountKind`, `accountTypeLabel` | **the member** | the member's **receiving** account the customer pays into | the member's **source** account the payout was sent from — `null` until the member confirms |
| `customerAccountNumber`, `customerAccountHolderName`, `customerWalletType` | **the customer** | `null` | the customer's wallet the payout is **sent to** (`customerAccountHolderName` may be `null`) |

The app must show a withdrawal's destination from the `customer*` fields — never from `accountNumber`, which is the
member's own account.

| Field | Meaning |
|---|---|
| `accountKind` | [`PaymentAccountKind`](#paymentaccountkind): `AccountNumber` \| `TillId` \| `Qr` — what identifies the member's account. Never `null` once the order has a member account (`null` only while `walletType` is `null`) |
| `accountTypeLabel` | Display name of the member's account type, e.g. `"JazzCash Till ID"`, `"JazzCash QR"`, `"Direct Bank Account"` (`null` when there is no account yet) |
| `accountNumber` | The member's account number or Till ID. **QR deposit**: the wallet number / Till ID the member registered for that QR code. **Bank Account deposit**: the member's bank account number or IBAN |
| `bankName` | The bank of the member's own account when it is a bank account (`walletType: BankAccount`), e.g. `"Meezan Bank"`; `null` for every wallet account and while the order has no member account |
| `commissionAmount` | The commission paid to the member when the order completed; `null` until then |
| `commissionRate` | The member's commission rate for this order (e.g. `0.025` = 2.5%), fixed when the order is assigned to them from their day/night rate for the order type (the shift the order was created in). If the order is reassigned, it is set again from the new member's rate. `null` while the order has no member |
| `expectedCommission` | **The member's reward**: what completing the order earns, `amount × commissionRate` rounded to 4 decimal places — the same amount completion pays. Once the order completed it equals `commissionAmount`. `null` while the order has no member. Show this as the order's reward; an older API without it only had `commissionAmount` |
| `merchantName` | The merchant the order came from |
| `cancellationReason` | Why the order was rejected / cancelled, when it was |
| `rejectAvailableAt` | When the member may first reject the order: a **deposit** can only be rejected once the admin's *deposit reject threshold* (default 10 minutes) has passed since `assignedAt`. Absent when rejecting is not delayed (withdrawals, a threshold of 0) or `Reject` is not in `allowedActions`. Informational only: the app never compares it with the phone's clock, which may be set wrong. Tapping Reject always opens the reason sheet and the API decides — a rejection that is too early is refused with 422 `order.rejectNotYetAllowed` and the time left, which the app shows before closing the sheet. Confirming is never delayed |
| `completeRejectedUntil` | **Rejected deposit the member rejected themselves, or that was auto-rejected while assigned to them**: until when they may still complete it, because the customer's payment arrived late — see [Complete Rejected Deposit](#complete-rejected-deposit). Absent for every other order: withdrawals, a deposit an administrator rejected, one rejected longer ago than the admin's completion window (default 72 hours), or when administrators turned the feature off. Show the **Mark as payment received** action only while it is present and in the future; the API decides either way |
| `proofKind` | **Deposit**: what the customer of this order gave so the member can find the payment — [`OrderProofKind`](#orderproofkind). `PayerWalletNumber` on every new deposit, whatever the payment method; `TransactionIdDigits` and `PayerIbanLastFour` only appear on orders created before this release. `null` for withdrawals and while the order has no member account. See [What the customer submits](#what-the-customer-submits-proofkind) |
| `payerIdentifier` | **Deposit**: the wallet account number the customer *says* they pay from — their JazzCash account for a JazzCash method, their Easypaisa account for an Easypaisa method, and on a Bank Account deposit the JazzCash or Easypaisa wallet they send the bank transfer from (`03XXXXXXXXX`). The customer gives it before the order is assigned, so it is there from the moment the order reaches the member. A claim, **not verification**, and **never a transaction ID**. `null` for withdrawals. (On orders created before this release it can be the last 4 digits of the customer's Easypaisa IBAN — `PayerIbanLastFour` — or `null`) |
| `payerIdentifierKind` | `PayerWalletNumber` \| `null` — what `payerIdentifier` is (`PayerIbanLastFour` only on orders created before this release) |
| `payerWalletProvider` | **Deposit**: `JazzCash` \| `Easypaisa` \| `null` — the provider of the wallet the customer said they pay from (the wallet `payerIdentifier` is with). On a JazzCash or Easypaisa method it is the method's own provider; on a Bank Account deposit it is the wallet the customer chose on the checkout page. `null` for withdrawals and on orders whose customer submitted their account before this release |
| `payerIdentifierLabel` | What it is, in words, to label it with: `"Customer's JazzCash account number"` / `"Customer's Easypaisa account number"` (`null` when there is none). On a Bank Account deposit it names the wallet in `payerWalletProvider` |
| `payerIdentifierSubmittedAt` | When the customer submitted it |
| `customerSubmittedTxnRef` | **Orders created before this release only** (`proofKind: TransactionIdDigits`): the last digits of the TID the customer *said* they paid with — a claim, **not verification**. The customer is no longer asked for a transaction ID, so it is `null` on every new order |
| `customerSubmittedTxnRefAt` | When the customer submitted it (`null` on every new order) |
| `memberTxnRefNo` | **Withdrawal**: the member's payout TID — the full TID, in upper case, when the customer's wallet is JazzCash or Easypaisa; the last 4 digits when it is a bank account (and on wallet withdrawals completed before the full TID was required). **Deposit**: the member's optional reference |
| `evidence[]` | Images attached to the order: `{ id, kind, contentType, sizeBytes, uploadedAt }`. `kind` is `CustomerPaymentProof` (deposit, uploaded by the customer — not verification), `MemberPayoutProof` or `AbnormalPaymentEvidence` (withdrawal, uploaded by the member). Fetch the bytes from [Get Order Evidence](#get-order-evidence) |
| `allowedActions` | What the assigned member may do **now**: any of `Confirm`, `Reject`, `ReportAbnormalPayment`, `Cancel`. Render action buttons from this list — never from status comparisons. `Cancel` is legacy-only; the app does not offer it |

`allowedActions` by state:

| Order | Status | `allowedActions` |
|---|---|---|
| Deposit | `AwaitingCustomerPayment` — how a deposit reaches the member | `Confirm`, `Reject` |
| Deposit | `AwaitingMemberConfirmation` — the customer reported the payment as sent | `Confirm`, `Reject` |
| Withdrawal | `AwaitingMemberPayout` | `Confirm`, `Reject`, `ReportAbnormalPayment` |
| Either | `Assigned` / `Frozen` (legacy) | the above plus `Cancel` |
| Either | anything else (completed, closed, under admin review) | `[]` |

A `Rejected` deposit has `allowedActions: []`; whether its member can still complete it is `completeRejectedUntil`, not `allowedActions`.

#### What the customer submits (`proofKind`)

On every deposit — all seven payment methods — the customer gives **the wallet account number they pay from** on the
checkout page, **before** a member is assigned. A deposit therefore reaches the member in status
`AwaitingCustomerPayment` with `allowedActions: ["Confirm", "Reject"]` and the payer account already on it:

| Field | Value on a new deposit |
|---|---|
| `proofKind` | `PayerWalletNumber` |
| `payerIdentifier` | The customer's wallet account number, e.g. `03009876543` |
| `payerIdentifierKind` | `PayerWalletNumber` |
| `payerWalletProvider` | `JazzCash` or `Easypaisa`: the provider of that wallet |
| `payerIdentifierLabel` | `"Customer's JazzCash account number"` (JazzCash Account Number / Till ID / QR) or `"Customer's Easypaisa account number"` (Easypaisa Account Number / Till ID / QR). Direct Bank Account: whichever of the two the customer pays from |
| `payerIdentifierSubmittedAt` | When the customer submitted it |

No transaction ID and no IBAN digits are asked for. The member **confirms** when a payment of the order's amount
arrives from that account, or **rejects** if it does not. The customer reports nothing after paying: the checkout
page no longer has an "I have sent the payment" button, so the order stays `AwaitingCustomerPayment` until the member
decides. It does not expire with the checkout link, but it is **auto-rejected** when it is still open after the admin's
*Auto-reject open deposits after* time (Admin portal → Settings → Order Rules, default 60 minutes after the order's
`createdAt`, not its `assignedAt`; 0 turns it off): it becomes `Rejected` with `cancellationReason` `Auto-rejected: not
completed within 60 minutes of creation.`, the member receives `OrderExpired`, and the merchant is told it failed. If the payment arrives after that,
the member completes it as a [rejected deposit](#complete-rejected-deposit). `AwaitingMemberConfirmation` and the
`OrderSubmitted` event remain for an order whose payment was reported as sent (now only when an administrator sets that
status): the same two actions and the same auto-reject time apply. Such an order has no confirmation deadline
(`expiresAt` is `null`): it waits for its member until the auto-reject time and is never escalated to `ManualReview`
for running out of time. With auto-reject set to 0 it waits until the member or an administrator decides. When an
administrator puts a deposit back in progress, its auto-reject time restarts from that change (the reason then ends
`of being reopened by an administrator.`); a deposit assigned before the time moved to `createdAt` still counts from
its assignment (`of assignment.`).

`TransactionIdDigits` (the last digits of a transaction ID, in `customerSubmittedTxnRef`) and `PayerIbanLastFour` (the
last 4 digits of the customer's Easypaisa IBAN, in `payerIdentifier`) only appear on orders created before this
release.

**Bank Account deposits.** The customer pays the member's bank account by bank transfer **from their JazzCash or
Easypaisa wallet**. On the checkout page they choose that wallet and enter its account number, so `payerIdentifier` is
a wallet number (`03XXXXXXXXX`) here too — never a bank account number — and `payerWalletProvider` says which wallet
it is with: `payerIdentifierLabel` reads `"Customer's JazzCash account number"` or `"Customer's Easypaisa account
number"`. The order's own `bankName`, `accountHolderName` (the account title) and `accountNumber` are what the
customer was shown to pay, and Order Details shows the bank name with the receiving account. The member looks for a
transfer of the order's amount from that wallet among the payments received in their bank account.

On Order Details and in the confirm sheet the value sits under **"Customer-submitted payment (not verified)"**, with a
Copy button and the time it was submitted. It is a verification aid — the member looks for a payment of the order
amount from that sender in their own wallet app, or in their banking app for a deposit into a Direct Bank
Account — and not proof. The app shows a payer identifier only on the assigned
member's own order screens — never in a toast, a notification or a log.

---

### Get Order by ID

```
GET /api/member/orders/{id}
```

**Auth**: Bearer JWT required.

The app calls this whenever Order Details gains focus and after an order hub event, so `allowedActions` is current.

**Response 200** — The [Order object](#the-order-object--two-parties-never-mixed) plus `auditLogs`  
**Response 403** — Order belongs to a different member  
**Response 404** — Order not found

---

### Confirm Order

```
POST /api/member/orders/{id}/confirm
```

**Auth**: Bearer JWT required.

**Request — deposit** (both fields optional — `{}` is valid)
```json
{
  "memberTxnRefNo": "5678"
}
```

`memberTxnRefNo` — optional for deposits: the member's own reference, e.g. the last digits of the incoming
transaction ID (at most 32 characters). The app sends it only when the member typed one. A deposit can be confirmed
as soon as it is assigned (`AwaitingCustomerPayment`): before confirming, look in your wallet app (your banking app for a
Direct Bank Account) for a payment of the
order's amount from `payerIdentifier` (see [What the customer submits](#what-the-customer-submits-proofkind)) — it is
the customer's claim, not proof. Confirm when that payment has arrived; [reject](#reject-order) if it has not. The
request is the same for all seven payment methods and sends no payer identifier back. (On an order created before this
release with `proofKind: TransactionIdDigits`, compare `customerSubmittedTxnRef` instead.)

**Request — withdrawal** (both fields required)
```json
{
  "sourcePaymentAccountId": "3f1c…",
  "memberTxnRefNo": "0123456789"
}
```

- `sourcePaymentAccountId` — the id of one of **your own** wallet accounts this withdrawal can be paid from. Take
  the list from [`GET /api/member/orders/{id}/payout-source-accounts`](#list-payout-source-accounts): the accounts
  that are approved, not on hold, and **with the customer's provider**. A payout is sent within one provider — a
  JazzCash customer from one of your JazzCash accounts, an Easypaisa customer from one of your Easypaisa
  accounts; another provider is refused with 400. An account you switched off for
  receiving deposits can still be used; a pending, rejected, admin-deactivated or on-hold one cannot.
- `memberTxnRefNo` — the outgoing transaction ID (TID). What it must be depends on the customer's wallet
  (`customerWalletType`), as below. It is kept for reconciliation; it is not proof of payment.

| Customer's wallet | `memberTxnRefNo` |
|-------------------|------------------|
| JazzCash or Easypaisa (`JazzCash`, `Easypaisa`, `EasypaisaTillID`, …) | The **full TID**: 4 to 32 letters or digits, with no spaces or symbols. It is trimmed and upper-cased before it is checked and stored, so `ab12cd34ef` is stored as `AB12CD34EF`. A TID completes only one withdrawal of its provider, and it cannot be the TID of a payment received into a wallet (both refused with 409) |
| Bank account (`BankAccount`) | **Exactly the last 4 digits** (0–9) of the TID, as before |

Sending the same confirmation again (same account and TID, e.g. after a lost response) returns 200 with the
completed order without settling it twice.

For a wallet withdrawal the TIDs are compared after normalization: sending `ab12cd34ef` again after `AB12CD34EF`,
with the same account, still returns 200.

**Response 200** — Confirmed order
```json
{
  "data": { "id": "abc123...", "status": "Completed", "paymentAccountId": "3f1c…", "memberTxnRefNo": "0123456789", ... }
}
```

**Response 400** — Order cannot be confirmed (`Confirm` is not in its `allowedActions` — the message says why), or a withdrawal completion is invalid:
  - `Select the wallet account you sent the payment from.`
  - `code: "order.tidRequired"` — `Enter the full transaction ID (TID) of your payment.` (JazzCash or Easypaisa customer, no TID)
  - `code: "order.tidInvalid"` — `The TID must be 4 to 32 letters or digits, with no spaces or symbols.` (JazzCash or Easypaisa customer)
  - `Enter the last 4 digits of the transaction ID (TID) of your payment.` (bank-account customer)
  - `The TID must be exactly the last 4 digits of the transaction ID (numbers only).` (bank-account customer)
  - `The selected source account is not one of your wallet accounts.`
  - `The selected source account is on hold by the administrator. Choose another account or contact support.`
  - `The selected source account is not approved for payments. Choose one of your approved accounts.`
  - `Your JazzCash Account Number account cannot send to a Easypaisa wallet. Choose one of your Easypaisa accounts.` (the source is with another provider than the customer's wallet)

**Response 409** — The order was updated concurrently; reload and try again. Or, for a JazzCash or Easypaisa
customer, the TID was refused: nothing is settled and the order is unchanged, so correct the TID and confirm again:
  - `code: "order.tidAlreadyUsed"` — `This TID is already used on another completed withdrawal. Check the TID and try again.`
  - `code: "order.tidMatchesIncomingPayment"` — `This TID belongs to a payment you received, not one you sent. Enter the TID of your payout.`

**Response 403** — Order belongs to a different member  
**Response 404** — Order not found

---

### List Payout Source Accounts

```
GET /api/member/orders/{id}/payout-source-accounts
Authorization: Bearer <accessToken>
```

The member's own accounts a withdrawal assigned to them can be paid from — fill the "paid from" list with it and
offer it as it comes. An account is listed when it is approved, not on hold, not removed, and with the customer's
provider:

| Customer's wallet (`customerWalletType`) | Accounts listed |
|---|---|
| `JazzCash` | Your JazzCash accounts — whatever their type |
| `Easypaisa`, `EasypaisaTillID` | Your Easypaisa accounts — whatever their type |

(A withdrawal's customer wallet is never one of the deposit-only channels `JazzCashTillID`, `JazzCashQR`,
`EasypaisaQR`.)

**Response 200** — `data` is an array of [PaymentAccount](#the-paymentaccount-object) (possibly empty: the member
then has no account that can pay this order and should add one or reject the order).

**Response 403** — The order is assigned to another member  
**Response 404** — Order not found  
**Response 409** — The order is a deposit

---

### Reject Order

```
POST /api/member/orders/{id}/reject
```

**Auth**: Bearer JWT required.

The member declines the order: the deposit did not arrive, or they will not pay the withdrawal out. Nothing was
settled, so nothing is reversed.
If the customer's payment reaches the member after they rejected a **deposit**, they can still complete it for a while: see
[Complete Rejected Deposit](#complete-rejected-deposit).

**Request**
```json
{
  "reason": "Payment not received"
}
```

`reason` — **required**, at most 500 characters.

A **deposit** can only be rejected once the platform's *deposit reject threshold* has passed since the order was
assigned to the member (`assignedAt`). Administrators set it for every member (Admin portal → Settings → Order Rules;
default 10 minutes, 0 turns it off). The order's `rejectAvailableAt` says when that is. Withdrawals are not delayed.
Only this endpoint enforces the threshold, against the server's clock: a client must not block Reject by comparing
`rejectAvailableAt` with the device's clock, which may be wrong by hours.

**Response 200** — Rejected order  
**Response 400** — `reason` is missing  
**Response 409** — `Reject` is not in the order's `allowedActions` (the message says why, e.g. "This order is already completed.")  
**Response 422** — `code: "order.rejectNotYetAllowed"`: too early to reject this deposit. The message gives the time left in whole minutes, rounded up — "You can reject this order in 7 minutes." (or "…in less than a minute.")  
**Response 403** — Order belongs to a different member  
**Response 404** — Order not found

---

### Complete Rejected Deposit

```
POST /api/member/orders/{id}/complete-rejected
```

**Auth**: Bearer JWT required.

The member rejected a **deposit** because the customer's payment had not arrived, and it has arrived since. Completing
it settles the order exactly like a confirmation (the member's balance is debited the amount less their commission, the
merchant is credited the amount less its fee, on the terms fixed for the order) and sends the merchant
`order.completed`. The rejection stays in the order's history.

Only while the order's `completeRejectedUntil` is present: a deposit the **calling member rejected themselves**, or one
the system **auto-rejected** while it was assigned to them (it was still open after the admin's auto-reject time), within
the admin's completion window (Admin portal → Settings → Order Rules, *Complete rejected deposits within*, default 72
hours after the rejection; 0 turns it off). Never a withdrawal, never another status, never a deposit an administrator
rejected.

**Request**
```json
{
  "reason": "Payment received after order rejection",
  "paymentReceived": true
}
```

`reason` — **required**, at most 500 characters. The app offers *Payment received after order rejection*, *Payment was
delayed by the wallet provider*, *Payment was initially missed during verification*, *Payment confirmed after checking
the transaction history*, or the member's own words.  
`paymentReceived` — **required**, must be `true`: the member confirms the money is in their account.

The member's free balance (available balance minus their open deposits) must cover the deposit, as when a deposit is
assigned to them. Repeating a completion that went through answers 200 with the completed order and moves no money again.

**Response 200** — Completed order  
**Response 400** — `reason` missing, or `paymentReceived` not `true`  
**Response 403** — Order belongs to a different member, or the deposit was not rejected by this member (an administrator's rejection is left to administrators)  
**Response 409** — Not a rejected deposit (a withdrawal, another status), the completion window has passed, the feature is off, the order already has wallet postings (needs an administrator), or the member's balance is being updated by another order (retry)  
**Response 422** — The member's free balance does not cover the deposit (the message gives the figures)  
**Response 404** — Order not found

---

### Report Abnormal Payment

```
POST /api/member/orders/{id}/abnormal-payment
```

**Auth**: Bearer JWT required. **Withdrawals only.**

The payout could not be completed normally, or its outcome is unknown. The order goes to **`ManualReview`** for an
admin to decide — it is **not** failed or retried, because money may have left the member's account. The member
must not pay the order again.

**Request**
```json
{
  "reason": "TransactionStatusUncertain",
  "note": "Wallet app showed a timeout after I confirmed the transfer"
}
```

| Field | |
|---|---|
| `reason` | **required** — one of [`AbnormalPaymentReason`](#abnormalpaymentreason) |
| `note` | optional, at most 400 characters; **required when `reason` is `Other`** |

Idempotent: reporting again returns the order under review.

**Response 200** — Order, now `ManualReview` with `allowedActions: []`  
**Response 400** — Unknown `reason`, `note` too long, or `note` missing for `Other`  
**Response 409** — `ReportAbnormalPayment` is not in the order's `allowedActions` (e.g. a deposit, or an order already decided)  
**Response 403** — Order belongs to a different member  
**Response 404** — Order not found

---

### Upload Order Evidence

```
POST /api/member/orders/{id}/evidence
```

**Auth**: Bearer JWT required. `multipart/form-data`. Optional — a withdrawal can be confirmed without it.

| Part | |
|---|---|
| `kind` | `MemberPayoutProof` \| `AbnormalPaymentEvidence` |
| `file` | JPEG, PNG or WebP, at most 5 MB |

> The app does not upload order evidence yet; the endpoint is listed for completeness. The app **does** pick
> images now — `react-native-image-picker`, wrapped by `pickQrImage()` in `src/lib/qrImagePicker.ts` — for the QR
> code of a QR account (see [Add Payment Account](#add-payment-account)), which travels as base64 in the JSON body,
> not as multipart.

---

### Get Order Evidence

```
GET /api/member/orders/{id}/evidence/{evidenceId}
```

**Auth**: Bearer JWT required — the request must carry the `Authorization` header (a plain image URL will not load).

Returns the image bytes of one item of the order's `evidence[]` with its `contentType`. In React Native:

```tsx
<Image source={{ uri, headers: { Authorization: `Bearer ${accessToken}` } }} />
```

(The app builds this with `getOrderEvidenceImageSource(orderId, evidenceId)` in `src/network/apis/member`.)

**Response 404** — Unknown evidence, or the order belongs to a different member

---

### Cancel Order (legacy)

```
POST /api/member/orders/{id}/cancel
```

**Auth**: Bearer JWT required.

Only for legacy orders in `Assigned` / `Frozen`. **The app no longer calls it**: for merchant orders it returns 409
("This order cannot be cancelled. Reject it if you will not process it, or report an abnormal payment if the payout
could not be completed."). Use [Reject Order](#reject-order) or [Report Abnormal Payment](#report-abnormal-payment).

**Request**
```json
{
  "reason": "Customer did not send payment"
}
```

**Response 200** — Cancelled order  
**Response 409** — Order cannot be cancelled  
**Response 403** — Order belongs to a different member  
**Response 404** — Order not found

---

## Realtime Order Delivery

The platform assigns an order to a member and delivers it to that member's app. A **withdrawal** is assigned as soon
as the merchant creates it (or, when the customer still has to enter their account, once they have). A **deposit** is
assigned only when its customer has submitted the account they pay from on the checkout page — an order whose
customer opens the link and leaves is never given to a member. Every event is first stored in the member's **notification inbox** and then pushed
live over SignalR, so nothing is lost while the app is closed or offline — missed events are replayed
on the next connection.

### Who gets an order

A member is eligible when they are **online** (`isOnline`, set through `PATCH /api/member/availability`), have the
**switch for the order's type on** — **Collections** (`collectionsEnabled`) for a deposit, **Receive Withdrawals**
(`withdrawalsEnabled`) for a withdrawal — have
a wallet account for the order (below), the order currency matches theirs, the amount is within their pay limit
(deposits) / draw limit (withdrawals), they were given fewer orders in the last 60 seconds than the platform's
**Orders per member per minute** (Admin portal → Settings → Order Rules, default 5; deposits and withdrawals together —
how many orders they already hold does not matter), and — for
deposits — their **available wallet balance covers the amount** and one of their receiving accounts for the order
**has room for it under its [receive limits](#receive-limits)**. The account shown to the customer is picked at random
among the member's accounts with room, so an account that is full is passed over while another one still takes deposits.

**Fair distribution.** Orders are given to the eligible online members in rotation: the member who has waited longest
since their last order gets the next one, and members level on that are picked at random. How many orders a member
has open does not decide who is next — only whether they are still under the per-minute limit.

**Transfer routes — money only moves within one provider.**

| Order | Customer's payment method / wallet | Member account needed |
|---|---|---|
| Deposit | One of the six wallet methods: JazzCash Account Number, JazzCash Till ID, JazzCash QR, Easypaisa Account Number, Easypaisa Till ID, Easypaisa QR | An account **of that same type** (the same `walletType`) that is approved, **switched on** and not on hold (`canReceiveDeposits`). A QR deposit needs a QR account of that provider — its QR code is what the customer scans |
| Deposit | Bank Account — the customer pays by bank transfer from their JazzCash or Easypaisa wallet | A **Direct Bank Account** (`walletType: BankAccount`) that is approved, **switched on** and not on hold (`canReceiveDeposits`) |
| Withdrawal | JazzCash | A JazzCash account that is approved and not on hold (`canFundWithdrawals`; the receive-deposits switch does not matter) |
| Withdrawal | Easypaisa | An Easypaisa account with `canFundWithdrawals` |

A member with only JazzCash accounts is never given an Easypaisa order, and the other way round. A Bank Account
deposit is the one route that crosses providers — the money leaves the customer's JazzCash or Easypaisa wallet and
arrives in the member's bank account — and it is only ever given to a member with a Direct Bank Account.

Withdrawals the member does not pay out in time are reassigned to another member (the previous member
receives `OrderReassigned`, the new one `OrderAssigned`).

**Deposits and the customer checkout.** A deposit has no member while its customer has not started. On the checkout
page the customer first enters the wallet account number they pay from; only then is an eligible **online** member
assigned and that member's account number, Till ID, QR code or bank account shown to the customer. The order reaches the member
with `OrderAssigned`, in status `AwaitingCustomerPayment`, with the customer's account in `payerIdentifier`. If no
member is free, the checkout keeps looking for 10 seconds and the order then fails without ever reaching a member.
Once an account has been shown the order never moves — the customer may already have paid — and the member can
confirm or reject it even after going offline. The member confirms when the payment arrives from the customer's
account, or rejects it if the payment does not arrive. It never expires with the checkout link, and `expiresAt` is
`null`: the checkout link keeps working for the customer, and the order stays with the member until they decide or the
admin's auto-reject time (default 60 minutes after the order was created) rejects it.

**Going offline.** Only online members with Collections enabled are assigned new orders. Online / Collections
change **only** through `PATCH /api/member/availability` (or an admin) — closing the app, losing the network or
dropping the hub connection never switches a member offline; events sent meanwhile wait in the inbox. Going
offline or turning Collections off never takes orders away: you can still confirm or reject every order
assigned to you while offline. When you go offline with orders still open you receive `PendingOrdersReminder`.

### Order hub (SignalR)

```
wss://<host>/hubs/orders?access_token=<JWT>
```

Use WebSockets with `skipNegotiation: true` (works across API replicas without sticky sessions).

* **Connecting** replays up to 100 unacknowledged notifications (oldest first). It does **not** change the
  member's online status.
* **Disconnecting** does **not** mark the member offline — only `PATCH /api/member/availability` does.
* Call **`Heartbeat()`** every ~30 s — a connection without a heartbeat for 90 s is closed server-side
  (reconnect to keep receiving live events; the member's online status is unaffected).

| Direction | Method | Arguments |
|---|---|---|
| server → client | `OrderNotification` | `{ id, orderId, eventType, payload, createdAt }` |
| client → server | `AcknowledgeNotification` | `id: number` |
| client → server | `AcknowledgeNotifications` | `ids: number[]` |
| client → server | `Heartbeat` | — |

Acknowledge every notification you receive that has an inbox record (`id` > 0); unacknowledged records are
replayed on the next connection. A notification with **`id` 0** is live-only — it has no inbox record, so **do not
acknowledge it** (and do not de-duplicate by its id). `payload` is a JSON object **serialized as a string**
(camelCase, enums as strings).

**`eventType` values**

| Event | Sent when | `payload` |
|---|---|---|
| `OrderAssigned` | A new order (deposit or withdrawal) was assigned to you — also when one is reassigned *to* you. A deposit arrives ready to act on: `AwaitingCustomerPayment`, with the customer's account in `payerIdentifier` | full order payload (below) |
| `OrderSubmitted` | The deposit's payment was reported as sent: it is now `AwaitingMemberConfirmation`. The checkout page no longer sends this report, so do not wait for the event — a deposit is confirmed from `OrderAssigned` on | full order payload |
| `OrderExpired` | Your order expired, was auto-rejected (a deposit still open after the auto-reject time), or was escalated for manual review | `{ "orderId": "…" }` |
| `OrderReassigned` | The order was taken *away* from you and given to another member | `{ "orderId": "…" }` |
| `PendingOrdersReminder` | You went offline / turned Collections off (or your last device disconnected) with orders still open | `{ "pendingCount": 2, "orders": [ { "orderId", "orderReference", "orderType", "status", "amount", "currency", "expiresAt" } ] }` |
| `OrderClosedByAdmin` | An admin completed (and settled) or closed your order — it can no longer be confirmed or rejected | `{ "orderId", "orderReference", "orderType", "status", "amount", "currency", "commissionAmount", "commissionRate", "expectedCommission" }` — `status` is `Completed` (wallets settled) or a failure status (`Rejected`, `Cancelled`, `CancelledAuto`, `CancelledTimeout`, `Expired`); notifications sent before November 2026 may carry the legacy `Confirmed` |
| `PaymentAccountUpdated` | An admin approved, rejected, held, released, deactivated, reactivated or switched one of your wallet accounts, or you switched one yourself in any app. **Live only: `id` is 0 and `orderId` is the empty GUID** — nothing to acknowledge, nothing is replayed | account payload (below) |

**`PaymentAccountUpdated` payload**
```json
{
  "accountId": "282ac528-56ce-4d80-a82d-9bbbfc132d0c",
  "change": "Approved",
  "account": "JazzCash Till ID ending 6443",
  "effectiveStatus": "SwitchedOff",
  "canReceiveDeposits": false,
  "canFundWithdrawals": true,
  "message": null,
  "rejectionReason": null
}
```

`change` is `Approved`, `Rejected`, `Held`, `HoldReleased`, `Deactivated`, `Reactivated`, `SwitchedOn` or
`SwitchedOff` (the last two when an admin flips the switch, sent for each account the change touched), `CategoryChanged`
(staff confirmed or changed the account's [category](#account-category)), or
`SwitchedOnByMember` / `SwitchedOffByMember` when the member switched the account themselves, in any app. A member's
switch-on sends one event, for the account switched on; the accounts it switched off get none, so reload the whole list
on every `PaymentAccountUpdated`. Treat an unknown `change` as "the account was updated". `message`
is the fixed member-safe hold text while the account is on hold. On this event the app refreshes
`GET /api/member/payment-accounts` and shows a toast such as "Your JazzCash Till ID ending 6443 was approved"; it shows
no toast for `SwitchedOnByMember` / `SwitchedOffByMember`, which the member made themselves.

**Full order payload**
```json
{
  "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "orderReference": "ORD-20261007120000-ab12",
  "orderType": "Deposit",
  "status": "AwaitingCustomerPayment",
  "amount": 1000.0,
  "currency": "PKR",
  "commissionRate": 0.015,
  "expectedCommission": 15.0,
  "paymentAccountId": "…",
  "paymentAccountWalletType": "JazzCash",
  "paymentAccountNumber": "03001234567",
  "paymentAccountBankName": null,
  "customerSubmittedTxnRef": null,
  "payerIdentifier": "03009876543",
  "payerIdentifierKind": "PayerWalletNumber",
  "payerWalletProvider": "JazzCash",
  "customerAccountNumber": null,
  "customerWalletType": null,
  "assignedAt": "2026-10-07T12:00:40Z",
  "expiresAt": "2026-10-07T12:15:00Z",
  "paymentPageExpiresAt": "2026-10-07T12:15:00Z",
  "createdAt": "2026-10-07T12:00:00Z"
}
```

For withdrawals, `customerAccountNumber` / `customerWalletType` are the customer account to pay out to,
`expiresAt` is the payout deadline, and `paymentAccount*` are `null` (the member picks the source account when
confirming). `orderType` is always present, so a notification can be labelled Deposit / Withdrawal.

For a deposit, `paymentAccountWalletType` is the member's account type (one of the seven payment methods) and
`payerIdentifier` / `payerIdentifierKind` (`PayerWalletNumber`) carry the account the customer says they pay from —
`customerSubmittedTxnRef` stays `null`. `payerWalletProvider` (`JazzCash` | `Easypaisa`) is the provider of that
wallet, and `paymentAccountBankName` the bank of the member's account when it is a bank account (`null` for every
wallet account). The order does not expire once it is assigned: `expiresAt` is `null`, and `paymentPageExpiresAt`
only says until when the customer's link was valid for starting the checkout. The app does not put the payer identifier in
the toast for the event; it is read from the refetched order on Order Details.

### Get Pending Notifications & Open Orders

```
GET /api/member/orders/pending
```

**Auth**: Bearer JWT required. REST recovery path (e.g. on app start): unacknowledged notifications (latest 50)
plus **every open order assigned to you**, including deposits waiting for the customer's payment.

**Response 200**
```json
{
  "data": {
    "notifications": [
      { "id": 42, "orderId": "…", "eventType": "OrderAssigned", "payloadJson": "{…}", "createdAt": "…" }
    ],
    "activeOrders": [ /* Order objects, with allowedActions */ ]
  }
}
```

### Acknowledge Notifications

```
POST /api/member/orders/notifications/ack
```

**Auth**: Bearer JWT required. REST equivalent of the hub acknowledgement. Ids that are unknown, already
acknowledged or belong to another member are ignored.

**Request**
```json
{ "notificationIds": [42, 43] }
```

**Response 200**
```json
{ "data": { "acknowledged": 2 } }
```

**Response 400** — empty list or more than 200 ids

---

## Availability

### Update Availability

```
PATCH /api/member/availability
```

**Auth**: Bearer JWT required.

Set your online/offline status and your two order switches:

| Field | Switch | While on (and online) |
|---|---|---|
| `collectionsEnabled` | Collections | you are given new **deposit** orders |
| `withdrawalsEnabled` | Receive Withdrawals | you are given new **withdrawal** orders |

**One order type at a time.** The two switches are never both on. A request that would leave both on is refused
with `422` and changes nothing — turn the one that is on off first (or send it as `false` in the same request).
Both may be off: you are then given no new orders. Orders you already hold are not affected by either switch —
you can still confirm, reject or report them.

> **Note**: Turning either switch on requires at least one approved payment account.

**Turning Collections on asks for the receive limits.** Every account deposits are paid into (`canReceiveDeposits`)
must have its [receive limits](#receive-limits) set before Collections can be turned on. Send them in the same request
as `receiveLimits` (the same items as [Set Receive Limits](#set-receive-limits)); an account whose limits were set
before need not be sent again. Without them the request is refused with `422` and code `member.receiveLimitsRequired`,
and nothing changes. Members who already had Collections on when limits were introduced stay on.

The member app asks for the limits every time Collections is turned on, starting from what was saved last (a new
account: empty fields, period **Daily**), and sends them with the switch.

> **Collection App and other clients.** A client that turns Collections on but does not show the limits form must
> check `receiveLimitsRequired` on [Get My Profile](#get-my-profile) first, and handle `422` `member.receiveLimitsRequired`:
> tell the member to **open the C2C Members app → Account Management → Receive limits** (or turn Collections on there),
> set the order limit and amount limit of each receiving account, and then try again. Never send limits on the member's
> behalf.

**Request** — turn Collections on, with the receive limits of each receiving account
```json
{
  "isOnline": true,
  "collectionsEnabled": true,
  "receiveLimits": [
    { "paymentAccountId": "8c6b1c3a-...", "orderLimit": 20, "amountLimit": 50000, "period": "Daily" }
  ]
}
```

**Response 422** — a receiving account has no receive limits yet
```json
{ "error": "Set the order limit and amount limit of each of your receiving accounts before enabling collections (0 means no limit).", "code": "member.receiveLimitsRequired" }
```

**Request** — start receiving withdrawal orders
```json
{
  "isOnline": true,
  "withdrawalsEnabled": true
}
```

**Request** — go from deposits to withdrawals in one call
```json
{
  "isOnline": true,
  "collectionsEnabled": false,
  "withdrawalsEnabled": true
}
```

All fields are optional — send only the ones you want to change; a field left out stays as it is.

**Response 422** — the other switch is on
```json
{ "error": "Turn Collections off before turning Receive Withdrawals on. A member takes deposits or withdrawals, not both at the same time." }
```

**Response 200**
```json
{ "data": true }
```

**Response 422** — Cannot turn Collections or Receive Withdrawals on without an approved payment account

---

## Payment Accounts

A member registers accounts of **seven types**: six wallet types — a **provider** (JazzCash / Easypaisa) and what
identifies the account (**Account Number** / **Till ID** / **QR**) — and the **Direct Bank Account**. Each type is a
deposit payment method of its own, with its own `walletType`:

| Type | `provider` | `accountKind` | `walletType` |
|---|---|---|---|
| JazzCash Account Number | `JazzCash` | `AccountNumber` | `JazzCash` |
| JazzCash Till ID | `JazzCash` | `TillId` | `JazzCashTillID` (was `JazzCash`) |
| JazzCash QR | `JazzCash` | `Qr` | `JazzCashQR` |
| Easypaisa Account Number | `Easypaisa` | `AccountNumber` | `Easypaisa` |
| Easypaisa Till ID | `Easypaisa` | `TillId` | `EasypaisaTillID` |
| Easypaisa QR | `Easypaisa` | `Qr` | `EasypaisaQR` |
| Direct Bank Account | `Bank` | `AccountNumber` | `BankAccount` |

A **QR account** is registered by uploading the QR code image the member saved from their own JazzCash or Easypaisa
wallet app, together with the wallet number or Till ID that QR code belongs to. An admin approves it like any other
account, and customers of a QR deposit scan that image.

A **Direct Bank Account** is the member's own bank account. It is registered with the name of its bank (`bankName`),
its account number or IBAN (`accountNumber`) and its account title (`accountHolderName`). Customers of a Bank Account
deposit pay it by bank transfer from their JazzCash or Easypaisa wallet, and — unlike a wallet account, whose holder
name is never shown to a customer — they are shown its bank name, account title and account number. Approval, the
receive-deposits switch, an admin's hold and removal work exactly as for the other types: only a bank account that is
approved, switched on and not on hold receives Bank Account deposits.

Every new or amended account is `Pending` until an admin approves it. Approval does not switch the account on: it is
`SwitchedOff` until the member turns "receive deposits" on.

### The PaymentAccount object

```json
{
  "id": "460c3924-6c2d-4747-94c7-808c40f325d4",
  "memberId": "3fa85f64...",
  "memberName": "Ali Hassan",
  "walletType": "JazzCash",
  "provider": "JazzCash",
  "accountKind": "AccountNumber",
  "accountTypeLabel": "JazzCash Account Number",
  "accountNumber": "03001234567",
  "accountHolderName": "Ali Hassan",
  "bankName": null,
  "status": "Approved",
  "isActive": true,
  "effectiveStatus": "Active",
  "canReceiveDeposits": true,
  "canFundWithdrawals": true,
  "isOnHold": false,
  "holdMessage": null,
  "rejectionReason": null,
  "deactivationReason": null,
  "hasQrImage": false,
  "qrImageUploadedAt": null,
  "addedAt": "2026-01-15T09:00:00Z",
  "approvedByUserId": "...",
  "approvedByName": "Admin User",
  "approvedAt": "2026-01-16T10:00:00Z",
  "totalOrdersProcessed": 47,
  "lastOrderDate": "2026-06-06T18:30:00Z",
  "createdAt": "2026-01-15T09:00:00Z",
  "updatedAt": "2026-01-16T10:00:00Z",
  "orderLimit": 20,
  "amountLimit": 50000.00,
  "limitPeriod": "Daily",
  "limitsSetAt": "2026-11-10T09:00:00+05:00",
  "receiveUsage": {
    "ordersReceived": 12,
    "amountReceived": 30000.00,
    "ordersOpen": 2,
    "amountOpen": 5000.00,
    "ordersLeft": 6,
    "amountLeft": 15000.00,
    "isFull": false,
    "periodStartedAt": "2026-11-10T00:00:00+05:00",
    "resetsAt": "2026-11-11T00:00:00+05:00"
  }
}
```

| Field | Meaning |
|---|---|
| `provider` | `JazzCash` \| `Easypaisa` \| `Bank` (a Direct Bank Account) |
| `accountKind` | [`PaymentAccountKind`](#paymentaccountkind): `AccountNumber` \| `TillId` \| `Qr`. Never `null`. A bank account is an `AccountNumber` |
| `accountTypeLabel` | Display name, e.g. `"Easypaisa Till ID"`, `"JazzCash QR"`, `"Direct Bank Account"` |
| `walletType` | The payment channel the account is matched under — one per type, see the table above and [`WalletType`](#wallettype) |
| `accountNumber` | The account number or Till ID. For a QR account: the wallet number (`03XXXXXXXXX`) or Till ID the QR code belongs to. For a bank account: the bank account number or IBAN |
| `accountHolderName` | The account holder's name. For a bank account: the account title |
| `bankName` | Bank accounts: the bank the account is with, e.g. `"Meezan Bank"`. `null` for every wallet account |
| `hasQrImage` | QR accounts: whether a QR code image is stored (`false` for every other type). Fetch it from [Get Payment Account QR Image](#get-payment-account-qr-image) |
| `qrImageUploadedAt` | When the stored QR code was uploaded; `null` without one |
| `accountCategory` | The [category](#account-category) staff confirmed ([`AccountCategory`](#accountcategory)); the only one the platform uses. `null` until confirmed, and always `null` on types without categories |
| `declaredCategory` | The category the member declared when adding or updating the account; `null` when none. Staff confirm it, so it can differ from `accountCategory` |
| `accountCategoryLabel` | Display name of `accountCategory`, e.g. `"Easypaisa Business"` or `"Mashreq"`; `null` until confirmed |
| `status` | The approval state: [`PaymentAccountStatus`](#paymentaccountstatus) |
| `isActive` | The member's own receive-deposits switch (meaningful once `status` is `Approved`) |
| `effectiveStatus` | **Backend-computed** state to display: [`PaymentAccountEffectiveStatus`](#paymentaccounteffectivestatus) |
| `canReceiveDeposits` | Whether deposits can be assigned to it right now |
| `canFundWithdrawals` | Whether it can pay out withdrawals at all (approved, not on hold). Which withdrawals it can pay depends on the customer's provider — see [List Payout Source Accounts](#list-payout-source-accounts) |
| `isOnHold` / `holdMessage` | An admin placed the account on hold; `holdMessage` is the fixed member-safe text to show verbatim (`null` when not held). The admin's internal reason is never sent to the member app |
| `rejectionReason` / `deactivationReason` | The admin's reason, for the member to read |
| `orderLimit` / `amountLimit` / `limitPeriod` | The account's [receive limits](#receive-limits): at most `orderLimit` deposits and `amountLimit` of money per [`ReceiveLimitPeriod`](#receivelimitperiod). `0` = no limit |
| `limitsSetAt` | When the member last saved the limits; `null` until they have (switching the account or Collections on asks for them first) |
| `receiveUsage` | What counts against the limits now — see [Receive limits](#receive-limits). Filled by the account lists; `null` on a just-created account |

Clients show `effectiveStatus` and use `canReceiveDeposits` / `canFundWithdrawals` as given — they never work
eligibility out from `status` and `isActive`.

---

### List Registrable Account Types

```
GET /api/member/payment-account-types
```

**Auth**: Bearer JWT required.

The seven account types a member can register, in the order they are offered, with each identifier's label and
format hint, whether the type needs a QR code image, whether it needs the name of a bank and which
[account categories](#account-category) it has.

**Response 200**
```json
{
  "data": [
    {
      "provider": "JazzCash",
      "accountKind": "AccountNumber",
      "walletType": "JazzCash",
      "label": "JazzCash Account Number",
      "identifierLabel": "Account number",
      "identifierHint": "Enter the 11-digit mobile account number, for example 03001234567.",
      "requiresQrImage": false,
      "requiresBankName": false,
      "categories": [
        { "value": "Personal", "label": "Personal", "isSubWallet": false },
        { "value": "Business", "label": "Business", "isSubWallet": false }
      ],
      "automaticCategory": null
    },
    {
      "provider": "JazzCash",
      "accountKind": "TillId",
      "walletType": "JazzCashTillID",
      "label": "JazzCash Till ID",
      "identifierLabel": "Till ID",
      "identifierHint": "A Till ID is 4 to 12 digits, numbers only.",
      "requiresQrImage": false,
      "requiresBankName": false,
      "categories": [
        { "value": "Business", "label": "Business", "isSubWallet": false }
      ],
      "automaticCategory": "Business"
    },
    {
      "provider": "JazzCash",
      "accountKind": "Qr",
      "walletType": "JazzCashQR",
      "label": "JazzCash QR",
      "identifierLabel": "Wallet number or Till ID of the QR",
      "identifierHint": "Enter the wallet number (11 digits, for example 03001234567) or the Till ID (4 to 12 digits) the QR code belongs to.",
      "requiresQrImage": true,
      "requiresBankName": false,
      "categories": [
        { "value": "Personal", "label": "Personal", "isSubWallet": false },
        { "value": "Business", "label": "Business", "isSubWallet": false },
        { "value": "Mashreq", "label": "Mashreq", "isSubWallet": true },
        { "value": "Dost", "label": "Dost", "isSubWallet": true },
        { "value": "Aik", "label": "AIK", "isSubWallet": true }
      ],
      "automaticCategory": null
    },
    {
      "provider": "Easypaisa",
      "accountKind": "AccountNumber",
      "walletType": "Easypaisa",
      "label": "Easypaisa Account Number",
      "identifierLabel": "Account number",
      "identifierHint": "Enter the 11-digit mobile account number, for example 03001234567.",
      "requiresQrImage": false,
      "requiresBankName": false,
      "categories": [
        { "value": "Personal", "label": "Personal", "isSubWallet": false },
        { "value": "Business", "label": "Business", "isSubWallet": false }
      ],
      "automaticCategory": null
    },
    {
      "provider": "Easypaisa",
      "accountKind": "TillId",
      "walletType": "EasypaisaTillID",
      "label": "Easypaisa Till ID",
      "identifierLabel": "Till ID",
      "identifierHint": "A Till ID is 4 to 12 digits, numbers only.",
      "requiresQrImage": false,
      "requiresBankName": false,
      "categories": [
        { "value": "Business", "label": "Business", "isSubWallet": false }
      ],
      "automaticCategory": "Business"
    },
    {
      "provider": "Easypaisa",
      "accountKind": "Qr",
      "walletType": "EasypaisaQR",
      "label": "Easypaisa QR",
      "identifierLabel": "Wallet number or Till ID of the QR",
      "identifierHint": "Enter the wallet number (11 digits, for example 03001234567) or the Till ID (4 to 12 digits) the QR code belongs to.",
      "requiresQrImage": true,
      "requiresBankName": false,
      "categories": [
        { "value": "Personal", "label": "Personal", "isSubWallet": false },
        { "value": "Business", "label": "Business", "isSubWallet": false },
        { "value": "Mashreq", "label": "Mashreq", "isSubWallet": true },
        { "value": "Dost", "label": "Dost", "isSubWallet": true },
        { "value": "Aik", "label": "AIK", "isSubWallet": true }
      ],
      "automaticCategory": null
    },
    {
      "provider": "Bank",
      "accountKind": "AccountNumber",
      "walletType": "BankAccount",
      "label": "Direct Bank Account",
      "identifierLabel": "Account number",
      "identifierHint": "Enter the bank account number or IBAN: 8 to 34 letters and digits.",
      "requiresQrImage": false,
      "requiresBankName": true,
      "categories": null,
      "automaticCategory": null
    }
  ]
}
```

The app keeps a built-in copy of these seven (`FALLBACK_ACCOUNT_TYPES`) for when the call fails. When
`requiresQrImage` is `true` the add-account form shows the "Upload QR code" control and sends `qrImageBase64`. When
`requiresBankName` is `true` (the Direct Bank Account only) the form shows a "Bank name" field and sends `bankName`,
and labels the holder name "Account title".

| Field | |
|---|---|
| `categories` | The [account categories](#account-category) a member can declare on this type, in the order to show them: `{ value, label, isSubWallet }` with `value` an [`AccountCategory`](#accountcategory). `null` when the type has none (the Direct Bank Account). `isSubWallet` marks a bank wallet (Mashreq, Dost, AIK) rather than the provider's own account |
| `automaticCategory` | The category every account of this type has, so the app does not ask: `Business` for a Till ID. `null` when the member declares it |

---

### List My Payment Accounts

```
GET /api/member/payment-accounts
```

**Auth**: Bearer JWT required.

**Response 200** — `{ "data": [ PaymentAccount, … ] }`. Removed (archived) accounts are not returned.

---

### Add Payment Account

```
POST /api/member/payment-accounts
```

**Auth**: Bearer JWT required.

MemberId is derived from JWT — do not send it in the body.

**Request**
```json
{
  "provider": "Easypaisa",
  "accountType": "TillId",
  "accountNumber": "764310",
  "accountHolderName": "Ali Hassan",
  "orderLimit": 20,
  "amountLimit": 50000,
  "limitPeriod": "Daily"
}
```

**Request — QR account**
```json
{
  "provider": "JazzCash",
  "accountType": "Qr",
  "accountNumber": "03001234567",
  "accountHolderName": "Ali Hassan",
  "qrImageBase64": "iVBORw0KGgoAAAANSUhEUgAA…"
}
```

**Request — bank account (Direct Bank Account)**
```json
{
  "provider": "Bank",
  "accountType": "AccountNumber",
  "bankName": "Meezan Bank",
  "accountNumber": "02564827456375",
  "accountHolderName": "Ali Hassan"
}
```

| Field | |
|---|---|
| `provider` | `JazzCash` \| `Easypaisa` \| `Bank` |
| `accountType` | `AccountNumber` \| `TillId` \| `Qr`. A bank account (`provider: "Bank"`) is an `AccountNumber` |
| `accountNumber` | The identifier. **Account number**: 11 digits `03XXXXXXXXX` (`+92…` / `92…` forms and spaces/dashes are normalised). **Till ID**: 4–12 digits. **QR**: the wallet number (`03XXXXXXXXX`, normalised the same way) **or** the Till ID (4–12 digits) the QR code belongs to. **Bank account**: the bank account number or IBAN, 8–34 letters and digits (spaces/dashes are removed) |
| `accountHolderName` | Required, at most 200 characters. For a bank account: the account title |
| `bankName` | **Bank account only — required.** The name of the bank the account is with, e.g. `Meezan Bank`, at most 100 characters. Ignored for every other type |
| `orderLimit` / `amountLimit` / `limitPeriod` | The new account's [receive limits](#receive-limits) (`0` = no limit; period `Daily` when left out). The member app always asks for them. Left out (older apps), the account has no limits yet and asks for them before it is switched on. Ignored by [Update Payment Account](#update-payment-account) |
| `accountCategory` | Optional. The [category](#account-category) the member declares: an [`AccountCategory`](#accountcategory) valid for the type (see `categories` in [List Registrable Account Types](#list-registrable-account-types)). Staff confirm it. Omitted by older app versions, which is allowed. Send none for a type with `automaticCategory` or without categories |
| `qrImageBase64` | **`Qr` only — required when adding.** The QR code image as base64 (a `data:image/…;base64,` prefix is accepted; the app sends the bare base64). JPEG, PNG or WebP, at most 5 MB, at least 200×200 px. Sending it with any other `accountType` is a 400 |

(`walletType` alone is still accepted from older app versions.)

The image goes in the JSON body — no multipart. The app lets the member pick it from the photo library
(`pickQrImage()`), checks the type (from the file's own bytes), the 5 MB limit and the 200 px minimum before
uploading — with the API's own messages — and shows the API's message in the form when the API refuses it.

**Response 200** — Created account: `status: "Pending"`, `isActive: false`, `effectiveStatus: "PendingApproval"` (a QR account with `hasQrImage: true`)  
**Response 400** — The identifier does not match the type (the message is that type's `identifierHint`), an unknown type, a duplicate ("You already have an account with this type and number."), or the QR image is missing or unusable:
  - `Upload the QR code image from your wallet app.`
  - `The file must be a JPEG, PNG or WebP image.`
  - `The image is too large. The limit is 5 MB.`
  - `The image is too small to scan (100×100). Upload the QR code at least 200 pixels wide and high.`
  - `The image is too large (7000×7000). Upload one at most 6000 pixels wide and high.`
  - `The image could not be read. Save the QR code from your wallet app again and upload that file.`
  - `No QR code could be found in this picture. Upload the QR code saved from your wallet app as it is, without cropping or editing it.` (the picture opens but no QR code is found in it — most often a code cropped too tightly in the phone's gallery, through its corner squares)
  - `Only a QR account takes a QR code image.` (`qrImageBase64` sent with another `accountType`)

  A category that is not valid for the type is a 400 too, with a message such as `Mashreq is not a category of Easypaisa Account Number accounts.`

  A bank account without a usable `bankName` is a 400 too:
  - `Enter the name of the bank the account is with, for example Meezan Bank.` (`bankName` missing or blank)
  - `The bank name can be at most 100 characters.`

**Response 404** — Member not found

---

### Update Payment Account

```
PUT /api/member/payment-accounts/{id}
```

**Auth**: Bearer JWT required. Same body as [Add Payment Account](#add-payment-account).

Amends one of the member's own accounts. **Any change returns it to `Pending`** (switched off, approval
invalidated) until an admin approves the new details; sending the same details changes nothing. Changing the
`bankName` of a bank account is an amendment like any other.

For a QR account `qrImageBase64` is **optional**:

| `qrImageBase64` | Result |
|---|---|
| omitted | The stored QR code is kept. (The app omits it unless the member picked a new image.) |
| a different image | The QR code is replaced and the account returns to `Pending` for re-approval |
| the same image again | Nothing changes |

It is required when the account has no stored image (for example an account being changed into a QR account), and a
400 when the account's type is not `Qr`.

**Response 200** — Updated account  
**Response 400** — Same validation as adding  
**Response 409** — The account is on hold (the hold message), or it has orders in progress, or the member declares a different `accountCategory` than the one staff confirmed without changing the account's details: `Staff confirmed this account's category. Change the account details to declare another.`

**Category on update.** Declaring a category on an approved account that staff have not yet classified keeps the
approval (nothing else changes), and is accepted even while the account has orders in progress. Once staff confirmed a category, only a change of the account's details (type, number,
holder, bank name or QR code) lets the member declare another: that change returns the account to `Pending` like any
other amendment and clears both categories. The confirmed category is then reset to the type's automatic one: `Business`
for a Till ID; every other type has no automatic category, so it stays unset until staff confirm one. The new declaration is
stored.

---

### Account category

Each Easypaisa or JazzCash wallet account has a **category** that tells the platform what kind of account it is. The member
declares one when adding or updating an account (`accountCategory`), and staff confirm it. Only the confirmed category
(`accountCategory` on the account) is used when deposits are assigned; the declared one (`declaredCategory`) is the
member's claim. Staff confirm the category, or the platform confirms it from the account's QR code: a merchant QR makes the
account `Business`, the provider's own QR makes it `Personal`, and a Mashreq or AIK QR makes it that sub wallet (only when
the member's declaration and the Collection App reader do not point elsewhere).

| Type | Categories |
|---|---|
| JazzCash / Easypaisa account number | `Personal`, `Business` |
| JazzCash / Easypaisa Till ID | `Business` (automatic: the app does not ask) |
| JazzCash / Easypaisa QR | `Personal`, `Business`, `Mashreq`, `Dost`, `Aik` |
| Direct Bank Account | none |

While the platform requires a category, a member whose receiving accounts (those on types that have categories) have
none confirmed is not given new deposits. In that case the `reason` for not receiving is `ACCOUNT_CATEGORY_NOT_SET`,
which comes after `WALLET_OFF` among the reasons and before the Collection App build and liveness checks. The app should
ask the member to declare a category on the account and wait for staff to confirm it. When staff confirm or change a
category the app is told with `PaymentAccountUpdated` (`change`: `CategoryChanged`).

---

### Get Payment Account QR Image

```
GET /api/member/payment-accounts/{id}/qr-image
```

**Auth**: Bearer JWT required — the request must carry the `Authorization` header (a plain image URL will not load).

Returns the image bytes of a QR account's stored QR code with its content type, like
[Get Order Evidence](#get-order-evidence). Only for an account with `hasQrImage: true`.

```tsx
<Image source={{ uri, headers: { Authorization: `Bearer ${accessToken}` } }} />
```

(The app builds this with `getPaymentAccountQrImageSource(accountId, qrImageUploadedAt)` in
`src/network/apis/member` and shows it with the `AuthorizedImage` component — on the account card as "View QR" and in
the edit form. It appends `?v=<qrImageUploadedAt>` to the address, which the API ignores, so a replaced QR code is
not drawn from the device's image cache.)

**Response 404** — The account has no QR code, does not exist, or belongs to a different member

---

### Remove Payment Account

```
DELETE /api/member/payment-accounts/{id}
```

**Auth**: Bearer JWT required.

Archives the account: it disappears from the member's list and can no longer receive deposits or fund withdrawals.

**Response 200**  
**Response 409** — The account is on hold, or "This account has orders in progress. Remove it once they are finished."

---

### Switch Receive-Deposits On / Off

```
PUT /api/member/payment-accounts/{id}/toggle-status
```

**Auth**: Bearer JWT required.

**Request**
```json
{ "isActive": true }
```

The member's own switch. Switching off stops new deposits; the account can still fund withdrawals.

Only **one receiving account per member** may be switched on, across all wallet types. Switching an account on
switches the member's other non-archived accounts off in the same database transaction; switching one off never
switches another on. Simultaneous requests from different apps or devices (Member App, Collection App) and admins are
serialized per member. Admin switches and reactivation use the same rule; releasing a hold on an enabled approved
account also resolves any legacy conflict. Approval, payout balances and withdrawal eligibility of the other accounts
are unchanged: every approved account that is not on hold can still send withdrawal payments. Deposit instructions
already shown to customers stay valid and are audited when their account is switched off.

After a successful toggle, reload the **whole** account list (`GET /api/member/payment-accounts`); do not just update
the tapped switch locally. The change is also pushed to the member's connected apps as
`PaymentAccountUpdated` with `change` `SwitchedOnByMember` or `SwitchedOffByMember`
(one event, for the account the member switched), so a Collection App and the Member App stay in step. Before switching
an account on while another one is on, the Member App asks the member to confirm, naming the account that will be
switched off.

A member may still have more than one account switched on from before this rule. Reads never change that: the member
selects the account to keep, and switching on an account that is already on (`isActive: true`) switches the others
off. The Member App shows such a member a "Receive deposits only here" action on each receiving account.

**Response 200**  
**Response 400** — The account is not `Approved`  
**Response 409** — Switching **on** an account that is on hold (the hold message)  
**Response 422** — Switching **on** an account whose receive limits were never set: code `member.receiveLimitsRequired`. Set them with [Set Receive Limits](#set-receive-limits), then switch it on. (The app asks for them first, then switches the account on.)

---

### Receive limits

Each account deposits are paid into has two limits the member sets, counted per period:

| Limit | Meaning |
|---|---|
| `orderLimit` | The most deposits the account may receive in one period. `0` = no limit |
| `amountLimit` | The most money the account may receive in one period. `0` = no limit |
| `limitPeriod` | When the count starts again: `Daily` (from 00:00 PKT, the default), `Monthly` (from the 1st, 00:00 PKT) or `Never` (counts from when the member chose it, until they change it) |

**What counts** (`receiveUsage`): the deposits into the account **completed** in the current period
(`ordersReceived` / `amountReceived`) plus its **open** deposits (`ordersOpen` / `amountOpen`) — an open deposit holds its
room so two deposits in flight can never take the account over its limit. As with the member's balance, a deposit whose
customer has not reported paying once the unpaid-deposit hold has passed stops holding room (it counts again if it
completes). Withdrawals paid out of the account never count. `ordersLeft` / `amountLeft` are what is left (`null` for a
limit of `0`); `isFull` is `true` when the order limit is reached or nothing is left of the amount limit; `resetsAt` is
when the count starts again (`null` for `Never`).

**At assignment** a deposit is only given to an account with room for it: below its order limit, and the deposit's
amount fits in what is left of its amount limit. A member whose receiving accounts for the customer's method are all
full gets no deposit of that method; admins see the reason ("Account order limit reached" / "Account amount limit
reached") in the order's diagnosis. Money that already arrived is never refused — it just counts.

### Set Receive Limits

```
PUT /api/member/payment-accounts/receive-limits
```

**Auth**: Bearer JWT required.

Sets the receive limits of some of the member's own accounts. It never changes the account's approval and works while
the account has orders in progress — it only decides which **new** deposits it gets. Choosing another period starts
its count afresh; changing only the limits keeps what was counted. Every change is in the account's audit trail.

**Request**
```json
{
  "limits": [
    { "paymentAccountId": "8c6b1c3a-...", "orderLimit": 20, "amountLimit": 50000, "period": "Daily" },
    { "paymentAccountId": "460c3924-...", "orderLimit": 0, "amountLimit": 0, "period": "Monthly" }
  ]
}
```

| Field | Rules |
|---|---|
| `paymentAccountId` | One of the member's own accounts (not removed); each at most once; at most 50 |
| `orderLimit` | Whole number, `0`–`100000` (`0` = no limit) |
| `amountLimit` | `0`–`1000000000` (`0` = no limit) |
| `period` | [`ReceiveLimitPeriod`](#receivelimitperiod); `Daily` when left out |

**Response 200** — the member's accounts as they are afterwards, each with its `receiveUsage`  
**Response 400** — a limit out of range, or an account that is not the member's

---

## Recharge Requests

### List My Recharge Requests

```
GET /api/member/recharge-requests
```

**Auth**: Bearer JWT required.

**Query Parameters**

| Parameter  | Type | Default | Description    |
|------------|------|---------|----------------|
| `page`     | int  | 1       | Page number    |
| `pageSize` | int  | 20      | Items per page |

**Response 200**
```json
{
  "data": {
    "items": [
      {
        "id": "abc123...",
        "memberId": "3fa85f64...",
        "memberName": "Ali Hassan",
        "phoneNumber": "03001234567",
        "amount": 10000.00,
        "status": "Approved",
        "requestedAt": "2026-06-05T14:00:00Z",
        "reviewedAt": "2026-06-05T15:30:00Z",
        "transactionIdLast4": "4821",
        "platformAccountWalletType": "JazzCash",
        "platformAccountNumber": "03001112233",
        "platformAccountHolderName": "C2C Collections"
      }
    ],
    "totalCount": 8,
    "page": 1,
    "pageSize": 20,
    "totalPages": 1,
    "hasNextPage": false,
    "hasPreviousPage": false
  }
}
```

---

### Submit Recharge Request

```
POST /api/member/recharge-requests
```

**Auth**: Bearer JWT required.

**Request**
```json
{
  "amount": 10000.00,
  "platformRechargeAccountId": "9d4e1a2b-...",
  "transactionIdLast4": "4821",
  "sourceAccountDetails": "JazzCash 03001234567",
  "transactionId": "88214821",
  "screenshotProof": "base64encodedimage..."
}
```

- `platformRechargeAccountId` — **required**. The platform account you sent money to: one of the accounts [List My Platform Accounts](#list-my-platform-accounts) returns for you. Its wallet type, number and holder name are stored on the request at submission. An account that is not (or no longer) offered to you is refused with `400` "Select the platform account you sent the funds to."
- `transactionIdLast4` — **required**. Exactly the last 4 digits of the wallet transaction ID (TID); finance matches it against the platform account statement.
- `sourceAccountDetails` — **required**. The account you paid from.
- `transactionId`, `screenshotProof` — optional. If the full `transactionId` is sent it must end in `transactionIdLast4`.

**Response 200** — Created recharge request (status: `Pending`)  
**Response 400** — Validation error

---

## Withdrawal Requests

### List My Withdrawal Requests

```
GET /api/member/withdrawal-requests
```

**Auth**: Bearer JWT required.

**Query Parameters**

| Parameter  | Type | Default | Description    |
|------------|------|---------|----------------|
| `page`     | int  | 1       | Page number    |
| `pageSize` | int  | 20      | Items per page |

**Response 200**
```json
{
  "data": {
    "items": [
      {
        "id": "abc123...",
        "memberId": "3fa85f64...",
        "memberName": "Ali Hassan",
        "phoneNumber": "03001234567",
        "amount": 5000.00,
        "walletType": "JazzCash",
        "status": "Processed",
        "requestedAt": "2026-06-04T11:00:00Z",
        "processedAt": "2026-06-04T13:45:00Z"
      }
    ],
    "totalCount": 3,
    "page": 1,
    "pageSize": 20,
    "totalPages": 1,
    "hasNextPage": false,
    "hasPreviousPage": false
  }
}
```

---

### Submit Withdrawal Request

```
POST /api/member/withdrawal-requests
```

**Auth**: Bearer JWT required.

**Request**
```json
{
  "amount": 5000.00,
  "accountNumber": "03001234567",
  "walletType": "JazzCash"
}
```

**Response 200** — Created withdrawal request (status: `Pending`)  
**Response 400** — Insufficient balance or amount exceeds draw limit  
**Response 422** — Withdrawal requests are switched off (the default for now; see `withdrawalRequestsEnabled` on
[Get My Profile](#get-my-profile)). Nothing is created:

```json
{
  "error": "Withdrawal requests are not available right now. To withdraw your balance, use Payin/Collection: turn Collections on and receive customer payments in your own account.",
  "code": "withdrawalRequest.disabled"
}
```

It is a `422`, not a `403`: the app answers a `403` by refreshing its token and sending the request again. Requests
sent before the switch are still listed and reviewed.

---

## Platform Accounts

### List My Platform Accounts

```
GET /api/member/platform-accounts
```

**Auth**: Bearer JWT required (member).

The active platform accounts **you** may send a recharge to, in display order (`displayPriority`, then oldest
first). This is the list the Deposit screen shows and the one to pick `platformRechargeAccountId` from. Members may be
offered different accounts, so always load it for the signed-in member rather than caching one list for everyone, and
load it again when the screen opens: an account can be added, withdrawn or stop being offered to you at any time.

Same fields as [List Active Platform Accounts](#list-active-platform-accounts) below. Fields that describe the
account's own history (`totalRechargeCount`, `totalApprovedAmount`, `lastRechargeDate`) are always `0`/`null`, and who
created it is not returned (`createdByUserId` is all zeros, `createdByName` is `null`).

**Response 200** — same shape as below.  
**Response 401** — not signed in.  
**Response 404** — the signed-in account is not a member.

### List Active Platform Accounts

```
GET /api/platform-accounts/active
```

No authentication required. The recharge accounts offered to every member. The app uses
[List My Platform Accounts](#list-my-platform-accounts) instead, which can include more accounts for the signed-in
member; this public list stays for older app versions.

On the app's Deposit (recharge) screen every account — JazzCash, Easypaisa or bank — is shown as three separate
fields: **Bank Name** (`bankDisplayName`), **Account Number** (`accountNumber`) and **Account Title**
(`accountHolderName`). Each field has its own **Copy** button, which puts that value on the clipboard, to paste into
the wallet or banking app, and confirms with "Copied". Copying does not select the account; tapping the card does.

**Response 200**
```json
{
  "data": [
    {
      "id": "9d4e1a2b-...",
      "walletType": "JazzCash",
      "accountNumber": "03009998877",
      "accountHolderName": "C2C Platform",
      "bankName": null,
      "bankDisplayName": "JazzCash",
      "isActive": true
    },
    {
      "id": "5b7c3e9f-...",
      "walletType": "BankAccount",
      "accountNumber": "02564827456375",
      "accountHolderName": "Arsalan",
      "bankName": "Meezan",
      "bankDisplayName": "Meezan",
      "isActive": true
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `bankName` | The bank name as stored: always there for a `BankAccount`, optional (`null`) for a JazzCash or Easypaisa account |
| `bankDisplayName` | What to show as "Bank Name": `bankName` when one is stored, otherwise the wallet provider's name — `"JazzCash"` or `"Easypaisa"`. Never empty |

---

## Error Format

All error responses use this shape:

```json
{
  "error": "Human-readable error message.",
  "code": "optional.code"
}
```

`error` is written for the member and is what the app shows; `code` is optional.

| HTTP Status | Meaning                                        |
|-------------|------------------------------------------------|
| 400         | Validation error or business rule violation    |
| 401         | Missing or invalid Bearer token                |
| 403         | Authenticated but not authorized (wrong owner) |
| 404         | Resource not found                             |
| 409         | The action is not allowed in the current state (order already decided, account on hold or in use) |
| 422         | Unprocessable — precondition not met           |
| 500         | Internal server error                          |

---

## Pagination Format

All list endpoints return the same paginated envelope:

```json
{
  "data": {
    "items": [...],
    "totalCount": 42,
    "page": 1,
    "pageSize": 20,
    "totalPages": 3,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

---

## Enum Reference

### `OrderStatus`

| Value                        | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| `Awaiting`                   | Not assigned to a member yet (e.g. a withdrawal waiting for the customer's account details or for an eligible member, or a deposit whose checkout is looking for a member) |
| `Queued`                     | Merchant deposit whose customer has not yet submitted the account they pay from: it has no member (orders created before this release: assigned to you, waiting for the customer to open checkout; legacy orders: waiting for capacity) |
| `AwaitingCustomerPayment`    | Deposit assigned to you: the customer was shown your account. Confirm when the payment arrives from `payerIdentifier`, reject if it does not |
| `AwaitingMemberConfirmation` | The payment was reported as sent (the checkout page no longer does this; an administrator can set it): check that it arrived from `payerIdentifier`, then confirm or reject |
| `AwaitingMemberPayout`       | Withdrawal assigned to you — pay out to the customer account                |
| `Completed`                  | Confirmed by you (terminal)                                                 |
| `Rejected`                   | Rejected by you                                                             |
| `Expired`                    | The customer's checkout link expired before they started. An order assigned to you no longer expires; older orders may show it |
| `ManualReview`               | With an admin: escalated (e.g. not confirmed in time) or reported as an abnormal payment. Do not pay it again |
| `Assigned`                   | Legacy: assigned — awaiting confirmation                                    |
| `Frozen`                     | Legacy: freeze time passed — still awaiting confirmation                    |
| `Confirmed`                  | Legacy: completed under the old flow (terminal, same as `Completed`). No longer produced; older orders may show it |
| `Cancelled` / `CancelledAuto` / `CancelledTimeout` | Cancelled by member/admin, automatically, or timed out |

### `MemberOrderAction` (`allowedActions`)

| Value                   | Description |
|-------------------------|-------------|
| `Confirm`               | Deposit: the customer's payment arrived. Withdrawal: the member sent the payout |
| `Reject`                | The member declines the order (reason required) |
| `ReportAbnormalPayment` | Withdrawal only: the payout failed or its outcome is unknown — goes to admin review |
| `Cancel`                | Legacy orders only (`Assigned` / `Frozen`). Not offered by the app |

Completing a deposit the member rejected is not an `allowedActions` value: it is offered while the order has `completeRejectedUntil` ([Complete Rejected Deposit](#complete-rejected-deposit)).

### `AbnormalPaymentReason`

| Value                         | Shown in the app as |
|-------------------------------|---------------------|
| `CustomerAccountIncorrect`    | The customer's account number is incorrect |
| `PaymentCouldNotBeSent`       | The payment could not be sent |
| `DestinationWalletRestricted` | The customer's wallet cannot receive money |
| `ProviderUnavailable`         | The wallet provider is unavailable |
| `TransactionStatusUncertain`  | I paid, but I am not sure it went through |
| `Other`                       | Something else (`note` required) |

### `OrderEvidenceKind`

| Value                     | Uploaded by | Description |
|---------------------------|-------------|-------------|
| `CustomerPaymentProof`    | customer    | Deposit: the customer's proof of payment — a claim, not verification |
| `MemberPayoutProof`       | member      | Withdrawal: proof of the payout |
| `AbnormalPaymentEvidence` | member      | Withdrawal: evidence attached to an abnormal-payment report |

### `OrderType`

| Value        | Description                          |
|--------------|--------------------------------------|
| `Deposit`    | The customer pays into the member's receiving account |
| `Withdrawal` | The member sends money to the customer's wallet       |

### `WalletType`

The payment channel of an account or an order. Every registrable account type has its own.

| Value            | Description | Member account | Customer wallet of a withdrawal |
|------------------|-------------|----------------|---------------------------------|
| `JazzCash`       | JazzCash account number | JazzCash Account Number | yes |
| `Easypaisa`      | Easypaisa account number | Easypaisa Account Number | yes |
| `EasypaisaTillID` | Easypaisa Till ID (named `TillID` in earlier releases; that name is no longer sent or accepted) | Easypaisa Till ID | yes |
| `BankAccount`    | Bank account — a deposit on it is paid by bank transfer from the customer's JazzCash or Easypaisa wallet | Direct Bank Account | yes |
| `JazzCashTillID` | JazzCash Till ID — such an account's `walletType` used to be `JazzCash` | JazzCash Till ID | no — deposits only |
| `JazzCashQR`     | JazzCash QR | JazzCash QR | no — deposits only |
| `EasypaisaQR`    | Easypaisa QR | Easypaisa QR | no — deposits only |

The app's withdrawal-request form still offers `Easypaisa`, `JazzCash`, `EasypaisaTillID` and `BankAccount` only.

### `AccountCategory`

| Value | Description |
|---|---|
| `Personal` | The provider's own personal account |
| `Business` | The provider's own business account. Every Till ID is `Business` |
| `Mashreq` | A Mashreq sub wallet (QR accounts only) |
| `Dost` | A Dost sub wallet (QR accounts only) |
| `Aik` | An AIK sub wallet (QR accounts only); shown as "AIK" |

### `PaymentAccountKind`

What identifies a member's wallet account (`accountKind` on accounts and orders, `accountType` when adding one).

| Value           | The identifier (`accountNumber`) is | QR code image |
|-----------------|--------------------------------------|---------------|
| `AccountNumber` | An 11-digit mobile account number, `03XXXXXXXXX`. Direct Bank Account: the bank account number or IBAN, 8–34 letters and digits | no |
| `TillId`        | A Till ID, 4–12 digits | no |
| `Qr`            | The wallet number (`03XXXXXXXXX`) or Till ID (4–12 digits) the QR code belongs to | required (`qrImageBase64`) |

### `OrderProofKind`

`proofKind` on a deposit: what its customer gave so the member can find the payment. Every new deposit is
`PayerWalletNumber`; the other two only appear on orders created before this release.

| Value                 | Orders | Member's account | Submitted value | In the field |
|-----------------------|--------|------------------|-----------------|--------------|
| `PayerWalletNumber`   | Every new deposit | Any of the seven types | The customer's wallet account number — JazzCash for a JazzCash account, Easypaisa for an Easypaisa account, either of the two for a Direct Bank Account (`payerWalletProvider` says which) | `payerIdentifier` |
| `TransactionIdDigits` | Created before this release | Account Number / Till ID | Last digits of the transaction ID | `customerSubmittedTxnRef` |
| `PayerIbanLastFour`   | Created before this release | Easypaisa QR | The last 4 digits of the customer's Easypaisa IBAN | `payerIdentifier` |

### `Currency`

| Value | Description      |
|-------|------------------|
| `PKR` | Pakistani Rupee  |

### `RequestStatus` (Recharge & Withdrawal Requests)

| Value      | Description                        |
|------------|------------------------------------|
| `Pending`  | Awaiting finance team review       |
| `Approved` | Approved — balance credited        |
| `Declined` | Rejected by finance team           |
| `Processed`| Withdrawal processed and sent      |

### `PaymentAccountStatus`

| Value      | Description                                    |
|------------|------------------------------------------------|
| `Pending`  | Awaiting admin approval (new, or amended)      |
| `Approved` | Approved by an admin                           |
| `Rejected` | Rejected by admin (`rejectionReason`)          |
| `Inactive` | Deactivated by admin (`deactivationReason`)    |

### `PaymentAccountEffectiveStatus`

Backend-computed from `status`, `isActive`, the hold and archival. This is what the app shows.

| Value                | Shown in the app as | Receives deposits | Funds withdrawals |
|----------------------|---------------------|-------------------|-------------------|
| `Active`             | Active              | yes               | yes               |
| `SwitchedOff`        | Switched off        | no                | yes               |
| `OnHold`             | On Hold by Admin    | no                | no                |
| `PendingApproval`    | Pending approval    | no                | no                |
| `Rejected`           | Rejected            | no                | no                |
| `DeactivatedByAdmin` | Disabled by admin   | no                | no                |
| `Archived`           | Removed (not returned to the member app) | no | no           |

The two right-hand columns are for orientation only — read `canReceiveDeposits` / `canFundWithdrawals`.

### `ReceiveLimitPeriod`

| Value | The count of an account's [receive limits](#receive-limits) starts again |
|---|---|
| `Daily` | every day at 00:00 PKT (the default) |
| `Monthly` | on the 1st of every month at 00:00 PKT |
| `Never` | never: it counts from when the member chose this period until they change it |

### `UserStatus`

| Value      | Description          |
|------------|----------------------|
| `Active`   | Account is active    |
| `Inactive` | Account is suspended |
| `Locked`   | Account is locked    |
