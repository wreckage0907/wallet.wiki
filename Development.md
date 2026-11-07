How to work on Wallet: set up a dev copy, build the frontend, run the tests, and follow the repo's conventions.

## Setup

Install the app on a development bench as in [Installation](Installation), then work in
`apps/wallet`. The requirements are the same: Frappe v16.53.0 or later, Python 3.14,
Node 24+ and yarn.

Install the pre-commit hooks:

```bash
cd apps/wallet
pre-commit install
```

They run `ruff`, `eslint`, `prettier` and `pyupgrade`.

## Repository layout

| Path | What it holds |
|---|---|
| `wallet/` | The Frappe app: doctypes, APIs, statement parsing, MCP methods |
| `wallet/statement/` | Reading, decrypting, header detection and cell parsing |
| `wallet/mcp/` | Wallet's MCP methods (`tools`) and the write gate (`gate`) |
| `wallet/tests/` | The Python test suite |
| `frontend/` | The React PWA served at `/wallet` |
| `e2e/` | The Playwright suite |
| `specs/` | Working notes: security boundaries, development, testing, audit findings |

### Data model

| DocType | What it holds |
|---|---|
| `Wallet Account` | One bank account, card, wallet or loan |
| `Wallet Transaction` | The ledger: one row per transaction |
| `Wallet Category` | A tree of Expense / Income / Transfer categories |
| `Wallet Categorization Rule` | Narration pattern to category, with priority |
| `Wallet Statement Import` | One import, with its staged rows as a child table |
| `Wallet Statement Format` | A remembered column layout for a bank's export |
| `Wallet Bank` | Shared bank reference data |
| `Wallet Settings` | Site-wide defaults, including the site half of the MCP write gate |

Accounts and categories use `autoname: hash`, so names are unique per user rather than
across the site.

## Frontend

```bash
cd apps/wallet/frontend
yarn install
yarn dev      # Vite on :8080, proxied to the bench
yarn build    # → wallet/public/frontend/ and wallet/www/wallet.html
```

Build output is **gitignored**. On an install, `bench build` produces it: it runs the app's
root `build` script, which chains into `frontend`. In a working copy you are editing, run
`yarn build` yourself. Without it, the PWA and the app icon on the `/apps` screen return 404.

On a Frappe Manager bench, `frontend/node_modules` installed from macOS will not build inside
the Linux container, because rolldown's native binding is per-platform. Run `yarn build` on
the host there, or reinstall `node_modules` inside the container.

## Python tests

```bash
bench --site <site> run-tests --app wallet
bench --site <site> run-tests --app wallet --module wallet.tests.utils.test_dedup
```

The suite covers every Python module in the app. Four tests in `test_pwa.py` skip unless
`yarn build` has run, because the service worker they read is build output. They report the
reason.

### Where a test goes

`wallet/tests/` mirrors `wallet/`. A module's tests live at the same path under
`wallet/tests/`, with `test_` prefixed:

| Source | Test |
|---|---|
| `wallet/api/balance.py` | `wallet/tests/api/test_balance.py` |
| `wallet/statement/parse.py` | `wallet/tests/statement/test_parse.py` |
| `wallet/utils/dedup.py` | `wallet/tests/utils/test_dedup.py` |

Every mirror directory needs an `__init__.py`, or the runner cannot import it.

- **Doctypes are the exception.** A doctype's controller is tested beside it, as
  `test_<doctype>.py`, the way Frappe generates them.
- **Document events on doctypes Wallet does not own** mirror the hook, under `doc_events/`
  named for the doctype, for example `wallet/tests/doc_events/test_user.py`.
- `wallet/tests/fixtures.py` holds the fixture builders the suites share. Statements are
  built in memory there, never checked in.

### How a test is written

- **`UnitTestCase` for pure functions, `IntegrationTestCase` when a row is needed.** The
  parsing and detection tests never touch the database; keep them that way.
- **A suite owns its fixtures end to end.** `purge()` runs in both `setUpClass` and
  `tearDownClass`, so a crashed run does not poison the next and the site is left as it was
  found.
- **Never test as Administrator.** It is exempt from owner isolation, so an isolation test run
  as Administrator passes however broken the query conditions are. Use real users from
  `fixtures.make_user`. The only exception is code documented to run as Administrator, such
  as the nightly `rebuild_all_balances`.
- **Name the test after the behaviour**, not the function: `test_credit_card_is_a_liability`
  rather than `test_validate`.
- **Assert on the thing that would actually break**, such as two fingerprints differing,
  rather than pinning an implementation detail like a hard-coded hash.

## End-to-end tests (Playwright)

```bash
cd apps/wallet
yarn install
npx playwright install chromium

# the fixtures live server-side, so bench seeds them
bench --site <site> execute wallet.tests.e2e_seed.seed

BASE_URL=http://<site>:8000 yarn test:e2e       # headless
BASE_URL=http://<site>:8000 yarn test:e2e:ui    # pick and watch individual specs
```

| Path | Project | What it covers |
|---|---|---|
| `e2e/tests/pwa/` | `pwa` (Pixel 7) | The mobile PWA at `/wallet` |
| `e2e/tests/desk/` | `desk` (Desktop Chrome) | The desk workspace at `/app/wallet` |
| `e2e/tests/api/` | `desk` | Owner isolation, straight at `/api/resource` |

- **The suite never logs in as Administrator.** The seeder creates two ordinary Wallet User
  accounts. The second user's data is a canary that must never appear in the first user's
  session.
- **The browser and the site must share a UTC offset.** If your machine's timezone differs
  from the site's, export `WALLET_E2E_TZ=<the site's zone>`. `auth.setup.ts` fails with the
  exact value to use.
- `pwa/add-transaction.spec.ts` is the only spec that writes, and it deletes what it wrote
  in its `afterEach`.
- Fixture amounts and names are declared once in `e2e/helpers/fixtures.ts`; specs derive from
  them.

## Testing by hand

Use a real Wallet User, not Administrator, whenever you test anything to do with isolation
or MCP. Administrator bypasses owner isolation.

## CI

All four workflows run on pull requests:

| Workflow | What it proves |
|---|---|
| `ci.yml` | `bench run-tests --app wallet` on a site built from scratch |
| `frontend.yml` | `oxlint`, `yarn build`, and that the build artefacts landed |
| `ui-tests.yml` | The whole stack in a browser, with the PWA built by `bench build` alone, as on Frappe Cloud |
| `linters.yml` | Conventional commits, Frappe's semgrep rules, `pre-commit` |

Every workflow that sets up Python pins 3.14. If Frappe's Python floor moves, move
`pyproject.toml` and those workflows with it.

## Conventions

**Never commit a bank statement.** `.gitignore` blocks `*.xlsx`, `*.xls`, `*.xlsm`, `*.csv`
and `*.pdf` at the repo root. Real statements are the easiest thing to add by accident.

**Never use `frappe.get_all` or `frappe.qb` on personal data without an owner filter.** They
bypass `permission_query_conditions`. Any aggregate must use `frappe.get_list` or carry an
explicit `owner = frappe.session.user` filter. This is the most likely security bug in this
app. Framework methods that query on the app's behalf can bypass the hooks too, so check what
a whitelisted framework method queries before using it on a page that shows personal data.
See `specs/security-boundaries.md`.

**A new raw write reachable from a whitelisted method must call the MCP gate.** Writes that
skip document events (such as `frappe.db.set_value`) must call `wallet.mcp.gate.check()`
themselves.

**Whitelisted methods need full type annotations.** `hooks.py` sets
`require_type_annotated_api_methods = True`. Optional parameters are written
`str | None = None`, never `str = None`. Structured arguments are `dict | str` or
`list[dict] | str` and are normalised with `frappe.parse_json`, because a form-encoded POST
from the browser delivers them as a JSON string.

**Read Wallet Settings through `wallet.settings.get_setting`.** `frappe.db.get_single_value`
returns `0` for a Single that has never been saved, so it reports `auto_categorize` as off on
a fresh site even though it defaults to on.

**Commits follow Conventional Commits**, checked in CI.

**Plan with tracer bullets.** Build small slices of functionality that go through every layer
of the system, so you get feedback early and confirm the approach before investing heavily.

## Contributing

Pull request descriptions should carry only what a reviewer of the diff needs.
