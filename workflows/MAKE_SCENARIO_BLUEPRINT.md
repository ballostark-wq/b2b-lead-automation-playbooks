# n8n Creator Hub & Make.com Submission Copy — Tier-1 Core Top 4 (v2.3.0)

## 1. n8n Creator Hub — Invoice & Bank Statement OCR ERP Reconciler (`ACT-028`)
- **Workflow File**: `n8n-invoice-bank-ocr-reconciler-workflow.json`
- **Title**: `Automate Invoice & Bank Statement OCR + 3-Way ERP Reconciliation via Apify to NetSuite / QuickBooks / Slack`
- **Categories**: `Finance & Accounting`, `Document Processing`, `AI`, `ERP`
- **Description**:
  Eliminates manual AP/AR data entry and bank-to-invoice matching. Accepts digital PDFs, tilted smartphone receipts, CSV/OFX/MT940 bank statements, runs automatic OpenCV deskew + dual-engine CPU OCR (`RapidOCR` + `Tesseract`), reconciles against open PO/bank entries, and routes matched vouchers to ERP/Sheets while alerting finance teams on discrepancies.
- **Actor Link**: [Invoice & Bank Statement OCR ERP Reconciler (`$15/1k` Digital · `$30/1k` OCR)](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler)

## 2. n8n Creator Hub — 7-ATS Batch Hiring Signals (`ACT-027`)
- **Workflow File**: `n8n-ats-7boards-hiring-signals-workflow.json`
- **Title**: `Monitor 500+ Companies Across 7 ATS Boards (Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Recruitee, Rippling) to Clay & HubSpot`
- **Categories**: `Sales`, `Lead Generation`, `Recruiting`, `AI`
- **Description**:
  Auto-detects ATS boards directly from company domains across all 7 major hiring platforms in one unified schema at **`$1.00 / 1,000 jobs`** (with `$0.00` charged for filtered-out rows). Captures salary bands (`$150k+`), remote flags, and GTM/AI hiring surges straight into Clay, HubSpot, or Slack.
- **Actor Link**: [7-ATS Hiring Signals Scraper (`$1.00/1k`)](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper)

## 3. Make.com Enterprise Finance & Procurement Blueprints (`ACT-014` & `ACT-015`)
- **Scenario A — cXML Ariba/Coupa 3-Way Match (`ACT-014`, `$65/1k`)**:
  1. **Webhook / S3 Watch**: Receives Ariba/Coupa cXML `OrderRequest` or `InvoiceDetailRequest` XML/ZIP.
  2. **HTTP Request (Apify Standby Synchronous)**: Calls [cXML Ariba & Coupa Procurement Bridge](https://apify.com/bifrost-data/cxml-ariba-coupa-procurement-bridge) for sub-second 3-way tolerance audit.
  3. **Router**: Posts approved vouchers to NetSuite/SAP; escalates variance exceptions to Slack.
- **Scenario B — SWIFT MT103 Advice PDF to CBPR+ `pacs.008` (`ACT-015`, `$60/1k`)**:
  1. **Gmail / Watch Attachments**: Captures incoming bank MT103 wire advice PDFs.
  2. **HTTP Request (Apify Standby Synchronous)**: Calls [SWIFT MT103 to CBPR+ pacs.008 Wire Bridge](https://apify.com/bifrost-data/swift-mt103-cbpr-pacs008-wire-bridge) to extract BIC/IBAN/UETR and emit ISO 20022 `pacs.008` XML.
  3. **ERP / Treasury Upsert**: Marks international customer invoices paid automatically.
