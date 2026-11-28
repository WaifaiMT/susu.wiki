# Reconciliation

Webhooks get lost. Providers occasionally change their story. Reconciliation answers one question: **does what we recorded match what the provider says happened?**

Code: [`src/lib/services/reconciliation.ts`](https://github.com/WaifaiMT/susu/blob/main/src/lib/services/reconciliation.ts).

## How to run it

- **Ledger page → Reconcile now** (collectors and treasurers). Results are saved and listed, each expandable to every item checked.
- **`npm run reconcile`** (optionally `-- --days 30`) for every group, meant for a daily scheduled job. It exits with code 1 if any group has a problem, so the job shows as failed.

With the built-in test provider, use the button: the test provider keeps its state in the app's memory, so a separate process can't see it. The script is for Paystack test mode and the MTN sandbox.

## What it checks

**1. Every MoMo payment and payout from the last 7 days**, one by one, against the provider's status API (`verify()` / `verifyPayout()` in pesewa):

| Ours | Theirs | Result |
|---|---|---|
| paid | success, same amount | **matched** |
| waiting, failed or expired | success | **fixed**: we missed the webhook, so we catch up through the same settle code a webhook uses |
| waiting | failed | **fixed**: marked failed |
| paid | failed, or no record | **problem**: we counted money the provider doesn't show as paid |
| payout pending | success / failed | **fixed**: caught up |
| payout succeeded | reversed | **fixed**: reversal posted, round back to "full" |
| payout pending | no record | **problem**: check it, then retry |
| anything else that disagrees | | **problem**: a person needs to look |

Catching up is safe because settling is idempotent (see [[Idempotency]]): if the webhook turns up later, it changes nothing.

**2. The ledger against the records it was posted from:**

```
clearing:<provider> = MoMo money received − MoMo payouts sent + cash deposited
cash                = cash received − cash paid out − cash deposited
```

If either is out, that's a problem: the ledger and the records disagree, which should be impossible, so it means a bug.

## Design choices

- **Provider calls happen outside database transactions.** Each catch-up is its own short transaction. (The first version held a transaction, and round locks, open across every provider call. See [[What Broke]].)
- **It checks our records against the provider, not the other way round.** MTN has no "list transactions" API, only "status of this one". So reconciliation can't find money the provider holds that Susu has **no record of at all**. For Paystack, that would need its transaction list: a later step.
- **"Problem" never auto-fixes.** Catching up when we're behind is mechanical. When we're *ahead of* or *against* the provider, a person decides. Silent auto-correction of money is how books stop being trustworthy.
- **Every run is saved** (`reconciliation_runs`) with the full item list, and logged in the audit log.

## Example

```
Berekum Market Women: 7 checked, 5 matched, 1 fixed, 1 problem
  [fixed]   contribution 3f2504e0-…: ours pending, theirs success GH₵ 50.00 (Caught up: succeeded)
  [problem] payout 9c1d…: ours pending, theirs not found (Pending here, but the provider has no record: check it, then retry)
```
