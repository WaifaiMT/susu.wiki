# Threat model

Who might try to cheat a susu, how, and what Susu does about it. Most real susu fraud is **by an insider** (usually the person holding the money), so that's where most of this goes.

## The collector

The collector has the most power and the most opportunity.

| Attack | What stops it |
|---|---|
| Change the amount or dates halfway through | Locked by the database once the cycle starts. Not even the collector can change them |
| Move themselves earlier in the payout order | The order is fixed when the cycle starts. Before that, every reorder and shuffle is in the audit log, and the random draw uses a cryptographic RNG |
| **Send someone's pot to their own number** | Members set **their own** payout numbers. The collector can see one is set (last digits only) but there's no way for them to change it. Every change is audit-logged with the old and new last digits |
| Change a member's number just before their payout | Only the member can, and not while a payout to them is on its way |
| Pay a round out twice | One pending-or-succeeded payout per round, enforced by the database (see [[Idempotency]]) |
| Claim they paid out in cash when they didn't | Possible: cash is outside the system. It's recorded with who recorded it and when, and the recipient can see their round marked "paid in cash". The fix is social, as it is today, but now there's a record |
| Pay a refund to a different number | Refunds can only go back to the number the money came from |
| Edit the books to hide something | The ledger is append-only. Corrections are new entries, visible to the treasurer |

Not handled yet: **two-person approval** (treasurer confirms each payout the collector sends). That would close most of the cash-payout gap. It's a good next feature.

## The treasurer

Can invite members, record cash and read the ledger, but can't change the rules or send money. Recording cash that wasn't paid is possible (as above, it's attributed and visible to everyone in the round list).

## A member

| Attack | What stops it |
|---|---|
| Claim they paid when they didn't | A payment only counts after the provider confirms it with its own API; the webhook body alone is never trusted |
| Pay twice and keep the round credit | Only one payment counts; the extra is booked as owed back and refunded to them |
| Pay less than the amount | Booked as a wrong amount, refunded, and the round still shows them as unpaid |
| See other people's phone numbers | Only the payer and the people who run the group see numbers |
| Act in another group | Every request re-checks membership on the server. Other groups' pages are a 404, and their data is in a different schema |

## Someone outside the group

| Attack | What stops it |
|---|---|
| **Forge a "payment succeeded" webhook** | The signature is checked (Paystack: HMAC-SHA512 of the raw body, compared in constant time). Then the payment is **confirmed with the provider's API anyway**, so even a perfect forgery only makes Susu ask the provider, which says no |
| Forge an MTN callback (MTN doesn't sign them) | Treated only as a hint: Susu asks MTN for the real status before doing anything |
| Replay an old webhook | Recorded once per `(provider, reference, status)`; the replay changes nothing |
| Send webhooks for a provider that isn't enabled | 404: only the configured provider's endpoint works |
| Use a leaked invite link | Invites are single-use, expire after 7 days, only work for the invited email, and are stored hashed |
| Steal a session from the database | Session tokens are stored as SHA-256 hashes, so a leaked database can't be used to sign in |
| Guess another group's URL | Non-members get "not found", so they can't even confirm the group exists |

## Payment keys

- **Live keys are refused.** Susu only runs on the test provider, Paystack keys starting `sk_test_`, or the MTN sandbox. It's a demo, and this makes "accidentally real money" impossible.
- Keys live in environment variables, never in the repository.

## Out of scope (for a demo)

Rate limiting, 2FA for members, account recovery, monitoring and alerting, backups, and anything a regulator would require. A real deployment would need all of them, and a licence.
