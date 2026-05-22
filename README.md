# SEO Analytics Dashboard

A live SEO and performance reporting dashboard with a sales lead generation pipeline, built with PHP, HTML, and MSSQL, automatically updated weekly via n8n automation workflows.

## What it does

Displays a comprehensive SEO report for a target domain, updated every Monday at 06:00. A separate on-demand pipeline scrapes and extracts sales leads based on location and profession. All data is fetched, parsed, and pushed to the dashboard via a backend PHP API.

## Dashboard Sections

- **Lighthouse Scores** — Performance, Accessibility, Best Practices, SEO
- **Core Web Vitals** — FCP, LCP, TBT, CLS
- **Technical Health** — Crawlability, HTTPS, meta description, mobile viewport
- **Domain Authority** — Domain rank, organic traffic, keyword count, traffic value
- **Traffic Trend** — 6-month organic traffic history
- **Keyword Rankings** — Tracked keywords with volume, CPC, competition, monthly delta
- **Keyword Opportunities** — Untapped keywords not currently targeted
- **Backlink Profile** — Total backlinks, referring domains, dofollow ratio
- **Competitor Analysis** — Side-by-side domain comparison
- **AI Visibility** — Checks whether major LLMs mention the target domain
- **Sales Leads** — Scraped leads by state, city, and profession

## Workflows

### 1. `seo_dashboard_workflow.json` — Weekly SEO Update
Runs every Monday at 06:00 (also triggerable via webhook or manual execution). Fetches data in parallel from multiple sources and POSTs to the dashboard API.

**Data sources:**
- Google PageSpeed API → Lighthouse scores & Core Web Vitals
- Firecrawl → Technical health & page metadata → AI-generated business overview
- DataForSEO → Keywords, SERP rankings, domain rank, traffic history, backlinks, competitor analysis, link gap, keyword opportunities
- OpenAI / LLaMA / Gemma → AI brand visibility check (simulates LLM responses to industry queries)

### 2. `leads_workflow.json` — Sales Lead Generation
Triggered via an n8n form. Takes State, City, and Profession as inputs, scrapes Yellow Pages results using Firecrawl, extracts structured lead data using an AI information extractor, and outputs to both the dashboard and a Google Sheet.

**Fields extracted per lead:** Company name, phone number, website, address

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP + MSSQL
- **Automation:** n8n (self-hosted)
- **APIs:** Google PageSpeed, Firecrawl, DataForSEO, OpenAI-compatible LLMs
- **Storage:** Google Sheets (leads backup)

## Setup

1. Configure your database credentials in the PHP backend
2. Replace all `YOUR_*` placeholders in both workflow JSON files with your actual values:
   - `YOUR_TARGET_DOMAIN.com` — the domain you're tracking
   - `YOUR_DASHBOARD_URL` — your dashboard's base URL
   - `YOUR_DASHBOARD_API_KEY` — your PHP API key
   - `YOUR_GOOGLE_PAGESPEED_API_KEY` — Google PageSpeed API key
   - `YOUR_FIRECRAWL_API_KEY` — Firecrawl API key
   - `YOUR_DATAFORSEO_CREDENTIAL_*` — DataForSEO credentials
   - `YOUR_OPENAI_CREDENTIAL_*` — OpenAI-compatible API credentials
   - `YOUR_GOOGLE_SHEETS_CREDENTIAL_*` — Google Sheets OAuth2 credentials
   - `YOUR_GOOGLE_SHEET_ID` — leads backup sheet ID
   - `YOUR_KEYWORD_*` — your target and seed keywords
   - `YOUR_COMPETITOR_*.com` — competitor domains
   - `YOUR_BRAND_NAME` / `YOUR_PRODUCTS` — for LLM visibility check
3. Import both workflow JSON files into your n8n instance
4. Activate the weekly schedule trigger
