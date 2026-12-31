# Family Finance Prompt

A reusable prompt that guides Claude through analysing a family's finances. It asks a few questions, reads your bank and card statements, builds a master spreadsheet, and creates a family-friendly page and game so children can see where the money went.

**Privacy first:** everything runs on local files and nothing is saved to a Project, memory, cloud drive or shared page.

## What you get

- **A master workbook (Excel)** with a start page, a data-sources checklist, a plain-language questions list, the data tabs, and analysis tabs (year by category and month, merchants, savings and investing, cashflow, cards).
- **A family page (HTML)** that opens in any browser and works offline. Pick a story, an explorer or a game for children (guess where the coins went, fill the jar, month detective).
- **A short summary** of income, costs, what was kept, open questions and missing statements, with simple save-and-invest scenarios.

## How to use it

1. Open `Family Finance Prompt.md`.
2. Copy everything below the line into a new chat with Claude. It works best where Claude can read files and run code.
3. Answer the questions Claude asks (period, currency, accounts, income, big regular costs, what is not a cost, goals).
4. Attach the files Claude asks for.
5. Review the questions list, then open the workbook and the family page.

## What to have ready

- Bank statements for every month of the period (CSV or PDF)
- Credit card statements, and statements from any money-transfer app
- Optional: an order-history export from an online shop, if you want to see what was bought and not just the card total

## How it keeps the numbers honest

- Covers the full period, never half a year, unless you say otherwise
- Counts each card purchase once, so card bills are not counted twice
- Keeps investments, transfers between your own accounts and loans you gave out of "costs"
- Checks that every account's opening balance, movements and closing balance add up
- Puts anything it cannot explain on a questions list instead of guessing

## Notes

- This is not financial advice. The prompt gives facts and simple scenarios only.
- Categories and shop item splits are guesses from descriptions, so review them.
- Foreign-currency amounts use the statement rate where there is one, otherwise a stated fixed rate.
- The prompt is new and lightly tested. Adapt it to your own situation.
- Never upload files containing passwords, and remove names and account numbers before sharing results with others.
