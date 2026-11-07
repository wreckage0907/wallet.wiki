How Wallet sorts transactions into categories, the defaults every user starts with, and how to write your own rules.

## Categories

Categories form a two-level tree of three types:

| Type | Used for |
|---|---|
| **Expense** | Money spent, such as Food & Dining › Food Delivery, or Groceries › Supermarket |
| **Income** | Money received, such as Salary, Interest Income › Savings Interest, or Refunds & Cashback |
| **Transfer** | Money moved between your own accounts: Self Transfer, Credit Card Bill Payment |

Transfers are kept out of income and spending totals, so moving money between your own
accounts does not look like spending.

Category names are unique **per user**, not across the site, so two people can each have a
"Groceries". Edit categories in the desk under **Wallet › Wallet Category**.

## Defaults are seeded per user

Every user gets their own copy of the default categories and categorization rules:

- at install, for every existing user,
- when a new user is created,
- or the first time they open the PWA, as a safety net.

They are **defaults, not fixtures**. Deleting or renaming one sticks; Wallet will not quietly
put it back.

## Restoring defaults

In the PWA, **More › Restore default categories** brings back any default category you
deleted. It leaves your renames and re-parenting alone: a default you renamed is still
recognised as present and is not recreated under its old name. It also will not create a
category that collides with one you made by hand under the same name.

The same action recreates any missing default rules, as long as the category each rule
points to still exists.

## The default rules

Wallet ships 21 rules tuned for Indian bank narrations. Each matches the transaction
description with a case-insensitive regular expression.

| Rule | Matches | Category | Direction | Priority |
|---|---|---|---|---|
| Swiggy | `SWIGGY` | Food Delivery | Out | 10 |
| Zomato | `ZOMATO` | Food Delivery | Out | 10 |
| Blinkit / Zepto / Instamart | `BLINKIT\|ZEPTO\|INSTAMART\|BIGBASKET` | Supermarket | Out | 10 |
| Amazon | `AMAZON` | Online Shopping | Out | 20 |
| Flipkart | `FLIPKART` | Online Shopping | Out | 20 |
| Myntra / Ajio | `MYNTRA\|AJIO` | Clothing & Footwear | Out | 20 |
| Uber / Ola / Rapido | `UBER\|OLA MONEY\|OLACABS\|RAPIDO` | Cab & Auto | Out | 20 |
| IRCTC | `IRCTC` | Train | Out | 20 |
| Fuel | `INDIAN ?OIL\|IOCL\|HPCL\|BHARAT ?PETROLEUM\|BPCL\|PETROL\|FUEL` | Fuel | Out | 20 |
| FASTag | `FASTAG\|NETC\|TOLL` | FASTag & Tolls | Out | 20 |
| OTT subscriptions | `NETFLIX\|SPOTIFY\|HOTSTAR\|PRIMEVIDEO\|JIOCINEMA\|SONYLIV` | Subscriptions (OTT) | Out | 20 |
| ATM withdrawal | `ATM ?WDL\|CASH ?WDL\|NWD\|ATW` | Cash Withdrawal | Out | 20 |
| Mobile recharge | `JIO\|AIRTEL\|VODAFONE\|VI RECHARGE\|BSNL` | Mobile Recharge | Out | 30 |
| Electricity | `BESCOM\|MSEB\|TNEB\|TANGEDCO\|ADANI ?ELEC\|ELECTRICITY\|BSES` | Electricity | Out | 30 |
| Broker / SIP | `GROWW\|ZERODHA\|KUVERA\|UPSTOX\|COIN\|MUTUAL ?FUND\|SIP ` | Mutual Funds / SIP | Out | 30 |
| Loan EMI | `NACH\|ECS\|EMI\|LOAN ?REPAY` | Loans & EMI | Out | 40 |
| Bank charges | `CHRG\|CHARGES\|GST ON\|SMS ?CHG\|AMC ` | Bank Charges | Out | 40 |
| Insurance premium | `LIC \|HDFC ?LIFE\|ICICI ?PRU\|POLICYBAZAAR\|PREMIUM` | Life Insurance | Out | 40 |
| Salary credit | `SALARY\|SAL CR\|SAL-\|NEFT.*SALARY` | Salary | In | 10 |
| Interest credit | `INT\.PD\|INTEREST ?CREDIT\|CREDIT ?INTEREST` | Savings Interest | In | 20 |
| Refund | `REFUND\|REVERSAL\|CASHBACK` | Refunds & Cashback | In | 30 |

## How a rule matches

Edit rules in the desk under **Wallet Categorization Rule**. A rule has:

| Field | Options |
|---|---|
| **Match Field** | description, counterparty or reference_number |
| **Match Type** | Contains, Starts With, Equals or Regex. All are case-insensitive. |
| **Pattern** | The text or regular expression to look for |
| **Direction** | Any, In or Out |
| **Only for Account** | Limit the rule to one account |
| **Minimum / Maximum Amount** | Limit the rule to an amount range |
| **Category** | The category to set |
| **Counterparty**, **Payment Mode** | Optional values the rule also sets on the transaction |
| **Priority** | Lower wins (default 100) |
| **Enabled** | Turn a rule off without deleting it |

A rule matches only if every filter it sets passes. A rule whose regular expression is
invalid simply never matches; it does not break the other rules.

**Times Matched** counts how often a rule has categorized a transaction that was actually
created. Previewing an import does not count.

## Priority: the first match wins

Rules are tried in order of **priority, lowest first**, and among equal priorities, oldest
first. The **first** rule that matches sets the category and the rest are not tried.

So give a narrow rule a lower number than a broad one. For example, the default Loan EMI rule
(`NACH|ECS|EMI…`, priority 40) is tried after the merchant rules at 10 to 30.

## When rules apply

- **Statement imports:** rules run while the statement is parsed, so the preview shows the
  suggested category and you can change it before importing.
- **New transactions:** a transaction saved without a category is categorized by your rules
  when it is first created, if **Auto-categorize Transactions** is on in Wallet Settings
  (it is by default).
- A category you chose yourself is never overwritten, and editing a transaction later does
  not re-run the rules.

Rules belong to you: only your own enabled rules are applied to your transactions.
