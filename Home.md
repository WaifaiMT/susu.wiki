# Susu wiki

Susu is an open-source app for running **susu groups**, the rotating savings groups used across Ghana and West Africa, with Mobile Money. This wiki explains how it works and why it's built the way it is. The [README](https://github.com/WaifaiMT/susu#readme) has the quick start.

> **A demo and learning project, not a live money service.** It runs on test and sandbox payment keys only, and refuses live keys. Collecting and holding other people's savings for real needs a licence from the Bank of Ghana.

## Start here

- **[[Start Here]]**: what a susu is, and why software for one is harder than it looks. Read this first if you've never been in one.

## How it works

- **[[Architecture]]**: groups as tenants, where the business rules live, and the request flow.
- **[[How Money Moves]]**: the double-entry ledger, entry by entry, from a member's GH₵ 50 to the pot leaving for the recipient.
- **[[Idempotency]]**: every place a payment or payout could be counted twice, and what stops it.
- **[[Reconciliation]]**: how Susu checks its books against the payment provider, and catches up when a webhook goes missing.
- **[[Threat Model]]**: who might try to cheat, how, and what the code does about it.

## Honest notes

- **[[What Broke]]**: the bugs found while building this, including the ones in my own code.

## The short version

| The problem | What Susu does |
|---|---|
| "The amount was GH₵ 40 when I joined" | Once a cycle starts, its amount, dates and payout order are locked **by the database**, not just the app |
| "It was supposed to be my turn" | The payout order is drawn at random (or set by hand) before the cycle starts, recorded, and then fixed |
| "I paid, it's not showing" / "she paid twice" | Payments are confirmed with the provider, counted exactly once, and money paid twice is booked as owed back |
| "The collector sent my pot to his own number" | Members set their own payout number; the collector can see it's set but can't change it |
| "Where did the money go?" | An append-only double-entry ledger, and a reconciliation that checks it against the provider |

Built by [Gilbert Addai Gyan](https://waifaimt.github.io) in public: every week is a pull request, and the work is tracked in [issues](https://github.com/WaifaiMT/susu/issues).
