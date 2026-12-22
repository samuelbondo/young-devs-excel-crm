# Young Devs Excel CRM

A customer, sales, payment, receipt, and task system built in Excel for a small business that wants app style screens without hosting or internet service.

The workbook opens on Home, not on a plain spreadsheet grid. Gridlines, row and column headings, and sheet tabs are hidden. Staff move with the buttons at the top of each screen, enter records in the next empty row, and watch totals and balances work themselves out.

![Home screen with example records entered](screenshots/01-home.png)

The screen pictures in this README show example records entered into a copy of the workbook so each feature can be seen working. The delivered workbook starts with real records empty. Its separate Demo screen carries its own example business and never touches real records.

## See every screen

### Home

Home shows customers, total sales, money collected, money still owed, open tasks, quick action buttons, work that needs attention, and sales by month.

![Home](screenshots/01-home.png)

### Customers

Each customer row shows phone, email, area, type, total bought, total paid, balance owed, last sale, status, and notes. Search helps staff find a customer fast.

![Customers](screenshots/02-customers.png)

### Sales

Record the date, customer, item or service, quantity, price, and discount. Total, paid amount, balance, and payment standing calculate from the sale and its payments.

![Sales](screenshots/03-sales.png)

### Payments

Record money payment by payment. One sale can receive several payments on different dates and by different methods, and the customer and sale balances stay true.

![Payments](screenshots/04-payments.png)

### Tasks

Keep calls, deliveries, payment reminders, and other work in one list. Due dates, priority, status, and days left are shown, with overdue work marked clearly.

![Tasks](screenshots/05-tasks.png)

### Reports

Choose a period and see sales, money collected, number of sales, money still owed, payment standing counts, collected amounts by method, and sales by month.

![Reports](screenshots/06-reports.png)

### Receipt

Choose a sale ID on the Receipt screen and the receipt fills itself in with the business name, customer, item, total, paid amount, balance, and payment standing. Print with Ctrl and P together.

![Receipt](screenshots/07-receipt.png)

### Settings

Enter the business name, business type, currency, phone, email, address, and receipt footer once. The business name then leads Home and every receipt. Young Devs Ltd appears only as a small Powered by credit.

![Settings](screenshots/08-settings.png)

### Demo

The Demo screen shows Monrovia Office Supplies, a working example business with customers, sales, balances, and tasks. Use it to show the system to any client. Demo records stay apart from real records.

![Demo](screenshots/09-demo.png)

## What the system does

1. Customer records with automatic total bought, total paid, balance owed, and last sale.
2. Sales with quantity, price, discount, automatic total, balance, and payment standing.
3. A payments ledger for several dated payments on one sale.
4. Tasks with due dates, priority, status, days left, and overdue marking.
5. Reports for a chosen period, with payment method totals and monthly sales.
6. A receipt screen that fills itself from a chosen sale ID.
7. Dropdowns for customer type, payment method, priority, and status.
8. Room for 500 customers, 1,000 sales, 2,000 payments, and 500 tasks.
9. A separate Demo screen for client presentations.
10. Print areas and page setup prepared for each screen.

## Start using it

1. Download `young-devs-excel-crm.xlsx`.
2. Open it in Microsoft Excel or LibreOffice Calc.
3. Go to Settings and enter the business details.
4. Use the buttons at the top to move between screens.
5. Add customers first, then sales, then each payment when money arrives.
6. Open Receipt, choose a sale ID, and print with Ctrl and P together.

## Honest note about buttons and macros

This is an xlsx workbook with no macros. That means it opens without macro security warnings, and it also means there are no macro forms and no macro Save button.

Every visible button is a real working link. Navigation buttons open the named screen. Add customer, New sale, Record payment, and Add task jump to the next empty row for that record, and those targets move as records are added. Records are typed into the next empty row, and formulas update totals and balances. Printing uses Ctrl and P together.

A macro version with pop up forms and Save buttons is possible as a separate product. It would need a macro enabled file, and Excel would warn clients before macros run. This public version keeps the safer path: no macros, no warnings, and no fake buttons.

## Records and backup

Records live inside this workbook file on the business computer. Keep a copy in a safe place every week, such as a flash drive, an external drive, or email. If the computer is lost or damaged, the weekly copy protects the business records.

## Requirements

1. Microsoft Excel or LibreOffice Calc.
2. No internet connection for daily use after the file is downloaded.
3. A connected printer only when printed receipts or reports are needed.
4. Enough care to keep weekly copies of the workbook.

## Support

Young Devs Ltd can set this workbook up for a business, adjust lists and screens for a trade, train staff, or move the business to the offline CRM or a wider custom system when records outgrow Excel.

Visit [youngdevsofficial.com](https://youngdevsofficial.com) to contact Young Devs Ltd.

## Ownership

Copyright Young Devs Ltd. This repository is public so clients can inspect and evaluate the product. No licence is granted to copy, resell, redistribute, or claim this work as your own. Contact Young Devs Ltd for permission or a client installation.
