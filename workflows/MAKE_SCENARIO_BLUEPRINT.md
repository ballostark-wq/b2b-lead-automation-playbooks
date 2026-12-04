# n8n Creator Hub, Make.com & MCP Directory Blueprints — Tier-1 Core Top 4 (v2.4.0)

## 1. n8n Creator Hub — Invoice, Receipt & Bank Statement OCR to QuickBooks & Peppol (`ACT-028`)
- **Workflow File**: `n8n-invoice-bank-ocr-reconciler-workflow.json`
- **Title**: `Automate Invoice, Receipt & Bank Statement OCR + Decimal Math Audit to QuickBooks, Xero, Peppol XML & Slack`
- **Categories**: `Finance & Accounting`, `Document Processing`, `AI`, `ERP`
- **Standby HTTP Endpoint**: `POST https://bifrost-data--invoice-bank-statement-ocr-erp-reconciler.apify.actor/reconcile`
- **Remote MCP Endpoint**: `POST https://bifrost-data--invoice-bank-statement-ocr-erp-reconciler.apify.actor/mcp`
- **Verified Request Payload Schema (`input_schema.json` v1)**:
```json
{
  "documents": [
    {
      "fileUrl": "https://your-s3-bucket.s3.amazonaws.com/signed-invoice.pdf",
      "pdfPassword": null,
      "documentTypeHint": "auto"
    }
  ],
  "exportFormats": ["json", "quickbooks_csv", "xero_csv", "peppol_ubl_xml", "facturx_cii_xml", "ariba_cxml"],
  "strictMathReconciliation": true,
  "dedupeBySha256": true,
  "quickbooksCsvColumns": "4_column",
  "includeInlineExports": true
}
```
- **Description**:
  Eliminates manual AP/AR data entry and silent OCR digit errors. Accepts digital PDFs, AES-256 encrypted bank e-Statements (`pdfPassword`), tilted smartphone receipts (`JPG`/`PNG`/`WebP`/`TIFF`/`HEIC`), and `.zip` batch archives. Runs automatic OpenCV deskew + dual-engine local CPU OCR (`RapidOCR` + `Tesseract`) + SEPA EPC-QR decoding, verifies exact `Decimal` line-item equations (`qty * unit_price == line_total`), EU VAT / IBAN `MOD-97-10` checksums, and continuous multi-page bank running balances (`prev_balance - debit + credit == printed_balance`), and routes verified QuickBooks CSV, Xero CSV, Peppol BIS 3.0 UBL 2.1 XML, Factur-X 1.07 CII XML, and SAP Ariba cXML (`records[0].math_reconciled == true`) to ERP while alerting Slack on `$0.01+` discrepancies (`DISCREPANCY_FLAGGED`). Duplicate SHA-256 uploads and invalid/encrypted files without a password are skipped at `$0.00`.
- **Actor Link**: [Invoice, Receipt & Bank Statement OCR to QuickBooks & Peppol (`$15/1k` Digital · `$30/1k` OCR)](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler)
- **Open-Source 25-Page Local CLI**: [`ballostark-wq/bifrost-fin-reconcile`](https://github.com/ballostark-wq/bifrost-fin-reconcile)

## 2. Make.com Blueprint — Gmail Attachment to Math-Verified QuickBooks, Xero & Peppol (`ACT-028`)
1. **Gmail — Watch Emails**: Filter `has:attachment (invoice OR receipt OR statement) filename:(pdf OR jpg OR png OR zip)`.
2. **HTTP — Make a Request (Apify Standby Synchronous)**:
   - **URL**: `https://bifrost-data--invoice-bank-statement-ocr-erp-reconciler.apify.actor/reconcile`
   - **Method**: `POST`
   - **Headers**: `Authorization: Bearer YOUR_APIFY_API_TOKEN`, `Content-Type: application/json`
   - **Body**:
     ```json
     {
       "documents": [
         {
           "fileName": "{{1.attachments[].fileName}}",
           "base64Data": "{{base64(1.attachments[].data)}}",
           "documentTypeHint": "auto"
         }
       ],
       "exportFormats": ["json", "quickbooks_csv", "xero_csv", "peppol_ubl_xml", "facturx_cii_xml", "ariba_cxml"],
       "strictMathReconciliation": true,
       "dedupeBySha256": true
     }
     ```
3. **Router**:
   - **Route 1 (`{{2.data.records[1].math_reconciled}} == true`)**: Import `{{2.data.records[1].inline_exports.quickbooks_csv}}` / `xero_csv` / `peppol_ubl_xml` into QuickBooks Online, Xero, NetSuite, or Google Drive.
   - **Route 2 (`{{2.data.records[1].math_reconciled}} == false`)**: Send Slack exception alert with `{{2.data.records[1].document_number}}` and `{{2.data.records[1].discrepancy_rows}}`.

## 3. n8n Creator Hub — 7-ATS Batch Hiring Signals (`ACT-027`)
- **Workflow File**: `n8n-ats-7boards-hiring-signals-workflow.json`
- **Title**: `Monitor 500+ Companies Across 7 ATS Boards (Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Recruitee, Rippling) to Clay & HubSpot`
- **Categories**: `Sales`, `Lead Generation`, `Recruiting`, `AI`
- **Description**:
  Auto-detects ATS boards directly from company domains across all 7 major hiring platforms in one unified schema at **`$1.00 / 1,000 jobs`** (with `$0.00` charged for filtered-out rows). Normalizes multi-currency compensation to annualized USD (`salary_min_usd`, `salary_max_usd`), tags remote roles, and streams GTM/AI hiring surges straight into Clay, HubSpot, or Slack.
- **Actor Link**: [7-ATS Hiring Signals Scraper (`$1.00/1k`)](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper)

## 4. Make.com Enterprise Finance & Procurement Blueprints (`ACT-014` & `ACT-015`)
- **Scenario A — cXML Ariba/Coupa 3-Way Match (`ACT-014`, `$65/1k`)**:
  1. **Webhook / S3 Watch**: Receives Ariba/Coupa cXML `OrderRequest`, `ShipNoticeRequest`, or `InvoiceDetailRequest` XML/ZIP.
  2. **HTTP Request (Apify Standby Synchronous)**: `POST https://bifrost-data--cxml-ariba-coupa-procurement-bridge.apify.actor/parse` for sub-second 3-way tolerance audit (`MATCHED_3WAY`, `PRICE_VARIANCE`, `QTY_VARIANCE`, `DUPLICATE_INVOICE`).
  3. **Router**: Posts approved `flattened_lines_csv` vouchers to NetSuite/SAP; escalates variance exceptions to Slack.
- **Scenario B — SWIFT MT103 Advice PDF to CBPR+ `pacs.008` (`ACT-015`, `$60/1k`)**:
  1. **Gmail / Watch Attachments**: Captures incoming bank MT103 wire advice PDFs.
  2. **HTTP Request (Apify Standby Synchronous)**: `POST https://bifrost-data--swift-mt103-cbpr-pacs008-wire-bridge.apify.actor/convert` (`Content-Type: application/pdf` or JSON) to extract BIC/IBAN/UETR, verify `cbpr_valid`, and emit ISO 20022 `pacs.008.001.08` XML.
  3. **ERP / Treasury Upsert**: Marks international customer invoices paid automatically.
