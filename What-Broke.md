# What broke

Bugs found while building Susu, including the ones in my own code. Every one was caught by a test, CI, or by running the app before it shipped.

## In the design

**Reconciliation held database locks across network calls.** The first version ran the whole reconciliation in one transaction: it locked rounds, then called the provider's API for every payment, one by one. With real providers, that's seconds per call with the round locked, blocking members from paying. Rewritten before it shipped: provider calls happen outside any transaction, and each catch-up is its own short transaction. *Lesson: never wait on the network while holding a lock.*

**MTN callbacks that arrived early couldn't be matched.** [pesewa](https://github.com/WaifaiMT/pesewa) generated MTN's request id (`X-Reference-Id`) inside `collect()`. If MTN's callback arrived before `collect()` returned, Susu didn't know that id yet, so it couldn't find the payment. Fixed in pesewa ([#1](https://github.com/WaifaiMT/pesewa/pull/1)): if the caller's reference is a UUID v4, it's used as MTN's id, so it's stored before the request goes out. For payouts, pesewa now **requires** a UUID v4, because a fresh random id on each retry would let a retry pay twice.

**Two payouts were refused, but with the wrong reason.** A second payout attempt for a round was correctly refused, by the balance check ("Only GH₵ 0.00 is available"), because the first payout had reserved the money. True, but confusing for a collector. Now there's an explicit "already on its way or done" check first, with the database's unique index still behind it.

**The test provider forgot everything on restart.** It keeps its state in memory, so after a dev-server restart, "Simulate: approve" on an older pending payment failed. The simulator now re-creates what the provider forgot.

## In the database

**A trigger function that worked on one table broke on the other.** The ledger's "every transaction balances" check was one PL/pgSQL function attached to two tables, reading `NEW.transaction_id` on one and `NEW.id` on the other inside a `CASE`. PL/pgSQL resolves field references even in branches that never run, so on `ledger_transactions` it failed with `42703 undefined_column`. Split into one function per table. The tests caught it before it was ever merged.

## In the framework

**Next.js 16.4.3 had security advisories.** Inherited from saas-starter: `npm audit` flagged several moderate ones (cache disclosure and poisoning, an image optimizer bypass). Upgraded to 16.4.6, in saas-starter too.

**`new Date()` during prerendering.** On 16.4.6, every signed-in page logged "encountered the unstable value `new Date()` while prerendering". The session check compared expiry against the app server's clock inside a query. Now it compares against `now()` in PostgreSQL, which is also the right clock to trust. The cycle page, which genuinely depends on "today", opts into rendering per request.

## In the tests

**Unhandled rejections on CI only.** A test built four promises that were all expected to fail, then awaited them one by one. On my machine they happened to be awaited in time; on CI's faster machine, the later ones rejected before anything was listening, and Vitest failed the run. Fixed by creating each attempt only when it's checked. *Lesson: a promise starts running when it's created, not when it's awaited.*

**`-0` is not `0`.** A randomised ledger test compared a balance of `0` with `-(0 × 5000)`, which is `-0` in JavaScript, and `Object.is(0, -0)` is false. Not a money bug, a test bug: fixed with `0 - n` instead of `-n`.

**A start date of 2099.** Early tests used a far-future start date; the app rightly refuses cycles starting more than a year ahead. The tests now pass an explicit "today".

## Publishing pesewa to npm

Not Susu's code, but it was part of the job:

- `gh secret set` run without an interactive terminal **saved an empty secret** silently. The publish failed with `ENEEDAUTH`.
- npm requires **two-factor authentication** to publish, or a token marked "bypass 2FA". The second attempt failed with `E403` until 2FA was on.
- npm then showed a **`0.0.0-stage` placeholder** for about two minutes while it processed the upload, before 0.2.0 appeared.

pesewa 0.2.0 is now on npm [with provenance](https://www.npmjs.com/package/pesewa), and Susu installs it from there.
