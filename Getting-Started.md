Set up your first account, learn where things live, and record your first transaction.

## The PWA and the desk

Wallet has two faces.

| | PWA at `/wallet` | Desk at `/app/wallet` |
|---|---|---|
| For | The day to day | The heavier work |
| Good at | Balances, activity, adding a transaction in about four taps | Creating accounts, running statement imports, editing categories and rules |
| Device | Mobile-first, installable | Desktop |

![Desk workspace](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/desk-workspace.png)

The desk workspace has shortcuts to Wallet Account, Wallet Transaction, Import Statement
and Wallet Category.

## 1. Create your first account

Accounts are created in the desk: **Wallet › Wallet Account › New**.

| Field | What to enter |
|---|---|
| Account Name | Anything you like, such as "HDFC Savings". Names are unique per user, so two people can each have one called that. |
| Account Type | Savings, Current, Credit Card, Cash, Prepaid Wallet, Loan or Investment |
| Account Number (last 4) | Last four digits only. Never store a full account number. |
| Currency | Defaults to INR |
| Opening Balance | The balance at the **start** of the opening date, before any transaction dated that day. This is what a bank statement prints as its opening balance. |
| Opening Date | The first day you are tracking. Set it to the first day of your earliest statement. |

Transactions dated before the opening date are **rejected**, not silently left out of the
balance. If you need to go back further, move the opening date back first.

A credit card you have spent on shows a negative balance, so the combined total across
accounts is a plain sum.

## 2. Bring in your transactions

Most transactions arrive by importing the statement your bank emails you. See
[Importing Statements](Importing-Statements).

## 3. Use the PWA

Open `/wallet`. The bottom bar has four tabs:

| Tab | What it shows |
|---|---|
| **Home** | Net worth, this month's money in and out, and every account balance |
| **Activity** | Transactions grouped by day, filterable to All, Spent or Received |
| **Add** | Record a transaction by hand |
| **More** | Account actions and settings (see below) |

Tap an account to see its own transactions.

| Dashboard | Accounts | Activity |
|---|---|---|
| ![Dashboard](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/pwa-dashboard.png) | ![Accounts](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/pwa-accounts.png) | ![Transactions](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/pwa-transactions.png) |

## Adding a transaction

On **Add**:

1. Choose **Spent** or **Received**.
2. Enter the amount. It is always positive; the direction says which way the money went.
3. Pick the account and date. The first account is selected for you.
4. Optionally add a description and category. Categories are filtered to the direction:
   expense categories for money spent, income categories for money received, and
   transfer categories either way.
5. **More details** opens the optional fields: who was paid or paid you, payment mode,
   reference number and notes.

If you leave the category empty, your categorization rules may fill it in. See
[Categories and Rules](Categories-and-Rules).

If the entry matches one you already have, Wallet says so and saves nothing. See
[De-duplication](De-duplication).

After saving, **add another** keeps the account and date, which helps when entering several
cash payments from the same day.

The Add screen only creates transactions. Editing or deleting one, and creating an account,
are done in the desk. With no accounts yet, the Add screen points you to the desk to create
one.

## The More screen

| Item | What it does |
|---|---|
| Signed in as | Shows which user you are |
| **Recalculate balances** | Refreshes the cached balance figure on every account |
| **Restore default categories** | Brings back default categories you deleted. Renames are left alone. See [Categories and Rules](Categories-and-Rules#restoring-defaults). |
| **Let AI agents make changes** | Your own switch for whether an AI agent you connect may change your data. Off by default. See [AI Agents (MCP)](AI-Agents-MCP#the-write-gate). |
| **Open full app** | Goes to the desk workspace for accounts, categories, rules and statement imports |
