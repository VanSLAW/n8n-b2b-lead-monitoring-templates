# Free n8n B2B Lead Gen & Monitoring Templates (No Community Nodes Required)

Import-ready **n8n** workflow `.json` templates using **only built-in n8n nodes** (`Schedule Trigger`, `HTTP Request`, `IF`, `Set`, `Google Sheets`, `Code`, `Slack`) — works on **both n8n Cloud and self-hosted n8n** with zero plugin installation and zero scraping proxies.

Each template uses incremental deduplication (`onlyNew: true`) + Google Sheets `appendOrUpdate` on `dedupKey`, so scheduled runs only log, alert, and pay for **brand-new** records.

---

## Included Workflows

| # | Template JSON | Schedule | What It Automates | Powered By (Proxy-Free Apify Actor) | Typical Cost (50 new items) |
| :-: | :--- | :--- | :--- | :--- | :---: |
| **1** | [`01_daily_gov_tenders_grants_radar.json`](./01_daily_gov_tenders_grants_radar.json) | Weekdays `08:30 UTC` | Tracks newly announced tenders & grants across **6 official portals** (EU TED, UK Contracts Finder, UK Find a Tender, France BOAMP, US Grants.gov, CanadaBuys) with USD budgets, deadline countdowns & verified buyer emails → Google Sheets + 1 Slack digest | [Global Public Tenders & Grants Finder](https://apify.com/slvan/global-public-tenders-grants) | `~$0.11` |
| **2** | [`02_podcast_host_email_sponsor_pipeline.json`](./02_podcast_host_email_sponsor_pipeline.json) | Mondays `09:00 UTC` | Finds **active** podcasts by niche/keyword, parses live RSS feeds, prioritizes **show-specific contact emails** over generic network inboxes, flags sponsor & guest-pitch signals → Google Sheets + 1 Slack digest | [Podcast Host Email & Sponsor Finder](https://apify.com/slvan/podcast-host-email-finder) | `~$0.125` |
| **3** | [`03_substack_newsletters_sponsor_leads.json`](./03_substack_newsletters_sponsor_leads.json) | Tuesdays `09:00 UTC` | Pulls **Bestsellers & Rising** newsletters across 35 Substack categories with subscriber scale tiers, USD annual pricing, cadence, avg likes, sponsor cues & opt-in `/about` + website emails → Google Sheets + 1 Slack digest | [Substack Newsletters & Creator Leads](https://apify.com/slvan/substack-newsletters-creator-leads) | `~$0.09` *(+ `$0.0015`/domain only if new contact found)* |

> **Free to test:** New Apify accounts include free monthly platform credits (no proxies required — every Actor runs directly on official/public endpoints at `512 MB`).

---

## 2-Minute Quick Start

1. Download any `.json` file from this repository (click the file → **Raw** → Save).
2. In your n8n workspace, open **Workflows → Create workflow → `⋯` → Import from file**.
3. Open the **HTTP Request** node and add an **HTTP Bearer Auth** credential using your personal API token from [Apify Console → Settings → API & Integrations](https://console.apify.com/account/integrations).
4. Connect your **Google Sheets** document (matching column `dedupKey`) and **Slack** channel (or delete either branch if you only need one destination).
5. Edit the JSON filter parameters inside the HTTP Request node (`queries`, `searchTerms`, `categories`, `countries`, `minSubscribers`, `maxItems`), click **Execute workflow** to test, then toggle **Active**.

---

## More Proxy-Free Data Actors (Easy to Swap Into the Same Template)

All 7 Actors share the same synchronous HTTP pattern (`POST https://api.apify.com/v2/acts/slvan~<actor-slug>/run-sync-get-dataset-items?memory=512`), `onlyNew` incremental monitoring, and transparent Pay-Per-Event pricing:

| Actor | Best For | Apify Store Link |
| :--- | :--- | :--- |
| **Shopify Partners Directory Scraper** | 4,250+ verified Shopify agencies (Select–Platinum), direct emails & client store domains | https://apify.com/slvan/shopify-partners-directory-scraper |
| **Remote Jobs Aggregator** | 9 remote job boards deduplicated with USD annual salaries & B2B hiring leads | https://apify.com/slvan/remote-jobs-aggregator |
| **Podcast Host Email & Sponsor Finder** | Active podcast host emails, sponsor cues & guest-pitch signals | https://apify.com/slvan/podcast-host-email-finder |
| **Academic Papers & Author Email Finder** | 5 scholarly APIs (arXiv, PubMed, Europe PMC, CrossRef, bioRxiv), OA PDFs & PI emails | https://apify.com/slvan/academic-papers-author-leads |
| **Global Public Tenders & Grants Finder** | 6 official EU/UK/US/FR/CA government procurement & grant APIs + buyer emails | https://apify.com/slvan/global-public-tenders-grants |
| **Luma Events & Organizers Scraper** | Upcoming global AI, Tech & Crypto events across 87 cities + organizer outreach leads | https://apify.com/slvan/luma-events-organizers-scraper |
| **Substack Newsletters & Creator Leads** | 35 Substack category leaderboards, peer recommendations, posts mode & creator emails | https://apify.com/slvan/substack-newsletters-creator-leads |

Full catalog: **https://apify.com/slvan**

## License

MIT — free to fork, adapt, and use in personal or client n8n workflows.
