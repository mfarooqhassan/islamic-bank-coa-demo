# Islamic bank chart of accounts: demonstration project

**Showcase.** A complete, client-style engagement for a fictional bank: a legacy chart rebuilt as an AAOIFI-style Islamic
chart that carries real transactions, loads into ERPNext and proves itself on a fresh site.

This is a **demonstration**. The bank, its data and every amount are fictional. Shariah tags are drafts for a Shariah
board, and statement routing is not yet certified against the AAOIFI text.

## What the project delivers

| Part | What it is |
|---|---|
| The chart | 347 accounts, five digits, seven classes: assets, liabilities, unrestricted investment accounts, owners' equity, income, expenses, and funds and memorandum |
| Shariah tags and statements | Every posting account carries a draft Shariah tag and routes to one or two of seven statements |
| The mapping | All 107 legacy accounts are mapped, merged, split or retired; 17 are flagged for Shariah review; interest wording does not survive the rename |
| Worked entries | 63 journal entries in 14 scenarios, all worked by hand, ending in a trial balance that balances |
| The proof | The bank was rebuilt from nothing on a fresh site; a broken chart and a broken configuration are each refused with the site untouched; running it twice changes nothing |

## Screens

**The full account tree in ERPNext**

![The full account tree in ERPNext](screenshots/01_chart_tree_full.png)

**Deposits and financing groups opened**

![Deposits and financing groups opened](screenshots/02_chart_tree_opened.png)

## In this repository

| File | What it is |
|---|---|
| `data/noor_demo_chart_of_accounts.csv` | A trimmed chart: the 83 accounts (groups and posting accounts) that carry the worked entries, out of 347 in the full chart |
| `data/demo_journal_entries.csv` | The 63 worked journal entries |
| `data/demo_trial_balance.csv` | The trial balance of those entries (11,636,636.67 each side) |
| `DEMO_SCRIPT.md` | A seven-minute walk-through |
| `screenshots/` | The chart as it appears in ERPNext |

## A worked idea: Murabaha in the chart

The bank buys first, then sells on deferred payment. The unearned profit sits in a contra account and moves to income over
time. The position equation holds at the end: assets equal liabilities plus investment accounts plus equity plus profit.

## The full project

The full chart (347 accounts), the mapping of all 107 legacy accounts, the statement routing, the company configuration
and the sealed handover pack are delivered in a paid engagement.

## Open items, stated openly

Statement routing is not yet checked line by line against the standard text, the Shariah tags need a board, and Murabaha
profit recognition here uses illustrative schedules. A real engagement starts with that review.

## Rights

All rights reserved. See `LICENSE`. Enquiries: through my LinkedIn profile, linked on my GitHub profile.
