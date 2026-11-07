Wallet is a personal finance app for Frappe: add your bank accounts, import the statement files your bank emails you, and see where the money went.

![Wallet banner](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/banner.png)

## What Wallet is

Wallet is a Frappe v16 app. You add your bank accounts, drop in the statement files your
bank sends you, and Wallet parses, de-duplicates and categorizes every row into a
transaction. It has three ways in:

| Where | What it is for |
|---|---|
| `/wallet` | A mobile-first, installable PWA for the day to day: balances, activity, adding a transaction |
| `/app/wallet` | The Frappe desk workspace for the heavier work: accounts, statement imports, categories and rules |
| `/api/v2/mcp` | Frappe's built-in MCP server, so an AI agent can read your accounts and, if you allow it, record transactions |

## Who it is for

Wallet is written for Indian retail banking: `dd/mm` dates, `Dr`/`Cr` suffixes,
running-balance columns, password-protected xlsx statements, INR defaults, and seed
categorization rules for narrations such as Swiggy, Zomato, FASTag and NACH EMIs.

One site can host many people. Every personal record belongs to the user who created it,
so two people on the same site never see each other's money.

## Features

- **Statement import that survives real bank files.** Encrypted xlsx, branch details above
  the table, a totals row below. Wallet finds the transaction table, works out the
  columns, and stages every row for review before anything is written.
- **De-duplication across overlapping statements.** Re-importing an overlapping period is a
  no-op.
- **Auto-categorization from your own rules.** Seeded with rules for Indian bank
  narrations and a two-level category tree, all editable.
- **Balances that cannot drift.** A balance is always recomputed as
  `opening_balance + SUM(signed_amount)`. Accounts in other currencies are totalled per
  currency, never silently added together.
- **A reconciliation number.** After an import, Wallet compares its computed closing
  balance with the one the statement states.
- **AI agent access with writes off by default.** Agents can read; changing data needs both
  an administrator's switch and your own.

![Wallet PWA dashboard](https://raw.githubusercontent.com/wreckage0907/wallet/main/docs/images/pwa-dashboard.png)

## Pages in this wiki

| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements, installing the app, the Wallet User role, upgrading |
| [Getting Started](Getting-Started) | Your first account, the PWA and the desk, adding a transaction, the More screen |
| [Importing Statements](Importing-Statements) | The import steps, review, Save as Format, password-protected files, how parsing works |
| [Categories and Rules](Categories-and-Rules) | Default categories and rules, restoring defaults, how rules match |
| [De-duplication](De-duplication) | The three tiers Wallet uses to recognise a transaction it already has |
| [AI Agents (MCP)](AI-Agents-MCP) | Connecting an MCP client, the tools, the two-switch write gate |
| [Privacy and Security](Privacy-and-Security) | Owner isolation, what is stored where, MCP tokens |
| [Troubleshooting](Troubleshooting) | Known problems and what to do about them |
| [Development](Development) | Dev setup, tests, the frontend dev server, repo conventions |

## Links

- Source: https://github.com/wreckage0907/wallet
- Issues: https://github.com/wreckage0907/wallet/issues
- License: MIT
