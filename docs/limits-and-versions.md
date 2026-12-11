---
id: limits-and-versions
title: Limits, versions & changelog
sidebar_position: 4
---

# Limits, versions & changelog

## Versioning

- The API version is in the path: **`/v2`**, which we commit to for several years.
- The contract is versioned with **SemVer** (`2.MINOR.PATCH`); `info.version` is **bumped on
  every changelog entry below**, and each release is archived immutably at
  `…/openapi-<version>.json` while `…/openapi.json` is always the current one — diff two
  readings or pin one. **The authoritative version is the `info.version` of `…/openapi.json`**
  (currently **2.1.27**); the other `openapi-<version>.json` files are past releases, not
  alternatives, and any older number quoted in a guide is only an example.
- **Additive** changes (new endpoints, new optional fields) may ship at any time with **no
  notice**; ignore fields you do not know.
- **Breaking** changes (removing, renaming or retyping a field, or changing a meaning) are
  announced in the changelog below and flagged `deprecated` in the spec, and the **old name
  keeps working for at least 90 days** — both are served during the window where possible.
  Nothing is removed before the window ends.
- The spec is generated **on push** from the backend, so the contract cannot change between
  releases without a changelog entry.

## Limits

- **Per-key quota.** Each API key is limited to **600 requests / minute** (application and kiosk
  keys: **900**), counted in fixed 60-second windows. Exceeding it returns **HTTP 429** with
  `errorcode RATE_LIMITED` and `retryable: "True"`.
- Every response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`
  (UTC epoch seconds); a `429` also carries `Retry-After` (seconds).
- There is no other quota. Latency is variable; set generous timeouts and **retry creates with
  an `Idempotency-Key`** so a retry cannot duplicate a parcel or a debit (see
  [Idempotency](./authentication#idempotency)).
- List endpoints grow with usage. Use the optional `page`/`pagesize` (when available) and the
  `total` in the envelope.

## Observability

- There is no request-correlation field yet. If you need one, send an `X-Request-Id` header
  and quote it (with the UTC timestamp and the endpoint) in support requests.

## Changelog

Each entry is dated when the work shipped; the number in brackets is the contract version it produced (`info.version`), which is the authoritative version.

### 2026-11-20 — 20 November batch (contract remained 2.1.22)

- **Box online status follows the 15-minute ping rule.** API box responses compute `boxonline` from `DateLastPing`; a scheduled `JOB_BoxOnline_Check` keeps the stored flag and console alerts current. A box cannot remain `boxonline: "True"` after 15 minutes without a ping.
- **Drop and collect replies return the state after the operation.** The first drop no longer returns the pre-drop “New parcel request / Reserved” values; the reply shows “Dropped parcel in locker / Occupied”. Collection replies show the collected state. A repeat inside the replay window adds `"replayed": "True"`.
- **Drop and collect replies mask personal data and the used code.** Sender/recipient names, phone numbers and e-mail addresses, plus the used `dropcode`/`collectcode`, are returned as `"****"`; parcel reference/IDs, locker, status and amount remain. The reservation reply keeps the real codes for the screen.
- **Kiosk guide covers the remaining walk-in and retry rules.** Optional `sendername`/`recipientname`, the 30-second drop/collect read timeout, opening on a repeated `00`, retrying the same payment reference after a refused reservation, and opening the `boxlockernumber` from the reservation reply.
- The 20 November deployment was served while `info.version` still said **2.1.22**; the 2.1.23 contract was published on 23 November.

### 2026-12-11 (2.1.27)

- **Kiosk configuration endpoint.** `POST /kiosk/config/` returns the configuration for the box bound to the calling application key: box identity, heartbeat and configuration-refresh intervals, payment channels, brand name and per-box camera settings. The key must be **box-bound**; a network-scoped key returns `12`, and an invalid key returns `98`. Camera settings stay off (`cameraenabled: "False"`) until the camera is installed and configured for that box. The response can contain the camera password, so the kiosk must not log it.
- **Kiosk provisioning and key rotation.** `POST /kiosk/provision/` exchanges a one-time code for a new per-box application key. A Super Administrator generates the code in the console under **Box provisioning**; it expires after **24 hours** and can be used **once**. The endpoint rotates the box's active kiosk key, returns the new key **once**, and invalidates the previous key immediately. Store it on the device; it is never shown again. A wrong, expired or reused code returns `07`; a box without an active kiosk application returns `12`. Manual rotation of a box-bound key in the console is disabled; use provisioning.
- **Application keys are hashed at rest.** New and rotated application keys store a SHA-256 hash, a DPAPI ciphertext and a masked display value; the plaintext key is not stored. The console shows only the masked value after creation or rotation, and the full key is shown once. Active legacy keys keep their plaintext until rotated; deactivating a key clears it.

### 2026-12-02 (2.1.26)

- **`/track/` returns non-sensitive parcel context.** The public tracking response now includes the reference, locker name and city, size, request type, and the **48 h pickup deadline** (`pickupdeadline`, `pickupdeadlineiso`) for pickup parcels that are in the locker. Names, phone numbers, addresses, locker numbers and opening codes are still never returned.
- **`parceldetailid` is unique and is not reused.** The contract now states that the parcel detail identifier is never assigned to two parcels and is never reused. Door cycles must be recorded against the `parceldetailid` and the operation (drop-off or collection).
- **Replay scope is the operation in progress.** On a replayed drop or collect `00`, open the door only if this parcel's door **for the operation in progress (drop-off or collection)** was not seen open and then closed; once seen open and closed, do not reopen. A walk-in reservation counts as the drop-off operation. This narrows the 2.1.25 rule: a drop-off cycle is not used for a collection replay, and vice versa.

### 2026-11-26 (2.1.25)

- **Opening codes are byte-exact.** `unlockcode` must be exactly 4 characters as received, otherwise `05 INVALID_FIELD`. It is then compared byte-exactly, case-sensitively, with no trimming and no prefix/partial match; a code that does not match gets `07`. Generated codes use uppercase letters and digits; lowercase is not generated. The drop/collect, update, business drop/collect and code-uniqueness procs all use `VARBINARY` comparison. Regression result: API-level checks and the platform-log extract (`replayed`, code length, snapshot type and timing) passed on 2026-11-26; the `ErrorLog.txt` hygiene check is pending.
- **Collection replay and the door.** On a replayed collection `00`, open the door only if this parcel's door was not seen open and then closed; once seen open and closed, do not reopen. This is now in the collection response, the contract and the guide.
- **The production replay window is 5 minutes.** It is written in the contract, not only the guide; retries do not extend it.
- **`BOX_OFFLINE`.** A box with `boxonline:"False"` (no ping for 15 minutes) is out of service. Online customer/business bookings are refused with `09`, `errorcode:"BOX_OFFLINE"`, `errorfield:"boxid"`, `retryable:"True"`. Kiosk calls touch `DateLastPing` and are not refused because a ping was late. Drop, collect and retrieve remain allowed.
- **Missing e-mail on a hold.** `/customer/parcels/hold/` returns `04 MISSING_FIELD`, `errorfield:"email"`, `retryable:"False"` when there is no customer and no e-mail. With a `customerid`, the customer's e-mail is used. The contract marks `email` required only when `customerid` is absent.
- **API-call timing precision.** `SYS_APICalls.RequestDate`/`ResponseDate` use `datetime2(3)`. A response-flush timestamp is a follow-up.
- **Platform summary.** The session export and API-call report show `replayed` and the received code length, not the code.
- **Documentation.** P4–P6 corrections are applied; the French pages are updated, the changelog dates are split, and the kiosk guide no longer shows an `apikey` snapshot fetch.

### Change list (P7)

| Date | Version | Item | Status |
|---|---|---|---|
| 2026-11-25 | 2.1.24 | S3 case-sensitive code comparison | deployed |
| 2026-11-25 | 2.1.24 | P9a masked dropcode | deployed |
| 2026-11-25 | 2.1.24 | P9c retrieval fields | deployed |
| 2026-11-25 | 2.1.24 | P10 out-of-network snapshot `07` | deployed |
| 2026-11-26 | 2.1.25 | S3 byte-exact/no-trim and API regression | deployed |
| 2026-11-26 | 2.1.25 | S4 notification and response timing | deployed |
| 2026-11-26 | 2.1.25 | S5 collection door wording | deployed |
| 2026-11-26 | 2.1.25 | S6 summary `replayed` and code length | deployed |
| 2026-11-26 | 2.1.25 | P1 5-minute production window | deployed |
| 2026-11-26 | 2.1.25 | P4 documentation corrections | deployed |
| 2026-11-26 | 2.1.25 | P5 documentation corrections | deployed |
| 2026-11-26 | 2.1.25 | P6 documentation corrections | deployed |
| 2026-11-26 | 2.1.25 | P8 `BOX_OFFLINE` | deployed |
| 2026-11-26 | 2.1.25 | P11 hold e-mail rule | deployed |
| 2026-11-28 | next (console hotfix) | C1 staff-user creation | deployed |
| 2026-11-28 | next (console hotfix) | C2 console error log | deployed |
| 2026-11-28 | next (console hotfix) | C3 staff roles | deployed |
| 2026-12-02 | 2.1.26 | ParcelDetailID uniqueness | deployed |
| 2026-12-02 | 2.1.26 | S5 replay wording by operation | deployed |
| 2026-12-11 | 2.1.27 | Kiosk config endpoint | staging |
| 2026-12-11 | 2.1.27 | Kiosk provisioning and key rotation | staging |
| 2026-12-11 | 2.1.27 | Application key hash and masked display | staging |
| pending | next | P9b retrieval design and cost | design |
| pending | next | P1–P3 photo model | approved with conditions; conditions met; implementation next |
| after W4 | next | P2 collection extension | decision |

2.1.24 was published before P8 and the byte-exact S3 rule were ready; 2.1.25 is the version that contains them. Published versions are not backdated, and both remain archived.

2.1.27 was tested on staging; production rollout is pending. The 2.1.27 spec also carries the 2.1.26 `/track/` context fields, which were deployed with 2.1.26 but documented later.

### 2026-11-28 — Console hotfix (P7 C1–C3)

Committed on 26 November 2026 and deployed to staging on 28 November 2026.

- **C1 — Staff users can be created again.** Internal staff inserts sent an empty
  `BusinessRole` and were rejected by `CK_SYS_Users_BusinessRole`; the console now
  sends `NULL`. Editing a staff user no longer forces RoleID 1.
- **C2 — Console errors are logged and the browser gets a generic message.**
  `App_Logs\ErrorLog.txt` is created/used, logging never throws, and the detail
  (including server paths) stays in the log only. The user pages show the generic
  operation-failed message.
- **C3 — Staff roles are assignable.** The add/edit user pages have a role selector
  and a network selector for Network Admin; the user list shows all console staff.
  Only Super Administrators can assign roles; the last active Super Administrator
  and the signed-in account are protected.

### 2026-11-25 (2.1.24)

- **Opening codes are compared exactly and are case-sensitive.** Drop/collect lookups now use a case-sensitive collation; a variant with different case no longer matches. Any length other than 4 is still refused with `05` before lookup.
- **Retrieval replies mask the drop-off code and expose the retrieval state.** `/business/parcels/retrieve/` and `/business/parcels/info/` return `dropcode` as `"****"` and add `retrieverequested`, `retrievecompleted`, `retrievecompleteddate`. Only the `collectcode`/retrieval code is usable.
- **Snapshot listing is network-scoped.** `/parcel/snapshots/` returns `07 NOT_FOUND` for a parcel outside the key's network; an empty `00` means the parcel is in the network but has no photos yet.

### 2026-11-23 (2.1.23)

- **Signed photo links are shorter-lived.** API and console list links are regenerated on every call and expire after **1 hour**; proof links sent once by notification expire after **7 days**. This is the first deployment served as 2.1.23; it also carries the 20 November batch above.

### 2026-11-16 (2.1.22)

- **Kiosk replay window documented and set to 5 minutes on staging.** A used drop/collect code returns `00` with the original payload only inside `KioskReplayWindowMinutes` (default **2**, staging **5**); after the window it returns `07` and the locker must not open the door. Retries do not extend the window. Verified live on staging: an immediate repeat returned `00`, and the same code returned `07` after 5 minutes.
- **Walk-in reserve returns the real `dropcode`.** `/kiosk/parcel/appless/reserve/` records the parcel as dropped at reservation, so the response had masked `dropcode` as `"****"`. It now returns the generated 4-character code as a replay-window fallback for reopening the compartment if the first open failed; the API-call log still masks it. `collectcode` is unchanged and is the recipient's code. Verified live on staging, including the idempotent replay.
- **Walk-in parcels are marked paid and linked to their payment.** `/kiosk/parcel/appless/reserve/` now sets `ParcelPaid = 1` and links the claimed Paystack transaction to the parcel, so the console no longer shows funded walk-in parcels as unpaid. Affected test parcels were backfilled.
- **Notification BCC is opt-in.** The hard-coded BCC was removed. `NotificationBcc` in `web.config` is empty by default; account, password-reset and OTP emails never use BCC.
- **Dashboard UTF-8 encoding corrected.** The console now sends `requestEncoding`, `responseEncoding` and `fileEncoding` as UTF-8, and the invoice page declares the charset. This fixes the mojibake on the reported French pages.
- **Stale reservation expiry is scheduled and enforced.** A five-minute job runs `WS_API_SYS_StaleParcelReservations_Expire`; `/kiosk/parcel/drop/` now refuses a parcel whose reservation deadline has passed instead of accepting it before the sweep releases the locker.
- **Unpaid customer drop guard kept with the replay window.** The replay-window version of `/kiosk/parcel/drop/` now also refuses a customer parcel with `ParcelPaid = 0`, so the 2.1.19 protection is not lost when the window is enabled.
- **Kiosk collect logs no longer store opening codes.** The API call log for `/kiosk/parcel/collect/` now masks `unlockcode` and records only the envelope and parcel identifiers, matching `/kiosk/parcel/drop/`.
- **`Idempotency-Key` declared in the contract.** Every endpoint that accepts it now shows the header parameter and `08 IDEMPOTENCY_KEY_REUSED`. A replay with the same body returns the first response; a different body returns `08`; keys are kept for **7 days**. Bulk creation does **not** accept the header today.
- **Business parcel code visibility corrected in the docs.** `/business/parcels/info/` and `/info/all/` return real `dropcode`/`collectcode` only to a signed-in **staff session**; the public key gets `"****"` and the secret key is refused on those reads.
- **Applications page documented.** The Authentication page now describes creating, deactivating and rotating an application key in **Applications** instead of contacting an integration contact.

### 2026-11-09 (2.1.21)

- **Kiosk-scoped application keys now reach the whole locker surface.** Besides `/kiosk/*`, a `kiosk` key may call `/core/boxes/info/`, `/core/boxes/availability/`, `/core/boxes/list/`, `/core/fees/appless/`, `/pay/initialize/` and `/pay/status/`. Everything else still returns `98`. `/core/boxes/list/` is network-scoped, so a Network 3 key sees only Network 3 boxes.
- **Business API keys resolve the business's own network.** `/business/*` authentication previously read the network from a hard-coded Network 2 application, so a business on Network 3 (Manufacturer) received an empty network context and `/business/boxes/*` returned no boxes even when the box was assigned. The network now comes from `BUS_Businesses.NetworkID`; Network 2 behaviour is unchanged.
- **BOX006 stored capacity corrected to 10** to match its 10 physical compartments (free/in-use counts already came from the locker rows).

### 2026-11-07 (2.1.20)

- **`sessiontoken` removed from the `/core/boxes/info/` and `/core/boxes/availability/` request schemas.** These endpoints are authenticated by the application `apikey` only and take `apikey` + `boxid`; the field was a leftover and was never read. Session tokens are issued by `/customer/login/` (customer, 30 days) and `/business/login/` (business staff, 7 days) and are used only by the customer and business endpoints.

### 2026-11-07 (2.1.19)

- **Unpaid customer parcels cannot be dropped off.** `/kiosk/parcel/drop/` refuses a customer parcel with `ParcelPaid = 0`; business and appless parcels are unchanged.
- **`POST /customer/logout/` added.** It revokes the customer session token and always returns `00`, so it cannot be used to probe token validity. Customer sessions remain 30 days.
- **Business parcel codes are masked for the public key.** `/business/parcels/info/` and `/info/all/` return real drop/collect codes only for a signed-in staff session; the public key now gets `"****"`. The secret key is not accepted on these read endpoints (unchanged).

### 2026-11-07 (2.1.18)

- **Appless payments are no longer consumed by `/pay/verify/` or the Paystack webhook.** They remain available until `/kiosk/parcel/appless/reserve/` claims them, removing the first-reserve `PAYMENT_ALREADY_USED` failure after a fresh payment.
- **Console parser errors fixed** in the Business Admin dashboard, Courier dashboard, Box Owner dashboard, the four Logistics Analytics pages and Logistics Parcel Reports.
- **Business user details show the staff role** (Administrator / Operator).
- **Pro parcel detail shows the locker number.**

### 2026-11-06 (2.1.17)

- **Kiosk operating rules guide added.** It covers the drop/collect sequence, door behaviour, retries after a network cut, offline behaviour, the 10-minute ping / 15-minute offline rule and the `BOXnnn` format.
- **`/kiosk/parcel/drop/` and `/collect/` are idempotent on retry.** Repeating the same box + unlock code returns `00` with `Already dropped` / `Already collected` and does not create a second tracking entry or notification.
- **Console application management.** Super Administrators can now create applications, deactivate them and rotate keys from **Applications** without direct SQL.

### 2026-11-06 (2.1.16)

- **`/customer/support/` now stores the ticket** and returns `ticketid`; support email replies use the customer address as `Reply-To`. The console has a **Support tickets** page.
- **SMS wording is ASCII-safe**: no accents, `Numero` instead of `N°`, `support.afriboxlockers.com` instead of the `@` address, and “Code de depot”.
- **Legacy SmartParcel branding in request types is corrected to AfriBox.**
- **Console exports are real CSV files** with UTF-8 BOM and dates in Africa/Abidjan; Recent payments includes the Authorization Code column.
- **Wallet credit requires a 50,000 FCFA minimum and a bank-transfer or cash receipt reference.**
- **Business details no longer shows empty placeholder tabs.**

### 2026-11-06 (2.1.15)

- **`/pay/verify/` returns `expiresat` / `expiresatiso`** for a paid parcel, so the web app can show the exact 48-hour drop-off deadline on the payment-success screen.
- **Web-app history and amounts follow the page language**: timeline dates are 24-hour and localised, remaining English narrations are translated, and the Pro wallet/parcel pages format amounts consistently.
- **Pro parcel detail shows the description** (`parcelsubdescription` is now returned by `/business/parcels/info/` and `/info/all/`) and labels a new booking as **Reserved**.
- **Password reset UI now accepts the emailed 6-digit code** for both customer and Pro accounts; the backend already supported OTP. Reset-code emails now show the expiry time with its timezone.
- **Pro Team** shows each member's role (Administrator / Operator); roles remain managed by AfriBox in the console.

### 2026-11-06 (2.1.14)

- **Business refusals use `09` with a specific `errorcode`** instead of `99`: invalid size/box, box not assigned to the business, and no free locker (`LOCKER_NOT_AVAILABLE`).
- **Invalid customer login returns `98 AUTHENTICATION_FAILED`** (inactive account: `98 ACCOUNT_INACTIVE`) instead of `99`.
- **`/pay/verify/` on an unpaid reference returns `09 PAYMENT_NOT_SUCCESSFUL`**, with `errorcode`, `errorfield` and `retryable`. `/pay/status/` reports `pending` for an initialized/abandoned checkout instead of `abandoned`.
- **Idempotency-Key body mismatch returns `08 IDEMPOTENCY_KEY_REUSED`** instead of silently replaying the first response. The same body still replays the first response.
- **Snapshot required fields documented**: `boxid`, `parcelid`, `parceldetailid`, `parcelreferencenumber`, `snapshotevent`, `snapshotsequence` and `image` are required in addition to `apikey`.
- **Wallet-credit refusal corrected in the docs** to `09 CREDIT_ADMIN_ONLY`.
- **Notifications are attributed to the parcel in the current request**, not a value left in session by an earlier page. This prevents a notification from appearing under another parcel's history.
- **Business parcel cancellation now notifies the recipient**, matching customer cancellations.

### 2026-11-05 (2.1.13)

- **`/track/` — public parcel tracking.** Takes the parcel `reference` plus the last four digits of the recipient's phone (`phone4`) and returns the current status and its history. Names, phone numbers, addresses and opening codes are never returned; a wrong reference and a wrong phone both return `07`.
- **`/business/parcels/create/bulk/` — up to 100 parcels per call.** Each line is validated and created independently; the response carries one result per line. The wallet is debited only for parcels that were actually created.
- **`/business/forgotpassword/` and OTP reset for business staff.** A six-digit emailed code lets a Pro user reset a forgotten password; signed-in users can still change it with their current password.
- **Business staff roles (`admin` / `operator`).** All staff share the business wallet. Operators can create and view parcels; cancelling a refund moves money, so it requires the `admin` role (API keys keep their existing access). `/business/login/` and `/business/users/list/` return `businessrole`. A refused action returns `12 FORBIDDEN`.
- **Audit trail.** Parcel and wallet rows store the acting staff `userid` in `CreatedBy`; cancellations now record the acting user on the refund line too.

### 2026-11-03 (2.1.12)

- **`/pay/search/` masks sender/recipient contact details.** The payment-scoped search (unpaid appless parcels in the locker) now returns `"****"` for sender/recipient name, phone and email, the same as `/core/parcels/search/`.
- **Appless `/kiosk/parcel/appless/verify/` returns `09 BUSINESS_RULE`** for an invalid size/box, missing fees, or no free locker (previously `99`), matching `/kiosk/parcel/appless/reserve/`.
- **Box online/offline follows the 15-minute ping rule.** A box with no ping for more than 15 minutes is reported offline; the console box monitor refreshes this when opened.

### 2026-10-24 (2.1.11)

- **Business parcel reads return the opening codes to the owning business.** `/business/parcels/info/` and
  `/business/parcels/info/all/` now return the real `dropcode`/`collectcode` when the parcel belongs to the
  calling business; a request for another business's parcel returns `07` (not found). The list endpoints keep
  masking them as `"****"`.
- **`/business/parcels/create/` accepts `parceldescription`.** The description is now stored and returned by
  `/business/parcels/search/` (previously accepted but discarded).
- **Created parcels awaiting drop-off now expire after 48 hours** (was 72; configurable via
  `Parcel_Dropoff_Expiry_Hours`). The deadline is still returned as `expiresat`.
- **Prepaid business parcels are marked paid** once the reservation fee is taken from the wallet, so they no
  longer show as "Unpaid" after creation.

### 2026-10-23 (2.1.10)

- **`/kiosk/parcel/appless/reserve/` — documented required fields corrected.** The request body requires
  `apikey`, `boxid`, `sizeid`, `amount`, `boxlockernumber`, `senderphone`, `recipientphone` and
  `paymentreference`; `amount`, `boxlockernumber` and the two phone numbers were missing from the previous
  list. `senderemail` and `recipientemail` remain **optional** and must be valid email addresses when
  supplied. The field descriptions and the kiosk guide now say so.
- **Missing required fields are reported consistently.** A field omitted from the JSON body now returns
  `04 Missing Field` (some previously returned `05 Invalid Field` because the missing value was null rather
  than an empty string). No other behaviour changed.
- **Documentation synchronised with the deployed backend.** The business web-app session endpoints
  `POST /business/login/`, `/business/logout/` and `/business/resetpassword/` are now in the contract, the
  customer/business read schemas include `sessiontoken`, and `/customer/parcels/cancel/` includes
  `refundamount` in its response.

### 2026-10-01 (2.1.9)

- **Refunds for cancelled paid parcels.** A parcel paid through Paystack is now refunded **through
  Paystack** to the customer's original payment method when it is cancelled — the full amount, at
  most once per parcel. New `POST /pay/refund/` (admin key) returns `refundstatus`,
  `refundamount` and `refundreference`. The customer is notified by email and SMS when the refund
  is requested and again when Paystack confirms it.
- **`/customer/parcels/cancel/` also returns `refundstatus` and `refundreference`.**
- **Customer reads accept `customerid` again** when no `sessiontoken` is sent (the transition
  promised in *Authentication*); a supplied token still takes precedence.

### 2026-09-30 (2.1.8)


- **Customer payment fixed and the hold response completed.** `/customer/parcels/hold/` failed to
  compile and returned `99 "Request failed"` before reaching Paystack; it is fixed and verified end
  to end (mobile money → `verify` → paid parcel). The hold response now carries the standard
  envelope fields **`errorcode`**, **`errorfield`** and **`retryable`**.
- **`Envoyer un colis` (type 1) is no longer blocked by an unset service-fee schedule.** When
  `ServiceFee` is `0`, the standard per-size amount applies to `/customer/parcels/hold/`,
  `/customer/parcels/new/` and `/core/fees/compute/` — the preview equals the debit.

### 2026-09-25 (2.0.0 → 2.1.7)

#### 2.1.7


- **Saved cards documented:** adding a card (`/customer/cards/add/`) is a **1-XOF card
  verification** that tokenises it (`metadata.purpose="AddCard"`) — it does **not** debit. A
  customer may keep **3** cards; the Paystack `token` is **never returned** (card responses
  carry only `first6digits`, `last4digits`, `type`, `expiry`, `isdefault`). See *Authentication*
  → **Saved cards**.

#### 2.1.6


- **`dispatch` clarified:** it exists in the backend but is **not part of this contract yet** —
  dispatch delivery is being onboarded by Afribox later, and the API starts with
  **drop-off/pick-up** to reduce scope on launch. The introduction no longer lists it as a
  domain and now says so explicitly.

#### 2.1.5


- **Payment `metadata` and `flowtype` documented.** `flowtype` is a **top-level** field of
  `/pay/initialize/` (mirrored to `metadata.flow`); the appless locker flow's context keys are
  `boxid`, `sizeid`, `boxlockernumber` (**optional**). A new *Payment metadata and `flowtype`*
  section in *Reference lists* lists every server-acted `metadata` key (`parcelreference`,
  `fulfil`, `holdtoken`, `returnurl`, `narration`).

#### 2.1.4


- **Type-6 parcels now have a single upfront charge.** The reservation fee debited at
  `/business/parcels/create/` is the **only** charge; the collect-time duration fee
  (`FEE_BusinessFees` free/lump/hourly, narrated "Parcel … stayed in locker for …") has been
  removed from `/kiosk/parcel/collect/` (`SQL/AfriboxFixParcelCollectFee.sql`). Collection still
  sets the parcel to status 4 and frees the locker, but no longer debits the wallet. Types 2/3
  (and the rest) are unchanged — they charge when the customer first pays.

#### 2.1.3


- **`/business/parcels/retrieve/` documented and fixed:** it is a **retrieval request** (secret
  key) — it does not change the parcel status, does **not** release the locker and does **not**
  refund the fee, and it is **one-way**. It now **returns the parcel** (same contract as
  `/business/parcels/info/`, including the real `collectcode`), and a non-retrievable parcel is
  refused with `09 PARCEL_NOT_RETRIEVABLE`. Completion (status 4, `RetrieveCompleted=1`, locker
  released) happens at the kiosk with the parcel's `collectcode`.

#### 2.1.2


- **Authentication docs clarified:** the page now lists **all four** dual-auth endpoints
  (`/pay/initialize/`, `/pay/verify/`, `/pay/status/`, `/customer/parcels/hold/`), states that
  `business` reads use the **public** key and writes the **secret** key, notes that
  `/business/boxes/info/` is **business-scoped**, and records the hard-coded application
  context in the business auth procedures as a known leftover.

#### 2.1.1


- **Transport edges:** an unknown path now returns the JSON envelope with **HTTP 404** instead
  of an HTML page, and a `GET` on an unknown path is a `404` (only an existing `POST` route
  answers `405`). The Paystack webhook returns the envelope on an invalid signature.
  Confirmed live: JSON `Content-Type`, `Strict-Transport-Security`, CORS, **port 80 → 301
  HTTPS**, no browser `User-Agent` required, and `X-RateLimit-*` on every response.

#### 2.1.0


- **Per-key quota and rate-limit headers.** Each API key is limited to **600 requests/minute**
  (application/kiosk keys: **900**), in fixed 60-second windows; exceeding it returns **HTTP
  429** with `errorcode RATE_LIMITED`. Every response now carries `X-RateLimit-Limit`,
  `X-RateLimit-Remaining` and `X-RateLimit-Reset`, and a `429` also carries `Retry-After`.
- **Versioning policy published:** SemVer (`2.MINOR.PATCH`) bumped per release with immutable
  archived specs (`openapi-<version>.json`); additive changes ship without notice, breaking
  changes get a `deprecated` flag and a **90-day** dual-serve window. The spec is generated on
  push only.

#### Before SemVer (contract 2.0.0)

##### Customer password reset


- **Customer password reset is now a one-time emailed code.** `/customer/forgotpassword/` emails a
  **6-digit code** (10-minute expiry, max 5 attempts) and always answers `00` — the old
  `99 "Email not found"` is gone (no account-existence disclosure). The old behaviour of emailing
  a new **plaintext password** is removed.
- **Breaking:** `/customer/resetpassword/` now takes `{email, otp, newpassword}` — `oldpassword`
  was **removed**; use `/customer/changepassword/` to change a known password while signed in.
- `/customer/otp/verify/` remains **signup activation** (no token) — sign in via
  `/customer/login/` for a `sessiontoken`. The same reset flow applies to the dispatch endpoints.

##### Snapshots and public-key hardening


- **Kiosk snapshot identity:** on `/kiosk/parcel/snapshot/`, `parceldetailid` is
  **authoritative** — the server now verifies `parcelid`, `parcelreferencenumber`, `boxid` and
  `boxlockernumber` agree with it (`09 PARCEL_IDENTIFIERS_MISMATCH` on conflict, `07` if the
  parcel is unknown), and a retry of the same `(parceldetailid, snapshotevent,
  snapshotsequence)` is **idempotent** (a unique key prevents duplicate rows).

- **Snapshot images are signed-link only.** `/parcel/snapshot/image/` now accepts only the
  HMAC-signed, expiring link (`?snapshotid=…&expires=…&sig=…`, TTL reduced to **30 days**); the
  `apikey`/POST fetch was removed so an application key cannot enumerate proofs by id, and the
  now-unused `SnapshotFetch` schema was dropped. Errors are returned as `application/json`.
- **Added `/business/parcels/snapshots/`** — a business lists its **own** parcels' snapshots
  with its **public key** (ownership-checked), receiving the same signed `snapshoturl`s.
- The snapshot signature secret was **rotated**.
- **Business public key hardening:** the locker opening codes (`dropcode`/`collectcode`) are
  now masked as `"****"` on `/business/parcels/info/` and `/business/parcels/info/all/` too
  (they were already masked on the five list endpoints). Real codes are returned only under
  the **secret key**. The public key remains server-side only.
- **`/core/parcels/search/`** (application key) no longer returns recipient/sender contact
  details — they are masked; only tracking fields are returned.
- **Customer reads now require `sessiontoken`:** `/customer/parcels/*` (and related reads) no
  longer accept a bare `customerid`; an absent/invalid token returns `98 Authentication Failed`.
  This closes the "anyone with a (non-secret) customer id can read codes/OTP/PII" hole.
- **`x-readonly` corrections:** `/business/pendingdropoffs/` and `/parcel/snapshots/` are
  **read** (they are lists) and `/kiosk/ping/` is **write** (it records the ping). They now sort
  into the correct sidebar, and the interactive console is enabled only where it is safe.
- **`boxes` / `fees` shape variance documented** as stable and intentional: `boxes` is an array
  on the box lists but a string count on `/business/dashboard/`; `fees` is an object on
  `/core/fees/compute/`, an array on the other `/core/fees/*` endpoints, and a string on
  `/core/sizes/fees/` and `/pay/verify/`. No rename.

##### Empty vs. error, and the envelope


- **Empty vs. error:** every **list** endpoint now returns `00` with an empty array (`[]`) when
  the request is valid and the result is empty; **detail** endpoints return `07` (not found)
  for a missing resource. `99` is reserved for an unexpected failure.
- **New status-code meanings** for `05`–`11` (see *Responses & errors*): `04` missing field,
  `05` invalid value, `06` not an allowed value, `07` not found, `08` conflict, `09`
  business-rule refusal, `10` insufficient balance, `11` reserved.
- **Every response now carries `errorcode`, `errorfield` and `retryable`** — a stable,
  language-invariant identifier, the offending field, and whether a retry may help.
- Business-rule refusals are no longer `99`: `Payment already used` → `09` +
  `errorcode PAYMENT_ALREADY_USED`; no locker available → `09 LOCKER_NOT_AVAILABLE`;
  insufficient balance → `10 INSUFFICIENT_BALANCE`; business credit → `09 CREDIT_ADMIN_ONLY`.
- Wallet write validation normalized (`04` missing, `05`/`06` invalid).

##### NIPOST removed


- **NIPOST removed** (request type 5 and its legacy procedures/tables/views); it does not
  operate in Côte d'Ivoire.
- `/customer/parcels/new/` now accepts only `requesttypeid` **1, 2 or 3** (others are refused).
- `/business/parcels/create/` is documented as fixed to request type **6**.
- `/business/draft/parceltypes/` and `/business/draft/deliveryareas/` are **deprecated**;
  use `/core/requesttypes/list/` and `/core/deliveryareas/list/`.
- Request-type labels are served trimmed (no embedded CRLF).

##### Wallet writes, fees and reservation expiry


- Wallet writes: `createdby` is now **optional** (numeric `SYS_Users.UserID`; defaults to the
  business's primary user); `wallettransactiontypeid` and `walletfundmodeid` are validated
  with clear field errors; **Credit is admin-only** on `/business/wallettransaction/new/`.
- Added `/business/users/list/` (business staff users, for `createdby` discovery).
- `/parcel/snapshots/` is now ordered by `DateCreated` then `SnapshotSequence` (sequence 1
  before 2 within an event); `snapshotevent`/`snapshotsequence` documented on the reference
  lists page.
- Reservation (appless) fee schedule published by size, effective **23 September 2026**:
  Petit 500, Moyen 750, Grand 1250, XGrand 2000 (supersedes the 250/600/1000 schedule).
  Request types **4 and 6** both return it; `/core/fees/compute/` and `/core/sizes/fees/`
  no longer error on type 4.
- `/business/parcels/create/` insufficient-balance refusal now carries
  `errorcode: "INSUFFICIENT_BALANCE"`.
- Created parcels awaiting drop-off now expire after **72 h** (configurable); the deadline is
  returned as `expiresat` on `/business/parcels/create/` and `/customer/parcels/new/`. An
  expiry sweep moves them to parcel status **8 (Reservation expired)**, releases the locker
  and forfeits the fee; cancellation before the deadline still refunds.

##### Closed vocabularies published


- Parcel status vocabulary now includes **7 — Dispatch collected parcel from locker**;
  `parcelstatus` on parcel responses is never empty (falls back to `"Status <id>"`).
- Added `/core/lockerstatuses/list/` (1 Vacant, 2 Reserved, 3 Occupied).
- `transactionstatus` documented as a closed vocabulary (`initialized` + Paystack's 8 statuses)
  with terminal/non-terminal values and polling guidance.
- `transactions[].type` declared as `Credit`/`Debit` (complete set).
- New **Reference lists** page enumerating every closed vocabulary.

### 2026-09-24


- Added `Idempotency-Key` support to creating endpoints.
- `POST /customer/login/` now returns a revocable `sessiontoken`; customer read endpoints
  accept it in place of `customerid`.
- Empty results now return `00` with `[]` (not `99`/`null`) on parcel, transaction and card
  lists.
- Optional `page`/`pagesize`/`total` added to parcel and transaction lists.
- Added `/core/parcelstatuses/list/`, `/core/wallettransactiontypes/list/`,
  `/core/walletfundmodes/list/`, `/core/billingtypes/list/`, `/business/parcels/search/`,
  `/customer/parcels/cancel/`.
- `boxid` returned on parcel responses; `lockers[]` and box date/network/online added to
  `/core/boxes/info/`; `lockersizes` (lower-case) added alongside `lockerSizes`.
- Business writes (`cancel`, `retrieve`, `wallettransaction/new`) now require the secret key;
  `/admin/*` requires a dedicated admin key.
