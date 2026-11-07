How Wallet recognises a transaction it already has, so overlapping statements and repeat imports never double-count.

## Why it is needed

Bank statements overlap month to month, so the same rows arrive inside different files.
Asking "have I seen this file before?" would not catch that. Instead, Wallet fingerprints
each transaction from **its own content**, so re-importing an overlapping period is a
no-op: rows you already have are marked **Duplicate** in the import preview and are not
imported again.

## The three tiers

Wallet uses the strongest fingerprint the statement allows, in this order.

| Tier | Fingerprint | When it is used |
|---|---|---|
| 1 | **Reference number** (UTR, cheque number, transaction id) | The bank supplies one. It is already a unique key per account. |
| 2 | **Date + signed amount + normalised narration, disambiguated by the running balance** | No reference number, but the statement has a running-balance column, as nearly every Indian bank statement does. |
| 3 | **Date + signed amount + normalised narration, plus an occurrence ordinal** | The bank supplies neither a reference number nor a running balance. |

### Tier 2: why the running balance

Two genuinely different ₹50 payments to the same merchant on the same day would otherwise
look identical. Their running balances differ, which separates them for free. It does not
depend on row order and is not thrown off by re-imports or deletions.

### Tier 3: the weakest tier

Wallet counts identical rows **within the file being imported**: the first, second and so
on of the same date, amount and narration. The nth identical row of a day is the same nth
row in every statement that covers that day, so a re-import produces the same fingerprints.

It has one known weakness: if you delete one of a duplicate pair and re-import, the ordinal
no longer lines up. There is nothing better available when a statement carries neither a
reference number nor a running balance.

## Fingerprints never change

A fingerprint is stamped once, when the transaction is created, and never recomputed.
Correcting a transaction later (its description, category or anything else) never changes
which statement row it came from.

## It covers manual entries too

The fingerprint lives on the transaction itself, not on the import. So:

- A **manual entry that duplicates an imported row** is caught. In the PWA's Add screen,
  Wallet tells you that it looks like one you already recorded, and saves nothing. The same
  applies to a transaction an AI agent tries to add.
- The protection **survives deleting the import** that created the transactions.

## If the numbers look wrong

The reconciliation check after an import is the best test of de-duplication. A non-zero
**Variance** can mean a row was de-duplicated too aggressively, or that one was missed. See
[Importing Statements](Importing-Statements#the-reconciliation-check).
