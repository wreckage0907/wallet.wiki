Known problems and what to do about them.

If your problem is not here, open an issue at https://github.com/wreckage0907/wallet/issues.

## Installing and opening the app

### `/wallet` or the app icon on the `/apps` screen returns 404

The PWA has not been built. Its build output is not checked into the repository; it is
produced by `bench build`:

```bash
bench build --app wallet
```

If you are working on a copy of the code, run `yarn build` yourself (see
[Development](Development)).

### Bench refuses to install the app with "Could not find a compatible Frappe version"

Wallet needs Frappe **v16.53.0 or later**. Upgrade Frappe first. See
[Installation](Installation#requirements).

### `bench get-app` fails on the Python version

Wallet needs Python 3.14, which is Frappe v16's own requirement. `bench get-app` runs
`pip install -e .`, which refuses anything older.

### A user cannot see Wallet

Install creates the **Wallet User** role but does not assign it. Assign it to the user. See
[Installation](Installation#give-people-access-the-wallet-user-role).

### "msoffcrypto-tool is not installed"

The library that decrypts password-protected statements is missing. Run:

```bash
bench setup requirements
```

## Accounts and transactions

### "… is before this account's opening date"

Transactions dated before an account's opening date are rejected rather than silently left
out of the balance. Move the account's **Opening Date** back first, then retry. Set it to the
first day of your earliest statement.

### "Amount must be greater than zero"

Amounts are always positive. Use **Direction** (Spent / Received, or `In` / `Out`) to record
money going out.

### "This looks like one you have already recorded. Nothing was saved."

The entry matches a transaction you already have, possibly one that came from an import. See
[De-duplication](De-duplication).

### A balance looks stale

Use **More › Recalculate balances** in the PWA. It refreshes the cached balance on every
account. The cached figure is for display only and is also rebuilt nightly; the real balance
is always computed from the opening balance and the transactions.

### I can only add transactions in the PWA, not edit them

That is current behaviour. Editing or deleting a transaction, and creating an account, are
done in the desk at `/app/wallet`.

## Statement imports

### "Could not find a transaction table in this file"

Wallet looks near the top of the file for a header row with a date column and at least one
amount column. If none qualifies, the parse stops. Check that you attached the transaction
statement and not a summary.

### "This statement is password protected" / "Could not open the statement"

Enter the password in **File Password** on the import, then parse again. If it is refused,
check the password your bank uses. The password is cleared after a successful parse, so it
must be entered again for a new parse of an encrypted file.

### "This statement has N rows, more than the … row limit"

The statement is larger than **Max Rows per Statement Import** in Wallet Settings (5,000 by
default). Ask an administrator to raise it, or split the statement.

### A column was mapped wrong

Correct the detected mapping on the import and parse again. Do not hand-edit the parsed
values.

### The variance after an import is not zero

A row was probably missed, de-duplicated too aggressively, or read from the wrong column.
Check the rows marked **Duplicate** and **Error**, and the column mapping. See
[Importing Statements](Importing-Statements#the-reconciliation-check).

### Some rows failed and the import is Partially Completed

Each row commits in its own savepoint, so one bad row does not undo the others: the rows that
succeeded were imported. Check the rows marked **Error** and their messages for the cause.

### Save as Format asks for a bank I cannot create

Banks are shared reference data. A Wallet User can pick an existing bank, but only a System
Manager can create one. Ask an administrator to add it.

## AI agents (MCP)

### A browser-based MCP client cannot connect

Browser-based clients, such as the MCP Inspector, need their origin listed in **OAuth
Settings › Allowed Public Client Origins**, which is empty by default. The MCP server refuses
a cross-origin request otherwise. Native clients such as Claude Code and Claude Desktop do not
need this.

### Client registration fails with a non-localhost redirect URI

Loopback redirect URIs (`http://localhost:<port>/…` and `http://127.0.0.1:<port>/…`) are
accepted on production sites. Any other non-https redirect URI still requires
`developer_mode`.

### The old endpoint answers 410 Gone

`/api/method/wallet.mcp.handle_mcp` has been retired. Point the client at
`https://<your-site>/api/v2/mcp`. See [AI Agents (MCP)](AI-Agents-MCP#the-old-endpoint).

### The agent can read but every write is refused

Writes need both switches on. The error names the one that is off:

- "Changing Wallet data over MCP is turned off for this site": an administrator must turn on
  **Allow MCP Writes** in Wallet Settings.
- "You have not allowed AI agents to change your Wallet data": turn on **Let AI agents make
  changes** under **More** in the PWA.

### The agent says it cannot change my opt-in

By design. Your switch can be changed only by you, from the PWA, never over MCP.

### The agent's answers include other people's data

The client is connected as Administrator, which is exempt from owner isolation. Reconnect as
your own user.
