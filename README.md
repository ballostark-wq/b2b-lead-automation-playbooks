# B2B Finance, ERP Reconciliation & 7-ATS Hiring Automation Playbooks (n8n · Make · Clay · MCP)

Production-ready automation blueprints, synchronous **Standby HTTP / Remote MCP** webhooks, and zero-key API connectors for **AP/AR finance teams, ERP integrators, and B2B revenue/recruiting teams**—powered by lightweight Apify Pay-Per-Event engines (`$0.00` for filtered-out rows, `LIMITED_PERMISSIONS`).

## Tier-1 Core Flagship Engines (Apify Store — Standby HTTP · MCP Ready)

| Core Use Case & Buyer Workflow | Live Actor & Direct Public Example Tasks | Pay-Per-Event Price |
| :--- | :--- | :--- |
| **Invoice & Bank Statement OCR + ERP 3-Way Reconciler (`ACT-028`)**<br>PDF/JPG/PNG/CSV/OFX/MT940 → Deskewed dual-engine OCR (`RapidOCR` + `Tesseract`), PO/Invoice/Bank matching & NetSuite/QuickBooks/Xero/SAP export (`512MB` Standby HTTP + MCP) | [**Invoice & Bank Statement OCR ERP Reconciler**](https://apify.com/bifrost-data/invoice-bank-statement-ocr-erp-reconciler) | **`$15.00 / 1,000`** *(Digital)*<br>**`$30.00 / 1,000`** *(OCR)* |
| **7-ATS Enterprise Hiring Signals (`ACT-027`)**<br>Unified schema across **Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Recruitee & Rippling** — 500-company batch domain monitoring, `$150k+` salaries & GTM/AI signals | [**7-ATS Hiring Signals Scraper (Greenhouse·Lever·Ashby·+4)**](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper)<br>• [AI & SaaS Engineers With $150k+ Salaries](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper/examples/ai-saas-startups-engineering-jobs-with-salaries)<br>• [B2B Companies Hiring AE & RevOps](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper/examples/b2b-companies-hiring-founding-ae-and-sales-leaders)<br>• [Remote Product, Design & Data (Last 7d)](https://apify.com/bifrost-data/greenhouse-lever-ashby-hiring-signals-scraper/examples/remote-product-and-design-jobs-last-7-days) | **`$1.00 / 1,000`**<br>*(Undercuts 5-ATS peers)* |
| **cXML Ariba & Coupa 3-Way Match Bridge (`ACT-014`)**<br>Synchronous Standby HTTP/MCP cXML `OrderRequest` / `InvoiceDetailRequest` parser, PO-GR-Invoice 3-way tolerance audit & S3/URL/ZIP batch ingestion | [**cXML Ariba & Coupa Procurement Bridge**](https://apify.com/bifrost-data/cxml-ariba-coupa-procurement-bridge) | **`$65.00 / 1,000`**<br>*(35% below $100/1k)* |
| **SWIFT MT103 PDF & CBPR+ `pacs.008` Wire Bridge (`ACT-015`)**<br>Extracts wire advices directly from bank PDFs or raw FIN `{1:F01...}`, validates BIC/IBAN/UETR & converts to ISO 20022 CBPR+ `pacs.008` via Standby HTTP/MCP | [**SWIFT MT103 to CBPR+ pacs.008 Wire Bridge**](https://apify.com/bifrost-data/swift-mt103-cbpr-pacs008-wire-bridge) | **`$60.00 / 1,000`** |

## Included n8n & Make Automation Blueprints

- **`workflows/n8n-invoice-bank-ocr-reconciler-workflow.json`** *(NEW · `ACT-028`)*: Synchronous Standby HTTP webhook workflow that ingests incoming vendor invoice PDFs/receipts + bank statements, reconciles them against ERP open items, and routes matched vs. exception rows to Google Sheets / Slack.
- **`workflows/n8n-ats-7boards-hiring-signals-workflow.json`** *(NEW · `ACT-027`)*: Weekly 500-company batch hiring-signal monitor across all 7 ATS platforms (`Greenhouse`, `Lever`, `Ashby`, `SmartRecruiters`, `Workable`, `Recruitee`, `Rippling`) forwarding `$150k+` AI/GTM hiring surges to Clay, HubSpot, or Slack.
- **`workflows/MAKE_SCENARIO_BLUEPRINT.md`**: Ready-to-use Make.com & n8n Creator Hub setup blueprints for all Core Top 4 actors.
- **`workflows/n8n-daily-b2b-leads-workflow.json`**: Legacy multi-vertical B2B outbound feed template (YC, SAM.gov, FMCSA).

## Quickstart (Synchronous HTTP / cURL)

### 1) `ACT-027` — 7-ATS Batch Hiring Signals (`$1.00 / 1,000`)
```bash
curl -X POST "https://api.apify.com/v2/acts/bifrost-data~greenhouse-lever-ashby-hiring-signals-scraper/run-sync-get-dataset-items?token=$APIFY_API_TOKEN"   -H "Content-Type: application/json"   -d '{"company_domains":["stripe.com","anthropic.com","linear.app","ramp.com"],"min_salary_usd":150000,"max_items":250}'
```

### 2) `ACT-028` — Invoice & Bank Statement OCR Reconciler (`$15–$30 / 1,000`)
```bash
curl -X POST "https://api.apify.com/v2/acts/bifrost-data~invoice-bank-statement-ocr-erp-reconciler/run-sync-get-dataset-items?token=$APIFY_API_TOKEN"   -H "Content-Type: application/json"   -d '{"erp_target":"netsuite","enable_ocr":true,"reconcile_tolerance_usd":0.05,"documents":[{"filename":"invoice_demo.pdf","url":"https://example.com/sample-invoice.pdf"}]}'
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
