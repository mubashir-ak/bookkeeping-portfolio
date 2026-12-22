# One shop, one month: from bills to owner report

**Kayal Traders (fictional)** is a small stationery and household-goods wholesaler in Bangalore. At the end of October the owner sends sales bills, expense bills and a bank statement. This project shows how I close the month: clean books, a reconciled bank, and a one-page report the owner can read in a minute.

![Owner report](dashboard.png)

## What's inside
📊 **[Kayal-Traders-October-month-end.xlsx](Kayal-Traders-October-month-end.xlsx)**: one workbook, live formulas throughout

| Sheet | What it shows |
|---|---|
| Dashboard | Sales, expenses, profit, margin and money to collect, each vs. last month; 6-month trend; receivables ageing; cost as % of sales; what the owner should do |
| Monthly Trend | May–October results, profit margin and receivables |
| Errors Found | 5 problems found while closing the month, how I found them, the fix |
| Bank Reconciliation | Books vs. bank statement, every difference explained, difference = ₹0 |
| Profit & Loss | Result by category, budget vs. actual with variance |
| Receivables | Who owes money and for how long (ageing) |
| Sales Register, Expenses, Bank Book, Bank Statement | The source data |

## Errors I found and fixed
| # | Problem | Effect |
|---|---|---|
| 1 | October rent of ₹45,000 entered twice | Profit was understated by ₹45,000 |
| 2 | Bank charges of ₹354 missing from the books | Expenses understated |
| 3 | Van repair bill entered as ₹5,640 instead of ₹5,460 (digits swapped) | Expenses overstated by ₹180 |
| 4 | Bank interest of ₹212 not recorded | Income understated |
| 5 | One customer payment shown as received but not yet in the bank | Timing only: followed up |

## How I close a month
1. Collect bills, bank statement and last month's balances
2. Enter sales and expenses; tag each by category
3. Reconcile the bank line by line and log every difference
4. Fix errors with clear correcting entries (nothing deleted, so the audit trail stays)
5. Prepare P&L, receivables ageing and the one-page owner report

---
*All names, amounts and figures are fictional. GST is left out to keep the sample simple. Prepared by Mubashir AK, M.Com.*
