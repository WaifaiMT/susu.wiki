# Idempotency: nothing counted twice

Mobile Money is **asynchronous and unreliable in the boring ways**: a member approves a prompt on their phone, and the confirmation arrives later, as a webhook. Webhooks get retried (so they arrive twice), arrive before the provider's own reply, or never arrive. Members double-click. Networks time out after the money has moved.

The rule: **any operation can be repeated, and repeating it changes nothing.** Here is every place a duplicate could happen, and what stops it.

## Paying in

```mermaid
sequenceDiagram
    actor M as Member
    participant S as Susu
    participant DB as PostgreSQL
    participant P as Provider
    M->>S: Pay GH₵ 50 from 024…
    S->>DB: contribution = pending, reference = UUID (COMMIT)
    S->>P: collect()
    P-->>M: prompt on phone
    M->>P: approves
    P->>S: webhook (maybe twice, maybe before collect() returns)
    S->>S: check signature
    S->>P: verify(reference)
    S->>DB: one transaction: record event once, mark paid, post ledger, fill round
    S-->>P: 200
```

| Duplicate | What stops it |
|---|---|
| The same webhook delivered twice | `webhook_events` has `UNIQUE (provider, event_key)`, with the key `payment:<reference>:<status>`. The event is recorded **in the same transaction** that settles it, so if settling fails, the event isn't recorded either and the provider's retry gets another go |
| The webhook and a "Check status" click at once | The contribution row is locked (`FOR UPDATE`) and its status checked: a paid contribution is never settled again |
| Settling the same contribution twice by any path | The ledger allows one posting per source: `UNIQUE (kind, source_id)` |
| The webhook arrives **before** `collect()` returns | The contribution is **committed before the provider is called**, so the webhook always finds it. When `collect()` then returns "pending", Susu only updates a row that's *still* waiting, so "pending" can't overwrite "paid" |
| Paying from two tabs | `contributions_one_waiting_key`: only one attempt per member per round can be waiting. The second tab gets "You already have a payment waiting" |
| Paying the same round twice anyway (e.g. MoMo prompt approved after the treasurer recorded cash) | `contributions_one_success_key` allows one success per member per round. The second payment is booked as **duplicate**: the money is real, so it goes to `refunds_due` and is refunded |
| The last two members pay at the same moment | The round row is locked while payments are counted, so one of them sees "everyone has paid" and marks the round full. Without the lock, both could count 4 of 5 and the round would never fill |

**For MTN**, the reference matters even more: MTN uses its own request id. Susu's references are UUID v4s, and [pesewa](https://github.com/WaifaiMT/pesewa) sends them as MTN's `X-Reference-Id`, so the id is known **before** the request goes out. (Originally pesewa generated MTN's id inside `collect()`, so an early callback couldn't be matched. See [[What Broke]].)

## Paying out

Sending money is where a duplicate actually costs someone.

| Duplicate | What stops it |
|---|---|
| The collector double-clicks "Send" | A partial unique index allows **one pending-or-succeeded payout per round**. Before that, an explicit check gives a clear "already on its way" message |
| A retry after a timeout | The payout row and its **UUID reference** are committed before the provider is called, and every retry reuses that reference. Paystack and MTN refuse a reference they've seen (`duplicate_reference`), so a retry can't send the money again |
| The provider timed out **but the money went** | A timeout or a 5xx never marks the payout failed. It stays **pending**, which blocks any new payout for the round, until "Check status" or [[Reconciliation]] asks the provider what really happened |
| Two payouts spending the same balance | Payouts in a group are serialised with an advisory lock, and a MoMo payout can't exceed the provider balance minus payouts already in flight |
| Marking a round paid out without the money going | The database won't set `paid_out` unless a **succeeded payout** for that round is on record |
| The payout webhook arriving twice | Same `webhook_events` key (`payout:<reference>:<status>`) and one ledger posting per payout |

A payout is only marked **failed** when the provider says so, or refused the request outright (a 4xx, a bad number). Then it's safe to retry with a new reference.

## What "exactly once" really means here

Webhooks are delivered **at least once**. Susu turns that into **effectively once** by making every step safe to repeat: dedupe on the event, lock and check the row, and let the database refuse a second posting. There's no distributed transaction across Susu and the provider, and there doesn't need to be.

The tests ([`contributions.test.ts`](https://github.com/WaifaiMT/susu/blob/main/tests/contributions.test.ts), [`payouts.test.ts`](https://github.com/WaifaiMT/susu/blob/main/tests/payouts.test.ts)) cover each row in both tables, including a payout that times out after the provider accepted it.
