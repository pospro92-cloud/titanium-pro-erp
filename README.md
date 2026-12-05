# Titanium Pro

Titanium Pro is a line of offline desktop business systems, one application for each type of business. Each product runs on the machine it is installed on, keeps its data in a local SQLite database, and works without an internet connection.

Built by Mohamed Adel Ibrahim.

## Products

| Product | For |
| --- | --- |
| Titanium Accountant | Accounting practices and accounting offices |
| Titanium Restaurant | Restaurants |
| Titanium POS | Retail point of sale |
| Titanium Pharmacy | Pharmacies |
| Titanium Beauty Center | Beauty centres and salons |
| Titanium Clinic | Clinics |
| Titanium HR | Human resources |

All seven are built on a shared core, adapted to how each kind of business works.

## Titanium Accountant

Titanium Accountant v5.0.0 is the most complete product in the line: a double-entry accounting system for accounting practices, built to run a whole practice from one desktop application - several client companies, their books, their tax filings and the practice's own work, in one place.

Everything posts to the same ledger: invoices, vouchers, cheques, inventory, fixed assets, payroll, approvals and the financial statements.

![Titanium Accountant dashboard](docs/2-titanium-accountant-redacted.png)

### 1. Entry and documents

Dashboard with KPI summaries, a collapsible sidebar (F8), Arabic and English, dark and light themes. Quick entry for repeated daily transactions, and a split entry screen with two modes: invoices and receivables, or free multi-line journal entries. Invoices can be captured from images, PDF and Excel with a dual engine - Gemini Vision and a local Python OCR (Tesseract Arabic and English, ZATCA QR decoding) - which matches items and suppliers or customers automatically. Journal lines link to customers, suppliers and cost centres, and cheque details entered with a voucher post into the cheque portfolio. Drafts and rejected entries can be reopened, edited and resubmitted.

### 2. Sales, purchases, tax and e-invoicing

Sales, purchase and return invoices with credit, cash, bank and partial payment. Tax compliance follows the entity's country: Saudi Arabia (ZATCA Phase 2), Egypt (ETA), UAE (FTA VAT 201) and Qatar (GTA), including CSR/ECDSA and TLV QR for ZATCA and the official ETA integration. A VAT return screen summarises the return by tax rate and country.

### 3. Cash, banks and cheques

Receipt and payment vouchers tied to a cash box, a bank account or a party, synchronised to the statement and the bank reconciliation. A cheque and promissory note portfolio tracks incoming and outgoing instruments with due-date alerts and a full double-entry lifecycle: deposited for collection, collected to bank or cash, outgoing cheque paid, bounced with the party balance restored, cancelled through approval. Bank commissions post to the ledger and show in the reconciliation. The bank reconciliation imports MT940, OFX and QIF statements, suggests matches, and produces a reconciliation statement.

### 4. Customers, suppliers, partners and payroll

Detailed party statements listing credit, cash, bank and partial invoices with their line detail, vouchers, cheques and manual entries, with click-through to each document, and bulk import from Excel. Partner capital and profit distribution. Payroll runs with Saudi WPS (Mudad) requirements and payroll taxes.

### 5. Inventory, fixed assets and cost centres

Multiple warehouses with transfers between them, multiple units, weighted average and FIFO valuation, Excel product import, and stock count adjustments posted to dedicated shortage and surplus accounts through the approval queue. A fixed asset register with periodic depreciation and disposal with gain or loss. Cost centres and projects.

### 6. Control, reporting and audit

General journal with filtering, rejection reasons, edit and resubmit, and reversal requests. Three-stage approval - draft, under review, approved and posted or rejected - under flexible, hybrid or strict policies, including segregation of duties. A change-request queue protects sensitive records. Multi-level chart of accounts with hierarchical balance roll-up and ledger statements. Budgets with variance reports and a warn-or-block limit check before posting. The four financial statements, plus an auditor screen that scores the integrity of the books, with Excel export, printing and amount in words. Fiscal year closing with retained earnings, and FX rate management with IAS 21 revaluation of foreign currency balances.

### 7. Practice management

Several client companies managed from one interface, with data and permission isolation and a practice portfolio report. A compliance calendar and task list, time tracking and contract profitability. A client portal for receiving and reviewing client documents and linking them to entries. User roles (admin, accountant, cashier, auditor, viewer) with per-screen permissions, an audit log, backups, and import of external SQLite databases. A LAN server mode for multi-user work on a local network.

## Technology

- Electron desktop application
- TypeScript and Vite frontend
- Node.js backend, with Python for the OCR and document work
- SQLite local database
- Tesseract OCR for Arabic and English
- Gemini Vision for invoice capture
- Express and Socket.IO for LAN multi-user mode
- Multi-stage Docker build for the Node + Python runtime

## Repository contents

This repository is a showcase: what the product line is, what Titanium Accountant does, and a screenshot of it running. The application source code is not published here.

## Docker

`docker/Dockerfile` is the multi-stage build for the runtime image. The first stage compiles the TypeScript and Vite frontend bundle. The second stage prepares a Debian image with Node 20, Python 3 and the production modules, and rebuilds SQLite for Linux.
