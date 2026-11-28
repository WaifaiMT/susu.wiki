# Start here: what a susu is

## The idea

Five market traders agree to pay **GH₵ 50 every week**. Each week, one of them takes the whole **GH₵ 250**. The order rotates until everyone has had a turn. That's one **cycle**:

| Week | Everyone pays | Who receives |
|---|---|---|
| 1 | 5 × GH₵ 50 | Ama gets GH₵ 250 |
| 2 | 5 × GH₵ 50 | Kofi gets GH₵ 250 |
| 3 | 5 × GH₵ 50 | Akosua gets GH₵ 250 |
| 4 | 5 × GH₵ 50 | Yaw gets GH₵ 250 |
| 5 | 5 × GH₵ 50 | Efua gets GH₵ 250 |

By the end, everyone has paid in GH₵ 250 and received GH₵ 250. Nobody earns interest. The value is **getting a lump sum early** (Ama gets five weeks' savings in week 1, interest-free) and the discipline of saving with people you know. Elsewhere it's called a *tontine*, *esusu*, *chama*, *pardner* or a ROSCA (rotating savings and credit association).

In Ghana there's also a *susu collector*: someone who goes round collecting daily contributions. Susu (the app) models the **group** kind, where the collector is the person who organises the group.

## Roles

| Role | Can |
|---|---|
| **Collector** | Set the rules (amount, frequency, start date), draw or arrange the payout order, start the cycle, send payouts and refunds |
| **Treasurer** | Help run it: invite members, record cash, read the ledger, run reconciliation. Can't change the rules or send money |
| **Member** | Pay in, set their own payout number, see who has paid and when everyone gets paid |

Everyone sees who has paid each round. That transparency is the point of a susu: social pressure keeps it working. Phone numbers are only shown to the payer and the people who run the group.

## Why this is harder than it looks

A susu runs on trust, and trust breaks when:

1. **The rules move.** "The amount was GH₵ 40 when I joined." → In Susu, starting a cycle locks it. See [[Architecture]].
2. **Someone's payment is lost or counted twice.** Mobile Money is asynchronous: the member approves a prompt on their phone, and the confirmation arrives later, sometimes twice, sometimes not at all. → See [[Idempotency]].
3. **The pot goes out twice, or to the wrong number.** → See [[Idempotency]] and [[Threat Model]].
4. **Nobody can say where the money is.** → See [[How Money Moves]] and [[Reconciliation]].

## A cycle, start to finish

```mermaid
stateDiagram-v2
    [*] --> draft: collector drafts
    draft --> draft: reorder / shuffle
    draft --> [*]: discard
    draft --> active: start (locks the rules)
    active --> active: members pay, each full round is paid out
    active --> closed: every round paid out
    closed --> [*]
```

1. The collector **drafts** a cycle: GH₵ 50, weekly, starting Monday, payout order by random draw.
2. They can **reorder** it, then **start** it. Every round's due date and recipient are generated and fixed.
3. Each round, members **pay** by MoMo (or in cash to the collector, who records it).
4. When everyone has paid, the round is **full** and the collector **pays out** the pot to that round's recipient.
5. When every round is paid out, the collector **closes** the cycle and can start the next one.

## Try it

The [README](https://github.com/WaifaiMT/susu#run-it-locally) has the quick start. It uses a built-in **test provider**, so you can pay, approve, decline and pay out with no keys and no money: buttons like "Simulate: approve on phone" play the part of the member's phone and the provider.
