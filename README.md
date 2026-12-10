# PULSE-AI

**Pharmaceutical Unified Logistics & Supply Engine**

A responsive, self-contained research prototype for pharmaceutical inventory, traceability, and distribution operations. Designed around the needs of smaller pharmacies and distributors in Pakistan.

## Quick start

Open `index.html` in a modern browser. No installation, API key, server, or internet connection is required for the application itself. For a public demo, upload `index.html` to the root of a GitHub repository and enable GitHub Pages from the `main` branch, root folder.

## Working modules

| Module | Implemented behavior |
| --- | --- |
| Overview | Live inventory and sales totals, expiry and replenishment priorities, activity |
| Inventory | Product catalog, individual box register, filters, printable Code 39 labels, CSV export |
| Receive stock | Validated batch, expiry, supplier, purchase price, quantity and unique ID for every box |
| Billing | FEFO allocation, exact-code entry, stock validation, multi-line invoices, printable picking codes |
| Expiry | Expired, 30-day and 90-day stock views; expired items blocked from sales |
| Demand forecast | Transparent 30-day net sales baseline, lead time, safety buffer, minimum stock and reorder suggestion |
| Batch recalls | Local product/batch blocking, rejection of further receipts of recalled batches, affected invoice lookup |
| Purchase orders | Local order records, forecast-to-order prefill, received/cancelled status |
| Returns | Quantity checked against original invoice; returned stock quarantined rather than resold |
| Audit trail | Local event log for key operations |
| Data & settings | JSON and CSV exports, sample data reset, empty workspace |

## Demo walkthrough

1. Open Overview to see synthetic sample records.
2. Go to Inventory and add a product, or use an existing sample product.
3. Receive stock: enter a batch, future expiry, supplier, number of boxes and units per box. Print or note the generated box codes.
4. Open Billing. Select a product and quantity for first-expiry-first-out (FEFO) allocation or enter an exact box code. Complete the bill, then print the invoice to identify the boxes for picking.
5. Open Expiry monitoring and Batch recalls. Record a recall for a sample batch and confirm that its boxes are no longer eligible for billing.
6. Open Demand forecast, choose a supplier lead time and create a local order from a recommendation.
7. Record a return against an invoice. Returned units are not added back to available inventory.
8. Export a backup from Data & settings.

## Architecture

- `index.html`: responsive HTML, CSS and vanilla JavaScript; self-contained, no external dependencies. The `Core` module implements domain rules separately from rendering and browser persistence.
- `tests/core.test.cjs`: automated Node.js tests for domain rules. Run `node --test tests/core.test.cjs` with Node.js 18 or newer.
- Browser `localStorage` stores records per origin/browser profile. There is no remote server or shared database.

## Forecasting method

Net sales units (last 30 calendar days) = max(0, invoiced units minus recorded returns in the window).

Daily rate = net units / 30. Lead-time demand = ceil(daily rate × selected lead time). Safety stock = ceil(daily rate × 3 days). Reorder suggestion = max(0, max(minimum stock, lead-time demand + safety stock) − currently sellable stock).

This is a simple statistical baseline, **not** a trained machine learning or generative AI model. It does not account for seasonal/weather effects, supply disruptions, days out of stock, pending orders, or demand uncertainty. Recommendations are for manual review only.

## Data, safety and limitations

This is an early-stage prototype, not production-ready pharmaceutical software. Sample records are synthetic; no actual user adoption or download metrics are claimed. Data is stored locally and can be lost, edited or overwritten by browser activity. The audit trail is not tamper-proof. Do not enter personal health information, confidential records or secrets. No authentication, access control, multi-user synchronization, payment processing, tax calculations, external notifications, regulatory certification, or clinical guidance are provided. Code 39 labels use generated identifiers; physical scanner and printer compatibility should be validated before any real use. Expiry is interpreted as a date inclusive of the stated day; production rules require independent validation. Procurement and returns require physical confirmation; no external action is executed. JSON export is a backup for inspection; automatic restore/import is not included. Do not use this prototype to dispense or manage real medicines without appropriate engineering, regulatory and operational validation.

## Future roadmap

- Secure backend, transactional database and role-based access.
- Manufacturer, distributor, pharmacy and warehouse accounts and order integrations.
- AI-assisted analytics with validated historical/seasonal data and model evaluation.
- Human-supervised agents, alerts, stronger audit logs and automated testing.
- Pilot studies and independent safety, security and compliance review.

## License

MIT — see `LICENSE`. Publish only code and data you have the rights to release. Contributions and issues are welcome; please use synthetic data when reporting bugs.
