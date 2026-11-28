# How money moves

Susu keeps a **double-entry ledger**: every movement of money is a transaction of two or more entries that **sum to zero**. If a cedi leaves one account, it lands in another. A bug can't make money appear or vanish without the books showing it.

Code: [`src/lib/ledger.ts`](https://github.com/WaifaiMT/susu/blob/main/src/lib/ledger.ts) is the only code that writes entries. Tables and triggers: [`0002_contributions_ledger.sql`](https://github.com/WaifaiMT/susu/blob/main/src/db/migrations/tenant/0002_contributions_ledger.sql).

## The accounts

All amounts are in **pesewas**. **Debits are positive, credits negative.** An account holding money has a positive balance; an account for money owed to someone has a negative one.

| Account | What it is | Normal balance |
|---|---|---|
| `clearing:<provider>` | Money held at the payment provider (Paystack, MTN, or the test provider) | positive |
| `cash` | Cash the collector is holding | positive |
| `round:<id>` | One round's pot, owed to that round's recipient | negative while collecting, 0 once paid out |
| `refunds_due` | Money that arrived but has to go back (paid twice, wrong amount) | negative while owed |

## One round, entry by entry

Round 3: five members, GH₵ 50 each, Akosua receives.

**1. Ama pays GH₵ 50 by MoMo** (posted when the provider confirms it):

| Account | Entry |
|---|---|
| `clearing:paystack` | +5000 |
| `round:3` | −5000 |

**2. Kofi pays GH₵ 50 in cash** to the treasurer, who records it:

| Account | Entry |
|---|---|
| `cash` | +5000 |
| `round:3` | −5000 |

**3. The other three pay by MoMo.** Now `round:3` is −25000 (GH₵ 250 owed to Akosua), `clearing:paystack` is +20000 and `cash` is +5000. The round is **full**.

**4. The collector deposits Kofi's cash** into the Paystack balance, so the whole pot can go out by MoMo:

| Account | Entry |
|---|---|
| `clearing:paystack` | +5000 |
| `cash` | −5000 |

**5. The pot goes to Akosua by MoMo** (posted when the provider confirms the transfer):

| Account | Entry |
|---|---|
| `round:3` | +25000 |
| `clearing:paystack` | −25000 |

Every account is back to 0. Nothing was created or lost, and every step is a row you can point at.

## When things go wrong

| What happened | Entries | Why |
|---|---|---|
| Ama paid **twice** for round 3 | `clearing` +5000 · `refunds_due` −5000 | The money really arrived, so the books must show it, but it can't count towards the round twice |
| Yaw sent **GH₵ 40 instead of 50** | `clearing` +4000 · `refunds_due` −4000 | Same: received, owed back. Yaw still owes the round |
| The refund goes out | `refunds_due` +4000 · `clearing` −4000 | Back to the number it came from |
| The wallet **reversed** Akosua's payout | `clearing` +25000 · `round:3` −25000 | A new correcting transaction; the round goes back to "full" and can be paid again |

Notice that nothing above is an edit. **The ledger is append-only**: a trigger refuses any `UPDATE` or `DELETE` on entries and transactions. Mistakes are corrected by posting the opposite, so the history is never rewritten.

## What the database guarantees

- **Every transaction balances.** A *deferred constraint trigger* checks at `COMMIT` that a transaction's entries sum to zero and that there are at least two. Deferred, so code can insert entries one by one; checked before anything is saved.
- **Each event posts once.** `UNIQUE (kind, source_id)` on `ledger_transactions`: the same contribution or payout can be processed any number of times, and only the first posts.
- **Whole pesewas only.** Entries are `bigint`, non-zero; the app refuses anything that isn't a safe integer.

## Checking it

- The **Ledger page** (collectors and treasurers) shows every balance, a check that the whole ledger sums to GH₵ 0.00, refunds owed, and every transaction with its entries.
- **[[Reconciliation]]** checks that `clearing` and `cash` equal what the contributions, payouts and deposits add up to, and that the provider agrees.
- Two **randomised tests** ([`ledger.test.ts`](https://github.com/WaifaiMT/susu/blob/main/tests/ledger.test.ts), [`payouts.test.ts`](https://github.com/WaifaiMT/susu/blob/main/tests/payouts.test.ts)) run seeded random mixes of payments, declines, duplicate webhooks, wrong amounts, cash, payouts, rejections, reversals and deposits, and check after **every step** that the books balance, nothing is overdrawn, and the ledger matches the records.

Not modelled yet: **provider fees**. Paystack and MTN charge fees; a real deployment would post them to a `fees` account. Reconciliation would show the gap.
