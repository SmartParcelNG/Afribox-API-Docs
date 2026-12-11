---
id: kiosk-operations
title: Kiosk operating rules
sidebar_position: 4
---

# Kiosk operating rules

This page is for the locker application (the software running on the box), not for an
end user. It explains what the API records, what the locker must do, and what to do
after a timeout or network cut.

## The box

- `boxcode` format is **`BOX` + three digits**, for example `BOX006`.
- The box is configured once with `POST /kiosk/setup/` using its `boxcode`.
- Send `POST /kiosk/ping/` **every 5 minutes** with the `boxid`.
- The API marks a box offline after **15 minutes** without a ping. A 5-minute cadence leaves room for one lost ping.
- A box that has never pinged is not reliable for booking.

## Provisioning and box-bound keys

- A kiosk key is bound to one box. It can only act on that box; a request for another box returns
  `12`.
- Rotate a box-bound key through **Box provisioning** in the console: generate a one-time code
  (24-hour expiry, single use) and enter it on the kiosk with the box code. The old key stops
  immediately and the new key is returned once.
- Manual rotation of a box-bound key in **Applications** is disabled.
- `POST /kiosk/config/` returns the box's heartbeat, refresh, payment-channel, brand and camera
  settings. It requires the box-bound key and can return the camera password; do not log it. Keep
  `cameraenabled` false until the camera is installed and configured for that box.

## Application key scope

A locker should use an application key with **scope `kiosk`**. That scope is limited to the
locker surface: every `/kiosk/` operation plus the read and payment endpoints the locker needs.
Any other endpoint returns `98 Authentication Failed`.

| Allowed for a `kiosk` key | Purpose |
|---|---|
| `/kiosk/*` | setup, ping, drop, collect, appless reserve/verify, snapshots |
| `/core/boxes/info/` | box, lockers, service state |
| `/core/boxes/availability/` | free lockers by size |
| `/core/boxes/list/` | active boxes in the key's network only |
| `/core/fees/appless/` | walk-in fee schedule |
| `/pay/initialize/` | start the walk-in payment |
| `/pay/status/` | poll the payment |

Business, customer, admin and other core endpoints are not available to a `kiosk` key.
`/core/boxes/list/` is network-scoped: a Network 3 key sees only Network 3 boxes.

## Drop: `/kiosk/parcel/drop/`

The request carries `boxid` and the 4-character `unlockcode` (the drop code). Codes are
compared exactly and are **case-sensitive**.

Sequence:

1. Send the drop request.
2. The API returns `00` only after it has recorded the drop: parcel status 2,
   `DropDate`, drop code used, locker occupied.
3. After `00`, the locker may open the door.
4. If the door does not open, retry the **same** request with the same code.
   The API now returns `00` with `statusmessage = "Already dropped"`, `replayed = "True"`
   and the parcel payload returned by the first successful call. It does not create a
   second drop or resend notifications. **On this replayed `00`, open the door only if this
   parcel's door for the drop-off operation was not seen open and then closed.** Once the
   door has been seen open and closed, a repeated code must not reopen it. A walk-in
   reservation counts as the drop-off operation. Use a read timeout of at least
   **30 seconds** for drop and collect; 5 seconds is too short.
5. If the door still does not open, keep the parcel reserved for maintenance and
   raise an alert. Do not issue or accept a new drop code for that parcel.

**Expired reservations.** A parcel whose drop-off deadline (`DateExpires`) has passed
is refused even if the expiry sweep has not yet released the locker. The API returns
`07`; do not open the door. The scheduled sweep releases the locker within five minutes.

**Response fields.** The drop and collect replies return the parcel state **after** the
operation. Sender and recipient names, phone numbers and e-mail addresses, and the code
that was just used, are masked as `"****"`; the parcel reference, parcel IDs, locker
number, status and amount remain. The reservation reply keeps the real drop-off and
collection codes because the screen must show them.

**Replay window.** The replay answer is limited to a short window after the first
successful drop: **5 minutes on staging** (default **2**), configurable with
`KioskReplayWindowMinutes` in the console. Inside the window the same `boxid` + `unlockcode`
returns `00` with the parcel payload returned by the first successful call. After the window it returns
`07 NOT_FOUND`; the locker must not open the door. The window is measured from the
first success and is not extended by retries.

Door-open timeout and “door left open” handling are **locker responsibilities**. The
API has no door sensor. The locker must close the door after its configured timeout
and report the fault locally. The locker should only retry a code while its own
door-fault handling is still in progress; once the door has been seen open and
closed for that operation, a repeated code must not reopen it.

**Walk-in (appless) reservations.** `/kiosk/parcel/appless/reserve/` records the parcel as
already dropped (status 2). Open the compartment on the reservation `00`. The response returns
both `dropcode` and `collectcode`; `dropcode` is only the replay-window fallback if the door did
not open, and `collectcode` is the recipient's code. Do not log either code.

## Photo-confirmed drop — pilot only

This process is enabled only after AFRIBOX's written approval and the pilot
setup. It is not active by default.

- The PIN/drop call leaves the parcel **pending**; it does not yet complete the
  drop.
- Photo 1 marks the door opened and the code used; photo 2 completes the parcel
  (status 2, `DropDate`, notifications).
- If photo 2 has not arrived within **5 minutes**, the console pending view and
  an e-mail alert the network operator. Mike from AFRIBOX watches during the
  pilot.
- The operator checks the locker/photo and uses **Resolve pending** with a reason
  and audit trail. If photo 1 never arrived but the parcel is inside, the
  operator marks it dropped manually; if it is not inside, the operator cancels
  or returns it. The platform cannot see the door.
- The 5-minute **replay** window still applies; the pending state does not extend
  it. After the window a repeat returns `07`; open the door only under the replay
  rule above.
- Winnsen W11 covers whether the operator can read the locker log remotely.

## Parcel identifiers and door cycles

`parceldetailid` is unique: it is never given to two parcels and is never reused. Record
each door cycle against the `parceldetailid` **and** the operation (drop-off or collection).
On a replayed `00`, look only at cycles for the same operation; a walk-in reservation
counts as the drop-off operation.

**`replayed: "True"` is not a command to keep the door closed.** It only means the platform
has already recorded the request. The locker must still use its local door-cycle record for
the same `parceldetailid` and operation: if that operation's door was not seen open and then
closed, open it; if it was seen open and closed, do not reopen it.

## Collect: `/kiosk/parcel/collect/`

The request carries `boxid` and the 4-character collect code. Codes are compared exactly
and are **case-sensitive**.

1. Send the collect request.
2. `00` means the collection is recorded and the parcel is no longer in the locker.
3. Open the door after `00`.
4. A retry with the same code within the replay window returns `00` with
   `statusmessage = "Already collected"` and the existing parcel payload. **On this replayed
   `00`, open the door only if this parcel's door for the collection operation was not seen
   open and then closed.**
5. After the window, the same code returns `07 NOT_FOUND` and must not reopen the
   door.
6. If the door does not open, follow the same maintenance/retry rule as drop.

## Photo retention and deletion

Proof snapshots are kept for **180 days**. A daily retention task deletes the
database row and the stored image after that period. To request deletion of a
specific photo before 180 days, send the parcel reference and snapshot ID to
support; the platform deletes the row and file and records the request. There
is no self-service deletion.

## Snapshot upload: `/kiosk/parcel/snapshot/`

The locker uploads four proof photos per parcel: `dropoff` / `1`, `dropoff` / `2`,
`pickup` / `1`, `pickup` / `2`. `image` is a **raw base64 JPEG** (no `data:` URI
prefix), and the decoded image must be **2 MB or less**.

- Take the parcel identifiers (`parcelid`, `parceldetailid`,
  `parcelreferencenumber`) from the drop or collect response. `boxid` is the
  numeric id returned by `/kiosk/setup/`, not the `boxcode` (`BOX006`).
- Use a **read timeout of at least 30–60 seconds** for the snapshot call. The
  image upload is much larger than the other calls; a 5-second timeout will
  abort a request the server is still processing.
- On a timeout or network cut, **retry the same request**. The API is idempotent
  for the same `parceldetailid` + `snapshotevent` + `snapshotsequence`: the retry
  returns the existing snapshot, stores no duplicate and does not send the proof
  notification again.
- `imagedatetime` is server local time in `M/d/yyyy h:mm:ss AM/PM` format. Keep
  the box clock synchronised with NTP and make the time zone a setting. The
  server is currently UTC+1 and is moving to UTC+0.
- The API stores the image file and the snapshot metadata. The base64 image is
  redacted from the API-call log.
- Snapshot listing is **network-scoped**. `/parcel/snapshots/` returns `07 NOT_FOUND`
  for a parcel in another network; an empty `00` means the parcel is in your network
  but has no photos yet. `/business/parcels/snapshots/` follows the same rule.

Retry the upload when there is no answer, when `retryable` is `"True"`, or when
`statuscode` is `"99"`. Do not retry on `04`, `05`, `07` or `09` until the
request is corrected — **unless `retryable` is `"True"`**. For `BOX_OFFLINE`
(09, retryable `"True"`), retry at most once after 5 minutes, and never with a
new payment.

## Network cuts and offline behaviour

- Do **not** open the door before the API confirms a drop, a collect, or a walk-in
  reservation.
- If the API is unreachable, keep the request queued and retry with the **same code**.
- Do not invent a new code or a new parcel to get around a timeout.
- The API is idempotent for the same `boxid` + `unlockcode` only inside the replay
  window (**5 minutes in production and staging**; `KioskReplayWindowMinutes`). A retry
  after the window returns `07 NOT_FOUND`.
- If the locker cannot reach the API for an extended period, put itself in a safe
  state: no new drops, no collections, display a clear “offline” message.
- A box with `boxonline:"False"` (no ping for 15 minutes) is out of service for
  **online** bookings: customer/business holds and creations are refused with
  `09 BOX_OFFLINE` (`errorfield:"boxid"`, retryable `"True"`). Kiosk calls touch
  `DateLastPing` and are not refused because a ping was late. Drop, collect and
  retrieve remain allowed.

## What `00` means

`00` means the server recorded the action. It does **not** prove that the physical
door opened. Door state is local to the locker.

## Notifications

When notifications are enabled, drop/collect actions queue SMS, email and WhatsApp
messages. In a test network the server records the notification with
`Suppressed = 1` and does not deliver it.

## Logging

New platform API-call log entries are redacted. They keep the endpoint, time,
`statuscode`, `errorcode`, parcel reference/identifiers, door and result, but
never the application key, opening codes, payment credentials, names, phone
numbers or e-mail addresses. Entries written before this rule are unchanged.

On the locker, keep only the parcel reference, the compartment, the time and
the result of each operation. Never keep opening codes, names or phone numbers
in the local log. If a masked code is needed for support, keep only its first
character. The platform can trace the operation from the parcel reference.

## Error handling

| Case | What the locker should do |
|---|---|
| `00` | Proceed with the door action |
| `07` | Code not found for this box, or the replay window has expired: show “invalid or expired code” and do not open the door |
| `98` | Authentication failed: do not retry until configuration is fixed |
| `99` | Transient server error: retry the same request with backoff |
| timeout / no response | Retry the same request within the replay window; the action may already have been recorded |

## Responsibilities

| Area | Owner |
|---|---|
| Code validation and record of drop/collect | API |
| Snapshot storage, validation and idempotent replay | API |
| Camera capture, JPEG base64 encoding, upload timeout/retry | Locker |
| Door motor, door sensor, timeout, jam detection | Locker |
| Box ping cadence and offline display | Locker |
| Application key and API base URL | Locker configuration |
| Retry queue across network loss | Locker |
| Suppressing test notifications | API / console |
