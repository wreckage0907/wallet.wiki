How to turn the statement file your bank emails you into transactions, and what Wallet does with the file along the way.

Statement imports run in the desk, at **Wallet › Import Statement**.

## Supported files

| File | Notes |
|---|---|
| `.xlsx` | Including password-protected (ECMA-376 encrypted) files |
| `.xls` | Legacy Excel 97-2003 |
| `.csv` | The delimiter is detected: comma, semicolon, tab or pipe |

Wallet routes a file by its content, not only its extension, because banks misname files
both ways.

A statement may have at most **5,000 rows** by default. An administrator can change this
with **Max Rows per Statement Import** in Wallet Settings. A larger statement is rejected.

## The steps

| | Step | What happens |
|---|---|---|
| 1 | **Wallet › Import Statement › New** | Pick the account, attach the file, and enter the password if your bank encrypts it. Save. |
| 2 | **Parse Statement** | Wallet finds the header row, maps the columns, parses every row and marks each one **New**, **Duplicate** or **Error**. |
| 3 | **Review the preview** | Fix a category, skip a row. Nothing is written yet. |
| 4 | **Import N Rows** | Creates a transaction for every row still marked New. Check the variance afterwards. |
| 5 | **Save as Format** (optional) | Wallet remembers the layout, so the next statement from the same bank skips the mapping step. |

### Reviewing the preview

The staged rows are a real table on the import, so you can edit them before anything is
committed:

- Change a row's category.
- Skip a row you do not want imported.

If a column was mapped wrong, **correct the mapping and re-parse**. Do not hand-edit the
values. The detected mapping is shown on the import and can be edited before you commit.

### Importing

**Import N Rows** asks you to confirm, then creates the transactions. Each row commits in
its own savepoint, so one bad row cannot take the rest of the batch down. If some rows
fail, the import ends as **Partially Completed**, and you can retry.

Rows go through your categorization rules during parsing, so you see the suggested
categories in the preview. See [Categories and Rules](Categories-and-Rules).

## The reconciliation check

After an import, Wallet compares the closing balance it computed with the closing balance
the statement itself states. The difference is the **Variance**.

| Variance | What it means |
|---|---|
| Zero | Reconciled. Every row was parsed, signed and de-duplicated correctly. |
| Not zero | A row was probably missed, de-duplicated too aggressively, or read from the wrong column. |

This one number checks parsing, the sign convention and de-duplication all at once. A
large import with a non-zero variance still says so, instead of letting a mis-parsed row
pass quietly.

| Reconciled | Off by ₹300 |
|---|---|
| ![A completed import with zero variance](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/desk-import.png) | ![A completed import with a variance of minus 300 rupees](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/desk-import-variance.png) |

## Save as Format

**Save as Format** asks for a format name and a bank, and remembers the column layout by the
statement's **header signature**. The next statement with the same column headers is
recognised automatically and skips the mapping step.

You can also set a remembered format as an account's **Default Statement Format**, so
repeat imports for that account skip the mapping step.

Banks are shared reference data. A Wallet User can pick an existing bank, but only a System
Manager can create one. Saved statement formats are also shared between users on the site;
they hold a column layout, not your transactions.

## Password-protected files

Enter the password in **File Password** on the import. Wallet uses it to decrypt the file
and **clears it from the import as soon as the parse succeeds**. The password is never sent
in a URL.

If the password is missing, Wallet asks for it. If it is wrong, Wallet reports that it could
not open the statement and asks you to check the password.

## What the pipeline does

```
file → decrypt → read grid → detect header → stage rows → review → commit → reconcile
```

**Header detection.** Wallet scores every row near the top of the file by how many of its
cells look like the fields it needs, and takes the best one. A row only counts as a header
if it yields a date column and at least one amount column. That is what separates the real
header from an address line that happens to contain the word "Date". So branch details above
the table do not confuse it. If no such row is found, the parse stops with "Could not find a
transaction table in this file."

**Footer detection is date-gated.** Summary rows such as totals are recognised only after a
row fails to parse as a transaction, never before. Checking for footer markers first once
meant a real fuel payment to "TotalEnergies" matched a generic "total" marker and was
dropped.

**dd/mm vs mm/dd is decided per column, not per cell.** Any value whose first part is
greater than 12 can only be a day, and that settles it for every other value in the column.
When a column is genuinely ambiguous, Wallet assumes `dd/mm`, as Indian statements use. A
saved format records its own date convention.

**Amounts.** Wallet reads separate debit and credit columns or a single amount column.
`Dr`/`Cr` suffixes carry the sign, and accounting-style `(1,234.56)` means negative.

**Staged rows live in a real child table**, not a JSON blob, because the point of a preview
is that you can edit it before committing.

## Re-importing

Statements overlap month to month. Importing an overlapping period again marks the rows you
already have as **Duplicate**, so they are not imported twice. See
[De-duplication](De-duplication).
