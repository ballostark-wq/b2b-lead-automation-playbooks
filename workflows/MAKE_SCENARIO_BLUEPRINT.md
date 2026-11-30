# n8n Creator Hub & Make.com Scenario Submission Copy (Zero-CS Static Seeding)

## 1. n8n Creator Hub Submission (`https://creators.n8n.io` / `https://n8n.io/workflows`)

- **Workflow File to Upload**: `n8n-daily-b2b-leads-workflow.json`
- **Title**: `Automated B2B Lead Signals (YC Startups, SAM.gov RFPs & FMCSA Fleets) via Apify to Clay / HubSpot & Slack`
- **Categories**: `Sales`, `Lead Generation`, `Marketing`, `AI`
- **Description**:

Automates a zero-maintenance weekday B2B outbound feed from high-intent public signals—newly funded **Y Combinator startups**, active **SAM.gov federal RFPs**, and Day-1 **FMCSA Authorized-For-Hire motor carriers**—straight into **Clay, HubSpot, Google Sheets, or Slack** without fragile browser scrapers or expiring government API keys.

### Supported B2B Lead Feeds (Swap Actor Slug in 1 Click)
- [YC Startups, Founders & Hiring Signals (`$2.80/1k`)](https://apify.com/bifrost-data/ycombinator-startups-founders-hiring-scraper)
- [SAM.gov Federal Contracts, Set-Asides & Officer Emails (`$2.00/1k`)](https://apify.com/bifrost-data/samgov-federal-contracts-leads-scraper)
- [FMCSA New Trucking Carriers, Officers & E.164 Phones (`$2.60/1k`)](https://apify.com/bifrost-data/fmcsa-trucking-carrier-leads-scraper)
- [Luma (`lu.ma`) Tech Events & Organizer Social Leads (`$2.00/1k`)](https://apify.com/bifrost-data/luma-events-organizers-leads-scraper)
- [Read-Only Resy & MICHELIN Restaurant Tech Stack Leads (`$3.20/1k`)](https://apify.com/bifrost-data/resy-michelin-dining-availability-scraper)

### Setup in 3 Minutes
1. Create a free Apify account (`$5/month` free credit included) and copy your `APIFY_API_TOKEN`.
2. In the **Fetch Verified B2B Leads (Apify)** HTTP Request node, configure Header Auth (`Authorization: Bearer YOUR_APIFY_TOKEN`).
3. Set `CRM_OR_CLAY_WEBHOOK_URL` to your Clay table webhook, HubSpot endpoint, or Slack incoming webhook and activate the weekday 08:00 schedule.

## 2. Make.com Scenario Blueprint (`https://www.make.com/en/templates`)

- **Scenario Title**: `Sync Daily FMCSA New Trucking Authorities, SAM.gov Bids & Luma Event Hosts to Google Sheets / HubSpot`
- **4-Module Blueprint**:
  1. **Schedule Trigger**: Weekdays at `07:30` local time.
  2. **Apify — Run a Task (Synchronous)**: Select any pre-built Public Example Task:
     - Trucking Insurance / Factoring / ELD: `bifrost-data/daily-new-usdot-for-hire-trucking-leads-with-email`
     - GovCon IT & Set-Aside Bids: `bifrost-data/find-federal-it-cybersecurity-rfps-with-contacts`
     - Startup Outbound & Recruiting: `bifrost-data/actively-hiring-yc-ai-b2b-startups-with-founders`
     - Event Sponsorship & DevRel: `bifrost-data/san-francisco-nyc-ai-tech-events-and-host-leads`
     - Hospitality SaaS & Michelin Leads: `bifrost-data/michelin-booking-widget-b2b-leads`
  3. **Apify — Get Dataset Items + Iterator**: Streams verified JSON rows (`$0.00` charge for filtered-out records).
  4. **HubSpot / Google Sheets / GoHighLevel**: Upserts by unique key (`dot_number`, `notice_id`, `company_domain`, `event_api_id`, or `venue_key`).
