How to connect an AI agent to Wallet through Frappe's built-in MCP server, what it can do, and the two switches that control whether it can change anything.

## Overview

Wallet works with Frappe's built-in [MCP](https://modelcontextprotocol.io) server, so an AI
agent can read your accounts and transactions and, if you allow it, record new ones. Ask
your assistant what you spent on groceries last month, or have it record a cash payment.

There is nothing extra to install. The server ships with Frappe **v16.53.0 and later**, one
endpoint per site:

```
https://<your-site>/api/v2/mcp
```

## Connect a client

Point your MCP client at the endpoint URL. The client registers itself with your site, opens
your normal Frappe login, and receives a token once you approve. There is no API key to
copy.

With Claude Code:

```bash
claude mcp add --transport http wallet https://<your-site>/api/v2/mcp
```

Native clients such as Claude Code and Claude Desktop need nothing more. Browser-based
clients need one extra setting; see [Troubleshooting](Troubleshooting#a-browser-based-mcp-client-cannot-connect).

> **Connect as yourself, never as Administrator.** Administrator is exempt from owner
> isolation, so an agent connected as Administrator silently sees every user's data, with
> nothing in its answers to show that it happened.

The server accepts any user with desk access, which every Wallet user has.

### Site setup

Nothing needs configuring by default:

| Setting | Default | What it does |
|---|---|---|
| System Settings › **Enable MCP** | On | Turns the MCP server on for the site |
| System Settings › **Agent Instructions** | | Sent to every client that connects. A good place to say "personal finances live in Wallet; use `wallet.mcp.tools`". |
| OAuth Settings | | Dynamic client registration and the `.well-known` metadata endpoints are on by default. Loopback redirect URIs (`http://localhost:<port>/…`) are accepted without `developer_mode`. |

### Verify the connection

List the tools with an API key and secret for your own user:

```bash
curl -s -X POST -H "Authorization: token <api_key>:<api_secret>" \
	-H "Content-Type: application/json" -H "Accept: application/json" \
	-d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
	https://<your-site>/api/v2/mcp
```

## What the agent can use

### Frappe's generic tools

The agent gets Frappe's generic tools, such as `list_documents`, `get_document`,
`create_document`, `update_document`, `delete_document`, `search_methods` and
`call_method`. They go through the same permission checks as everything else, so owner
isolation applies: an agent sees only your records.

### Wallet's methods, reached with `call_method`

Frappe's built-in server has a fixed set of tools, and an app cannot add its own. So Wallet
adds whitelisted methods shaped for a model, which the agent finds with `search_methods` and
runs with `call_method`, for example `call_method(method="wallet.mcp.tools.list_accounts")`.

| Method `wallet.mcp.tools.` | What it does | |
|---|---|---|
| `list_accounts` | Every account with its current balance, including what is owed on a credit card | read |
| `list_transactions` | Transactions, most recent first. Filter by account, date range, category, direction (`In`/`Out`) or free text. 50 rows by default, at most 200, and it says when there are more. | read |
| `list_categories` | The category names the other methods accept | read |
| `get_spending_summary` | Money in, money out and spend per category over a period, excluding transfers between your own accounts | read |
| `add_transaction` | Record one transaction | write |

They take account and category **names**, such as "HDFC Savings" or "Groceries", not the
internal ids. Amounts are always positive; the direction says which way the money went.

The read methods are allowed for GET only, so the server runs them read-only and rolls them
back afterwards.

Totals in `list_accounts` and `get_spending_summary` cover the site's default currency only.
Accounts in other currencies are flagged or counted as excluded rather than silently added
in.

## The write gate

**Writes are off by default, twice over.** An agent can change your Wallet data only while
**both** switches are on:

| Switch | Where | Who controls it |
|---|---|---|
| **Allow MCP Writes** | Wallet Settings in the desk | The site's administrator (System Manager) |
| **Let AI agents make changes** | **More** screen in the Wallet PWA | You, for yourself only |

Your switch is off by default and also appears on your User record as "Allow AI Agents to
Change My Wallet Data". The More screen shows its state:

| More screen says | Meaning |
|---|---|
| Off: agents you connect can only read | Your switch is off |
| On for you, but an administrator has turned it off for this site | Your switch is on, the site switch is off |
| On: agents you connect can record and change transactions | Both are on |

### The gate holds everywhere

The gate is enforced on every Wallet document, not inside one tool. It therefore also stops
the generic `create_document`, `update_document` and `delete_document`, and renames, not just
`add_transaction`.

An agent cannot turn either switch on:

- Wallet Settings is itself behind the gate.
- Your own switch refuses any change made over MCP, and any change made by anyone other than
  you, Administrator included.

One administrator turning on the site switch does not open the write path for every user who
has connected an agent. Each user decides for themselves.

Outside MCP (the PWA, the desk, the REST API) the gate changes nothing.

When a write is refused, the agent receives a message naming the switch that is off.

## Things to know before connecting

- **What an agent reads leaves your site.** Data it reads goes to that agent and its AI
  provider, under the provider's own terms.
- **The token is not limited to Wallet.** A Frappe OAuth token is session-wide: it can reach
  anything your account can reach on the site through its API. The write gate closes the
  Wallet write path over MCP specifically. It does not contain a client you do not trust.
- **`readOnlyHint` is a hint.** The tools carry MCP's read-only and destructive annotations,
  which clients use to ask for confirmation. They are not a server-side control; the write
  gate is.
- **Revoking access:** revoke the agent's token under **OAuth Bearer Token** on your Frappe
  site, or ask your site's administrator to.

See [Privacy and Security](Privacy-and-Security#ai-agents).

## The old endpoint

Wallet used to run its own MCP endpoint at `/api/method/wallet.mcp.handle_mcp`. It has been
retired in favour of Frappe's built-in server. A client still pointing at the old URL gets
HTTP **410 Gone** with a JSON-RPC error that names the new URL:

```
This MCP endpoint has moved. Point your MCP client at https://<your-site>/api/v2/mcp
```

Update the client's configuration to `https://<your-site>/api/v2/mcp`.
