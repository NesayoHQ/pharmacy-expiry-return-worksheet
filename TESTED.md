# Can you trust the dates in this expiry return sheet?

A wrong date can make you pull a good pack early or leave an expired one on the shelf. So check your own copy first. Type two numbers and see.

## Check your own copy

1. Open the tab **Return list - Blank**.
2. In the first empty row, type **2** as the expiry month and **2028** as the expiry year.
3. The last sellable day should be **29 February 2028**.

2028 is a leap year, so this also checks that the sheet knows February has 29 days that year.

After the check, delete only the two numbers you typed. Do not clear or delete the whole row, because it also holds the formulas.

**Hinglish:** Month mein 2 aur year mein 2028 likhiye. Last sellable day 29 February 2028 aana chahiye. Phir sirf ye do number mitaiye, poori row nahi.

**Date is empty or different?** Type the month and year again as plain numbers (2, not 02). If it is still wrong, do not use that copy. Download a fresh one from the link in the README.

## Why the last day of the month?

A pack printed EXP 08/2026 can be sold through 31 August 2026. Drugs Rules 1945, Rule 96, Explanation, says the date of expiry "shall be in terms of month and year and it shall mean that the drug is recommended till the last day of the month."

## What we checked

Team Nesayo tested a separate copy of `expiry_return_worksheet_hi_en.xlsx` with invented entries on 13 December 2026. All 25 test rows gave the expected result, including after saving and reopening the file.

| Month and year typed | Last sellable day shown |
|---|---|
| 8 and 2026 | 31 August 2026 |
| 4 and 2026 | 30 April 2026 |
| 2 and 2027 | 28 February 2027 |
| 2 and 2028 | 29 February 2028 |
| 12 and 2026 | 31 December 2026 |
| Month or year missing | Empty |
| Month or year stored as text | Empty |

The sheet then counts the days left and puts the batch in a group. We fixed "today" in the test copy to check the days where the group changes.

| Days left | Group shown |
|---|---|
| -1 | EXPIRED / एक्सपायर |
| 0, 1, 30 | 0-30 days / दिन |
| 31, 60 | 31-60 days / दिन |
| 61, 90 | 61-90 days / दिन |
| 91 | Later / बाद में |

Example: on 13 December 2026, a batch with expiry 12 and 2026 showed 18 days left, in the 0-30 days group.

## Before you rely on it

- **Check your computer's date.** Days left is counted from it. If that date is wrong, the group is wrong.
- **Type the month and year. Do not paste them.** The sheet is set to refuse a typed month outside 1 to 12 or a year outside 2000 to 2100. Pasted values can skip that check.
- **Check the pack.** The sheet does not decide whether a pack may be sold or returned. You choose the Action.
- **Fill the supplier slip yourself.** It has no formulas, so copy the batches into it.
- **Using Excel or Google Sheets?** We tested only in LibreOffice Calc 26.2.7.3, so do the two-number check above before you start.

File checked: the workbook in this repository as published on 13 December 2026.
