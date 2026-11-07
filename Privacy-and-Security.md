Who can see your Wallet data, where it is stored, and where the protections stop.

The full privacy policy is at https://wreckage0907.github.io/wallet/privacy.html. This page
explains how the app enforces it.

## Where your data lives

Wallet is an app you install on your own Frappe site, self-hosted or on Frappe Cloud.

- Everything Wallet stores is kept **only in your Frappe site's database and file storage**.
- Uploaded statement files are attached to their import as private files by default.
- Wallet has **no analytics, telemetry, tracking or phone-home** of any kind. It makes no
  network requests to the Wallet project or to any third party. The people who make Wallet
  never receive your data.
- The PWA caches only its own application code. It deliberately does **not** cache your
  balances or transactions on the device, because that cache would survive logout on a
  shared device.

What Wallet stores: statement files you upload and their contents, the accounts,
transactions, categories, rules, imports and saved formats built from them, and your AI-agent
write switch. Your login and profile are managed by Frappe itself.

Account numbers: the account form asks for the **last four digits only**. Never store a full
account number.

## Owner isolation

Every personal record (accounts, transactions, categories, categorization rules and
statement imports) belongs to the user who created it, using Frappe's own `owner` column.
No other user can see it.

It is enforced in three places at once:

| Layer | Covers |
|---|---|
| `if_owner` on the Wallet User role's doctype permissions | Opening a document, the form view |
| `permission_query_conditions` | List view, report view, `frappe.get_list` |
| `has_permission` | Direct document access checks |

Account and category names are unique per user, so two people can each have a "HDFC
Savings" and a "Groceries" without clashing.

Banks and saved statement formats are **shared** reference data, visible to every Wallet
user on the site. They hold bank names and column layouts, not your transactions.

### System Manager is not exempt

Many Frappe apps let System Manager see everything. Wallet does not. System Manager is an
ordinary role that the account holder themselves usually has, and exempting it would mean
your own list views quietly mix in other people's transactions.

### Administrator is exempt

**Administrator** is the one exception, kept as a break-glass account for recovery. It sees
every user's records. So:

- Do not use Wallet as Administrator for your own money.
- Never connect an AI agent as Administrator. Its answers would silently include every
  user's data.

### Who else can see your data

Anyone with direct access to the site's server, database or backups can read everything
stored on the site. On Frappe Cloud, that includes Frappe Cloud under its own terms.

## Statement files and passwords

- A statement password is used only to read the file and is **cleared from the import as
  soon as the parse succeeds**.
- The password is sent in a POST request, never in a URL, so it does not end up in browser
  history, proxy logs or access logs.
- An import can only read a statement file attached to that import, or one you own. Pointing
  an import at another user's private upload is refused.

## AI agents

An agent connects only after you log in and approve it, and then acts as you: it sees
exactly what you see and nothing of other users'.

- **The MCP token is session-wide.** A Frappe OAuth token is not limited to Wallet or to the
  MCP endpoint. It can reach any whitelisted method and the REST API on the site as you.
- **The write gate is for Wallet over MCP only.** "Allow MCP Writes" and your own "Let AI
  agents make changes" switch close the Wallet write path over MCP. They do not contain a
  client you do not trust, because the same token can still call the REST API directly. Only
  connect clients you trust.
- **What an agent reads leaves your site**, to the agent and its AI provider, under the
  provider's terms.
- Revoke an agent's token under **OAuth Bearer Token** on your site.

See [AI Agents (MCP)](AI-Agents-MCP#the-write-gate) for how the two switches work.

## Deleting your data

- Delete your own transactions, accounts, categories, rules and imports from the desk at
  `/app/wallet`.
- An import cannot be deleted while transactions created from it still exist. Delete those
  first.
- Frappe keeps deleted records in **Deleted Documents**, from which an administrator can
  restore them. Ask your administrator to delete them there to remove them for good.
- Copies in site backups remain until those backups expire or are deleted.
- Uninstalling Wallet removes its data structures from the site. Take a backup first if you
  want to keep anything.

## Questions

For questions or concerns about privacy, open an issue at
https://github.com/wreckage0907/wallet/issues.
