# Aditya Tarle

**PHP / Laravel Backend Developer** · Nashik, India · [LinkedIn](https://www.linkedin.com/in/aditya-tarle/)

I build APIs and business applications for inventory, purchasing and sales. My work on manufacturing systems shapes the questions I test in code. Can two orders claim the same stock? Can a draft journal change a financial report?

## [SmartStock](https://github.com/adityatarle/Smart-Inventory) · Laravel 12, PHP 8.2, MariaDB

SmartStock connects purchase receipts, warehouse stock, sales fulfilment and double-entry accounting.

**An example from the warehouse** — A shelf holds 10 units, and 7 are reserved for a customer. A stock issue for 3 units should succeed. An issue for 4 should fail, even though all 10 units are still on the shelf.

| Engineering question | Where to look |
| --- | --- |
| How does an order reserve stock? | [Reservation service](https://github.com/adityatarle/Smart-Inventory/blob/main/app/Services/StockReservationService.php) uses a database transaction and row locks. |
| What protects the 7 reserved units? | [Availability tests](https://github.com/adityatarle/Smart-Inventory/blob/main/tests/Feature/Phase512InventoryAtpTest.php) cover the exact limit and an issue that would consume reserved stock. |
| What happens if invoicing is retried? | [Invoice uniqueness tests](https://github.com/adityatarle/Smart-Inventory/blob/main/tests/Feature/Phase512InvoiceUniquenessTest.php) check the one-invoice-per-order rule. |
| Which entries affect the trial balance? | [Financial reporting tests](https://github.com/adityatarle/Smart-Inventory/blob/main/tests/Feature/Phase68FinancialReportingTest.php) check drafts, posted journals and reversals. |

<details>
<summary>Run the stock availability tests</summary>

After [setting up SmartStock](https://github.com/adityatarle/Smart-Inventory#setup), run this from the project root.

```bash
php vendor/bin/phpunit --filter Phase512InventoryAtpTest
```

The default SQLite suite checks the business rules. To verify MariaDB lock behavior, use two independent connections against a disposable MariaDB database. With 10 units available, two simultaneous requests for 7 units should produce one success and one rejection.

</details>

## Other work

- **[chatrag](https://github.com/adityatarle/chatrag)** · A Flask and LangChain API that retrieves passages from indexed documents to answer questions about their contents.
- **[ARIA frontend](https://github.com/adityatarle/Aria-frontend)** · I built the Next.js and TypeScript dashboard and connected it to the backend API so recruiters can track candidates, calls and follow-ups.

I also customize **ERPNext** with **Frappe** for manufacturing teams, including raw material alerts, bulk imports and invoice-linked dispatch.
