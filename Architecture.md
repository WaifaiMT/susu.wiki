# Architecture

Next.js 16 (App Router, server actions) · TypeScript · PostgreSQL · Drizzle ORM · [pesewa](https://www.npmjs.com/package/pesewa) for payments · Vitest against real PostgreSQL · GitHub Actions.

## Each group is a tenant with its own schema

```
public schema (shared)                 org_<id> schema (one per group)
├── users, sessions                    ├── cycles, cycle_members, rounds
├── organizations (groups)             ├── contributions
├── memberships (role)                 ├── payouts, payout_accounts, cash_deposits
├── invites, audit_log                 ├── ledger_accounts, ledger_transactions, ledger_entries
├── payment_references (→ group)       ├── reconciliation_runs
└── webhook_events (each once)         └── _migrations
```

Every group query runs through `withTenant()` ([`src/db/tenant.ts`](https://github.com/WaifaiMT/susu/blob/main/src/db/tenant.ts)):

```
BEGIN;
SET LOCAL search_path TO org_<id>, public;
...queries...
COMMIT;
```

- Tenant tables are **unqualified** (`rounds`, not `org_x.rounds`), so they only resolve inside `withTenant()`. Outside it, a group query fails instead of reading the wrong group.
- `SET LOCAL` ends with the transaction, so a pooled connection never carries one group into the next request. There's a test for exactly that.
- Schema names come from group ids and are checked against `^org_[0-9a-f]{32}$` before they reach SQL.
- Migrations run per schema, each with its own `_migrations` table, under an advisory lock.

Why a schema per group rather than a `group_id` column everywhere? The strongest separation short of a database per group, deleting a group is `DROP SCHEMA ... CASCADE`, and group queries can't forget a `WHERE group_id = ?`. The cost is that migrations touch every schema. This came from my [saas-starter](https://github.com/WaifaiMT/saas-starter).

Payment providers call **one** webhook URL for every group, so `payment_references` (provider + reference → group) and `webhook_events` live in the shared schema: that's how a webhook finds the right tenant.

## Where the rules live

```
src/app/                 pages and server actions: read the session, call a service, show the result
src/lib/services/        the business logic: cycles, contributions, payouts, reconciliation, webhooks
src/lib/ledger.ts        the only code that writes money movements
src/lib/payments/        which provider (test / Paystack test mode / MTN sandbox), live keys refused
src/db/migrations/       SQL: tables, and the triggers that are the last word on the rules
```

- Every service takes an **`OrgContext`** (who, which group, which role) and checks permissions from one map, [`src/lib/permissions.ts`](https://github.com/WaifaiMT/susu/blob/main/src/lib/permissions.ts). Pages never decide who can do what.
- The rules are written **twice on purpose**: in the service, for a friendly error message, and in the database, so a bug, a script or a hand-typed query can't break them.

## The rules the database enforces

| Rule | Where |
|---|---|
| A started cycle's amount, dates, frequency, members and order never change | `cycles_guard`, `cycle_members_guard` triggers |
| The schedule is fixed; a round's status only moves forward, and reopens only if its payout was reversed | `rounds_guard` |
| One open cycle per group | Partial unique index `cycles_one_open_key` |
| A cycle starts only with a complete schedule (2+ members, one round each) and closes only when every round is paid out | `cycles_guard` |
| One successful contribution per member per round; one waiting at a time | `contributions_one_success_key`, `contributions_one_waiting_key` |
| Money that arrived stays arrived: paid contributions never change | `contributions_guard` |
| Every ledger transaction balances, checked at commit; the ledger is append-only | `ledger_*_balance` (deferred), `ledger_*_append_only` |
| One pending-or-succeeded payout per round (and per refund) | `payouts_one_per_round_key`, `payouts_one_per_refund_key` |
| A round is paid out only with a succeeded payout on record; payouts never change their amount or destination | `rounds_guard`, `payouts_guard` |

The tests try to break each of these with raw SQL and check that PostgreSQL refuses.

## Concurrency: who locks what

- Payments and payouts into a round **lock the round row** (`SELECT ... FOR UPDATE`), then the contribution or payout row. Always in that order, so two paths can't deadlock.
- Payouts in a group are serialised with an **advisory lock**, so two can't both spend the same balance.
- The provider is **never called inside a database transaction**: it can take seconds, and holding locks that long would block the whole round. The row is committed first, then the provider is called, then the result is applied in a new short transaction. See [[Idempotency]].

## Dates and money

- Money is always an **integer number of pesewas** (GH₵ 1 = 100). `parseCedis()` turns "50.50" into 5050 with string maths only: no floats anywhere near money.
- Dates are calendar dates. Ghana is on GMT all year, so UTC is the group's local time. Monthly rounds keep their day and fall back to the month's last day (31 Jan → 28 Feb → 31 Mar).
