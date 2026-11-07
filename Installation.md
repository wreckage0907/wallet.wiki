How to install Wallet on a Frappe bench, give people access to it, and upgrade it later.

## Requirements

| Requirement | Notes |
|---|---|
| Frappe Bench with a **v16** site | Frappe **v16.53.0 or later**. That is the first release with the built-in MCP server Wallet relies on. The app declares `frappe >=16.53.0,<=17.0.0`. |
| **Python 3.14** | Frappe v16 itself requires it (`>=3.14,<3.15`). A bench that runs Frappe v16 already has it. |
| **Node 24+** and **yarn** | Used to build the PWA. |
| **MariaDB** | Via bench. |
| `msoffcrypto-tool` | Decrypts password-protected xlsx statements. Bench installs it from `pyproject.toml`; you do not install it by hand. |

Optional: **Enable MCP** in System Settings, only if you want AI agents to connect. It is on
by default. See [AI Agents (MCP)](AI-Agents-MCP).

## Install

```bash
bench get-app https://github.com/wreckage0907/wallet --branch main
bench --site <site> install-app wallet
bench build --app wallet
```

`bench build` also builds the PWA: the app's own `build` script runs as part of it. If the
PWA build is missing, `/wallet` and the app icon on the `/apps` screen return 404.

Installing the app:

- creates the **Wallet User** role,
- adds a Wallet section to the User form, holding each user's own AI-agent write switch
  (off),
- seeds each existing enabled user (other than Administrator and Guest) with their own
  default categories and categorization rules. Users created later get theirs when they
  are created, or the first time they open the PWA.

## Give people access: the Wallet User role

Install creates the **Wallet User** role but does **not** assign it to anyone. Assign it to
each person who should use Wallet, from their User record in the desk.

A Wallet User can create and edit their own accounts, transactions, categories, rules and
statement imports, and sees only their own. See [Privacy and Security](Privacy-and-Security).

Wallet shows on the `/apps` screen and in the desk app switcher for users with the Wallet
User or System Manager role.

> Do not use Wallet as **Administrator** for your own money. Administrator is exempt from
> owner isolation and sees everyone's records.

## Open it

| URL | What it is |
|---|---|
| `/wallet` | The PWA |
| `/app/wallet` | The desk workspace |

Continue with [Getting Started](Getting-Started).

## Upgrade

Pull the new version of the app, then migrate the site and rebuild the assets:

```bash
bench --site <site> migrate
bench build --app wallet
```

`migrate` runs Wallet's patches. For example, a site that had Wallet before the per-user
AI-agent switch existed gets that field added by a patch, set to off for everyone.

If the upgrade crosses the move to Frappe's built-in MCP server, any MCP client still
configured with the old endpoint needs its URL changed. See
[AI Agents (MCP)](AI-Agents-MCP#the-old-endpoint).
