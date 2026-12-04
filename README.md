# B2B Finance, ERP Reconciliation & 7-ATS Hiring Automation Playbooks (n8n · Make · Clay · MCP)

Production-ready automation blueprints, synchronous **Standby HTTP / Remote Streamable MCP** webhooks, and zero-key API connectors for **AP/AR finance teams, bookkeepers, ERP integrators, and B2B revenue/recruiting teams**—powered by lightweight Apify Pay-Per-Event engines (`$0.00` for invalid or duplicate files, `LIMITED_PERMISSIONS`).

## Tier-1 Core Flagship Engines (Apify Store — Standby HTTP · Remote MCP Ready)

| Core Use Case & Buyer Workflow | Live Actor, Public Example Tasks & Open-Source CLI | Pay-Per-Event Price |
| :--- | :--- | :--- |
| **Invoice, Receipt & Bank Statement OCR to QuickBooks & Peppol (`ACT-028`)**<br>Digital PDFs, AES-256 encrypted bank e-Statements (`pdfPassword`), tilted receipts (`JPG`/`PNG`/`WebP`/`TIFF`/`HEIC`) & `.zip` batches → Deskewed local CPU OCR (`RapidOCR` + `Tesseract`) + EPC-QR decode → Exact `Decimal` line-item, VAT/IBAN `MOD-97` & multi-page running-balance guard → **5 simultaneous exports** (`quickbooks_csv`, `xero_csv`, `peppol_ubl_xml`, `facturx_cii_xml`, `ariba_cxml`) | [**Invoice, Receipt & Bank Statement OCR to QuickBooks & Peppol**](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler)<br>• [Invoice PDF & Receipt OCR to QuickBooks & Xero CSV](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler/examples/invoice-pdf-and-receipt-ocr-to-quickbooks-xero)<br>• [Bank Statement PDF to Balance-Verified CSV](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler/examples/bank-statement-pdf-to-balance-verified-csv)<br>• [PDF Invoice to Peppol UBL 2.1, Factur-X CII & Ariba cXML](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler/examples/pdf-invoice-to-peppol-ubl-and-facturx-xml)<br>• [Apache-2.0 Local CLI (`<= 25` pages/run free)](https://github.com/ballostark-wq/bifrost-fin-reconcile) | **`$15.00 / 1,000`** *(Digital)*<br>**`$30.00 / 1,000`** *(OCR)*<br>*(`$0` monthly min vs `$500/mo` SaaS)* |
| **7-ATS Enterprise Hiring Signals (`ACT-027`)**<br>Unified schema across **Greenhouse, Lever (US/EU), Ashby, SmartRecruiters, Workable, Recruitee & Rippling** — 500-company batch domain monitoring, annualized USD salary normalization (`$150k+`) & GTM/AI signals | [**7-ATS Hiring Signals Scraper (Greenhouse·Lever·Ashby·+4)**](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper)<br>• [AI & SaaS Engineers With $150k+ Salaries](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper/examples/ai-saas-startups-engineering-jobs-with-salaries)<br>• [B2B Companies Hiring AE & RevOps](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper/examples/b2b-companies-hiring-founding-ae-and-sales-leaders)<br>• [Remote Product, Design & Data (Last 7d)](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper/examples/remote-product-and-design-jobs-last-7-days) | **`$1.00 / 1,000`**<br>*(Undercuts 5-ATS peers)* |
| **cXML Ariba & Coupa 3-Way Match Bridge (`ACT-014`)**<br>Synchronous Standby HTTP (`POST /parse`, `POST /generate-invoice`) & Remote MCP (`/mcp`) cXML `OrderRequest` / `ShipNoticeRequest` / `InvoiceDetailRequest` parser, PO-ASN-Invoice 3-way match audit & `.xml`/`.zip` batch ingestion | [**cXML Ariba & Coupa Procurement Bridge**](https://apify.com/bifrost-data/cxml-ariba-coupa-procurement-bridge) | **`$65.00 / 1,000`**<br>*(35% below $100/1k)* |
| **SWIFT MT103 PDF & CBPR+ `pacs.008` Wire Bridge (`ACT-015`)**<br>Extracts wire advices directly from bank PDFs or raw FIN `{1:F01...}`, validates BIC/IBAN/UETR & converts to ISO 20022 CBPR+ `pacs.008.001.08` via Standby HTTP (`POST /convert`) & Remote MCP (`/mcp`) | [**SWIFT MT103 to CBPR+ pacs.008 Wire Bridge**](https://apify.com/bifrost-data/swift-mt103-cbpr-pacs008-wire-bridge) | **`$60.00 / 1,000`** |

## Included Automation Blueprints & MCP Manifest

- **`workflows/n8n-invoice-bank-ocr-reconciler-workflow.json`** *(`ACT-028` · Verified v1.0 Schema)*: Synchronous Standby HTTP (`POST /reconcile`) n8n workflow that ingests PDF/image invoices, receipts, or encrypted bank statements, verifies `Decimal` math (`records[0].math_reconciled == true`), and routes compiled QuickBooks/Xero/Peppol/Factur-X/cXML exports to ERP while alerting Slack on `$0.01+` discrepancies.
- **`workflows/n8n-ats-7boards-hiring-signals-workflow.json`** *(`ACT-027`)*: Weekly 500-company batch hiring-signal monitor across all 7 ATS platforms (`Greenhouse`, `Lever`, `Ashby`, `SmartRecruiters`, `Workable`, `Recruitee`, `Rippling`) forwarding `$140k+` AI/GTM hiring surges to Clay, HubSpot, or Slack.
- **`workflows/MAKE_SCENARIO_BLUEPRINT.md`**: Ready-to-use Make.com & n8n setup blueprints for all Core Top 4 engines.
- **`mcp/server.json`**: Official [Model Context Protocol Registry](https://github.com/modelcontextprotocol/registry) `server.json` manifest (`2025-12-11` schema) for connecting `ACT-028` via Streamable HTTP MCP.
- **`workflows/n8n-daily-b2b-leads-workflow.json`**: Multi-vertical B2B outbound feed template (YC, SAM.gov, FMCSA).

## Quickstart (Synchronous Standby HTTP · Raw Binary · Remote MCP)

### 1) `ACT-028` — Synchronous Standby Webhook (`POST /reconcile`)
```bash
curl -X POST "https://bifrost-data--invoice-bank-statement-ocr-erp-reconciler.apify.actor/reconcile" \
  -H "Authorization: Bearer $APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "documents": [
      {
        "fileUrl": "https://your-s3-bucket.s3.amazonaws.com/signed-invoice.pdf",
        "documentTypeHint": "auto"
      }
    ],
    "exportFormats": ["json", "quickbooks_csv", "xero_csv", "peppol_ubl_xml", "facturx_cii_xml", "ariba_cxml"],
    "strictMathReconciliation": true,
    "dedupeBySha256": true
  }'
```

**Zero-Base64 Direct Binary Upload** (ideal for Make.com / n8n HTTP modules):
```bash
curl -X POST "https://bifrost-data--invoice-bank-statement-ocr-erp-reconciler.apify.actor/reconcile?fileName=statement.pdf&documentTypeHint=bank_statement&exportFormats=json,quickbooks_csv,xero_csv" \
  -H "Authorization: Bearer $APIFY_API_TOKEN" \
  -H "Content-Type: application/pdf" \
  --data-binary "@./statement.pdf"
```

**Remote Streamable HTTP MCP (`POST /mcp` for Claude Desktop, Cursor & Copilot)**:
```json
{
  "mcpServers": {
    "bifrost-fin-reconcile": {
      "type": "streamable-http",
      "url": "https://bifrost-data--invoice-bank-statement-ocr-erp-reconciler.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

**Open-Source Local CLI (`Apache-2.0`, free offline up to 25 pages/run)**:
See [**`ballostark-wq/bifrost-fin-reconcile`**](https://github.com/ballostark-wq/bifrost-fin-reconcile) to test locally before scaling to unlimited cloud webhooks.

### 2) `ACT-027` — 7-ATS Batch Hiring Signals (`$1.00 / 1,000`)
```bash
curl -X POST "https://api.apify.com/v2/acts/bifrost-data~greenhouse-lever-ashby-hiring-signals-scraper/run-sync-get-dataset-items?token=$APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"company_domains":["stripe.com","anthropic.com","linear.app","ramp.com"],"min_salary_usd":150000,"max_items":250}'
```

## Live Sample Previews & Extended B2B Catalog (`bifrost-b2b-signals.pages.dev`)

- [SAM.gov Federal IT & Cybersecurity RFPs Sample (25+ Rows)](https://bifrost-b2b-signals.pages.dev/datasets/samgov-federal-it-cybersecurity-rfps/) · [Actor](https://apify.com/bifrost-data/samgov-federal-contracts-leads-scraper)
- [Actively Hiring YC AI & B2B Startups Sample (25+ Rows)](https://bifrost-b2b-signals.pages.dev/datasets/yc-actively-hiring-ai-b2b-startups/) · [Actor](https://apify.com/bifrost-data/ycombinator-startups-founders-hiring-scraper)
- [FMCSA Newly Registered For-Hire Carriers Sample (25+ Rows)](https://bifrost-b2b-signals.pages.dev/datasets/fmcsa-new-for-hire-trucking-carriers/) · [Actor](https://apify.com/bifrost-data/fmcsa-trucking-carrier-leads-scraper)
- [SF & NYC AI / Tech Luma Events & Organizers Sample (25+ Rows)](https://bifrost-b2b-signals.pages.dev/datasets/luma-sf-nyc-ai-tech-event-organizers/) · [Actor](https://apify.com/bifrost-data/luma-events-organizers-leads-scraper)
- [MICHELIN & Read-Only Resy Booking Tech Stack Sample (25+ Rows)](https://bifrost-b2b-signals.pages.dev/datasets/michelin-restaurants-booking-widget-leads/) · [Actor](https://apify.com/bifrost-data/resy-michelin-dining-availability-scraper)
- [2026 Compliant Voice AI & Cold Email Stack Benchmarks (80 Verified Rows)](https://bifrost-b2b-signals.pages.dev/ai-agents/)

## Pre-Outreach Compliance & Financial Enrichment (Remote MCP + x402)

Screen counterparties against **US Treasury OFAC SDN**, verify **GLEIF LEI parent hierarchies**, check **MX/SPF/DMARC domain deliverability**, or pull **US SEC EDGAR XBRL & Korea Customs HBM/Transformer export series** via [**Bifrost K-Finance & Sanctions MCP**](https://github.com/ballostark-wq/bifrost-kfinance-mcp) (`0/100` risk on [OX.Radar](https://www.ox.security/ox-radar/mcp/io-github-ballostark-wq-bifrost-kfinance-mcp/), live on [Superstables](https://www.superstables.com/s/bifrost-x402-production.up.railway.app)).
