# Free n8n B2B Lead Gen & AI Qualification Templates (Built-In Nodes Only)

Import-ready **n8n** workflow `.json` templates built strictly with **native built-in n8n nodes** (`Schedule Trigger`, `Set`, `HTTP Request`, `IF`, `Code`, `Switch`, `Limit`, `Basic LLM Chain + OpenAI`, `Structured Output Parser`, `Gmail Draft`, `Google Sheets`, `Slack`) — works on **both n8n Cloud and self-hosted n8n** with zero community plugins and zero scraping proxies.

Each upgraded 27-node pipeline includes:
- Centralized **Workflow Configuration** (`Set`) + **Slack Ops Error Alerting** (`continueErrorOutput`)
- Incremental deduplication (`onlyNew: true`) + deterministic **`0–100` Lead Scoring** & 3-way **`Switch`** priority routing (`High Priority`, `Standard`, `Low Fit`)
- Cost-capped **AI Qualification & Pitch Brief** (`Limit: 5` + `OpenAI` + `Structured Output Parser`) + review-first **Gmail Drafts** (never auto-sent)
- Deduplicated **Google Sheets CRM upsert** (`dedupKey`) + batched **Top-10 Slack Digest** (zero spam)

---

## Included Workflows

| # | Template JSON | Official n8n Library | Schedule | What It Automates | Powered By (Proxy-Free Apify Actor) | Typical Apify Cost (50 new) |
| :-: | :--- | :---: | :--- | :--- | :--- | :---: |
| **1** | [`01_daily_gov_tenders_grants_radar.json`](./01_daily_gov_tenders_grants_radar.json) | [Live on n8n.io](https://n8n.io/workflows/24611-track-new-government-tenders-and-grants-with-apify-google-sheets-and-slack/) | Weekdays `08:30 UTC` | Tracks newly announced tenders & grants across **6 official portals** (EU TED, UK Contracts Finder, UK FTS, France BOAMP, US Grants.gov, CanadaBuys), scores `0–100`, runs AI Go/No-Go briefs + Gmail drafts for hot bids, syncs Sheets & Slack digest | [Government Tenders & Grants Scraper](https://apify.com/slvan/global-public-tenders-grants) | `~$0.11` |
| **2** | [`02_podcast_host_email_sponsor_pipeline.json`](./02_podcast_host_email_sponsor_pipeline.json) | Coming soon | Mondays `09:00 UTC` | Finds **active** podcasts via Apple Podcasts + live RSS, filters generic network/hosting inboxes (Megaphone, Anchor), scores sponsor/guest fit, drafts AI outreach in Gmail + Sheets & Slack digest | [Podcast Scraper & Host Email Finder](https://apify.com/slvan/podcast-host-email-finder) | `~$0.125` |
| **3** | [`03_substack_newsletters_sponsor_leads.json`](./03_substack_newsletters_sponsor_leads.json) | Coming soon | Tuesdays `09:00 UTC` | Pulls **Bestsellers & Rising** newsletters across 35 Substack categories with subscriber scale tiers, cadence, engagement, opt-in `/about` + apex site emails, AI sponsor briefs + Gmail drafts, Sheets & Slack digest | [Substack Scraper — Newsletters & Leads](https://apify.com/slvan/substack-newsletters-creator-leads) | `~$0.09` *(+ `$0.0015`/domain only if new contact found)* |

> **Free to test:** New Apify accounts include free monthly platform credits (no proxies required — every Actor runs directly on official/public endpoints at `512 MB`).

---

## 2-Minute Quick Start

1. Download any `.json` file from this repository (click the file → **Raw** → Save) — or import Template 1 directly from the [official n8n Template Library](https://n8n.io/workflows/24611-track-new-government-tenders-and-grants-with-apify-google-sheets-and-slack/).
2. In n8n, open **Workflows → Create workflow → `⋯` → Import from file**.
3. Open **Workflow Configuration** and edit your keywords/categories, thresholds, company brief, Google Sheet ID, and Slack channel ID.
4. Connect credentials:
   - **Apify API Token (HTTP Bearer Auth)** from [Apify Console → Settings → API & Integrations](https://console.apify.com/account/integrations)
   - **OpenAI API** (capped at 5 high-priority items/run by `Limit High-Priority Batch`)
   - **Google Sheets OAuth2**, **Slack API**, and optional **Gmail OAuth2** (creates review-first drafts only)
5. Click **Execute workflow** via **Manual Test Trigger** to verify end-to-end, then toggle **Active**.

---

## More Proxy-Free Data Actors (Same Built-In HTTP Pattern)

All 7 Actors share the same synchronous HTTP endpoint (`POST https://api.apify.com/v2/acts/slvan~<actor-slug>/run-sync-get-dataset-items?memory=512`), `onlyNew` incremental monitoring, and Pay-Per-Event pricing:

| Actor | Best For | Apify Store Link |
| :--- | :--- | :--- |
| **Shopify Partners Directory Scraper** | 4,250+ verified Shopify agencies (Select–Platinum), direct emails & client store domains | https://apify.com/slvan/shopify-partners-directory-scraper |
| **Remote Jobs Scraper & Aggregator** | 10 remote job boards deduplicated with USD annual salaries & B2B hiring leads | https://apify.com/slvan/remote-jobs-aggregator |
| **Podcast Scraper & Host Email Finder** | Active podcast host emails, sponsor cues & guest-pitch signals | https://apify.com/slvan/podcast-host-email-finder |
| **arXiv, PubMed & Academic Papers Scraper** | 5 scholarly APIs (arXiv, PubMed, Europe PMC, CrossRef, bioRxiv), OA PDFs & PI emails | https://apify.com/slvan/academic-papers-author-leads |
| **Government Tenders & Grants Scraper** | 6 official EU/UK/US/FR/CA government procurement & grant APIs + buyer emails | https://apify.com/slvan/global-public-tenders-grants |
| **Luma (lu.ma) Events & Hosts Scraper** | Upcoming global AI, Tech & Crypto events across 87 hubs + host/organizer emails | https://apify.com/slvan/luma-events-organizers-scraper |
| **Substack Scraper — Newsletters & Leads** | 35 Substack category leaderboards, peer recommendations, posts mode & creator emails | https://apify.com/slvan/substack-newsletters-creator-leads |

Full catalog: **https://apify.com/slvan**

## License

MIT — free to fork, adapt, and use in personal or client n8n workflows.
