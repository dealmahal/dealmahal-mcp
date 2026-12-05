# DealMahal MCP servers

Hiring data and PDF table extraction for AI agents. Connect Claude, ChatGPT, Cursor, VS Code or any MCP client to two ready-to-use remote MCP servers. There is nothing to install or host.

Both servers run on the official [Apify MCP server](https://mcp.apify.com). You sign in with your own Apify account, and you pay only for the results you get. A free Apify account works.

| Server | What your agent can do | MCP URL |
|---|---|---|
| **DealMahal Hiring Data** | Search live jobs from 11,000+ company career sites, list companies that are hiring now, and get salary benchmarks from published pay | `https://mcp.apify.com?tools=dealmahal/greenhouse-lever-ashby-jobs,dealmahal/companies-hiring-now,dealmahal/workable-jobs-api,dealmahal/personio-jobs-api,dealmahal/salary-benchmarks-from-job-postings` |
| **DealMahal PDF Table Extractor** | Turn the tables in PDFs, scanned pages and invoices into clean rows for Excel, CSV or JSON | `https://mcp.apify.com?tools=dealmahal/pdf-table-extractor` |

## Tools included

| Tool | What it returns | Price on the Apify free plan |
|---|---|---|
| [ATS Jobs Scraper API](https://apify.com/dealmahal/greenhouse-lever-ashby-jobs) | One record per open job: title, location, remote flag, seniority, published salary, apply link. Greenhouse, Lever, Ashby, Workable and Personio. | $2 per 1,000 jobs |
| [Companies Hiring Now](https://apify.com/dealmahal/companies-hiring-now) | One record per company that is hiring: website, matching open roles, top teams and locations, jobs posted in the last 7 and 30 days, hiring score | $0.01 per company |
| [Workable Jobs API](https://apify.com/dealmahal/workable-jobs-api) | Jobs from 5,000+ companies that hire through Workable | $1.50 per 1,000 jobs |
| [Personio Jobs API](https://apify.com/dealmahal/personio-jobs-api) | Jobs from career sites that run on Personio | $1.50 per 1,000 jobs |
| [Salary Data API](https://apify.com/dealmahal/salary-benchmarks-from-job-postings) | Salary ranges (low, median, high) by role and country, built only from pay that employers published, with sample size | $0.01 per benchmark |
| [PDF Table Extractor](https://apify.com/dealmahal/pdf-table-extractor) | Table rows from digital PDFs, scans and photos, plus invoice number, date, tax and total | $0.001 per digital page, $0.008 per scanned page |

Paid Apify plans get lower prices. Every jobs tool has a free `countOnly` preview, and the PDF tool has a free dry run. Failed runs and bad input are not charged.

## Free sample data (no sign-up)

| File | What it is |
|---|---|
| [us-salaries-from-job-postings-2026-12.csv](us-salaries-from-job-postings-2026-12.csv) | Pay benchmarks for 10 common US roles from 11,800 job postings that publish a yearly range (25th percentile, median, 75th percentile, postings, companies). Open jobs as of 5 Dec 2026. |
| [us-companies-hiring-now-2026-12-sample.csv](us-companies-hiring-now-2026-12-sample.csv) | The 100 US companies with the most open roles: careers page, website where known, jobs posted in the last 7 and 30 days, hiring score, top locations and teams. As of 5 Dec 2026. |

Method: midpoint of each published pay range, only postings that publish pay, at least 3 companies per row, duplicates merged, nothing estimated.

## Connect in 2 minutes

You need an Apify API token. Create a free account at [apify.com](https://apify.com), then copy the token from [Console > Settings > API & Integrations](https://console.apify.com/settings/integrations).

**Claude.ai, Claude Desktop and ChatGPT (custom connector):** add a custom connector and paste one of the MCP URLs above. You will be asked to sign in to Apify. No token copy is needed.

**Claude Code:**

```bash
claude mcp add --transport http dealmahal-hiring "https://mcp.apify.com?tools=dealmahal/greenhouse-lever-ashby-jobs,dealmahal/companies-hiring-now,dealmahal/workable-jobs-api,dealmahal/personio-jobs-api,dealmahal/salary-benchmarks-from-job-postings" --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

```bash
claude mcp add --transport http dealmahal-pdf "https://mcp.apify.com?tools=dealmahal/pdf-table-extractor" --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

**Cursor, VS Code, Windsurf and other clients** (JSON config):

```json
{
  "mcpServers": {
    "dealmahal-hiring": {
      "url": "https://mcp.apify.com?tools=dealmahal/greenhouse-lever-ashby-jobs,dealmahal/companies-hiring-now,dealmahal/workable-jobs-api,dealmahal/personio-jobs-api,dealmahal/salary-benchmarks-from-job-postings",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "dealmahal-pdf": {
      "url": "https://mcp.apify.com?tools=dealmahal/pdf-table-extractor",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

## Things to ask your agent

- "Get all open engineering jobs at Stripe, Notion and Airbnb with salaries."
- "Find remote data engineer jobs posted in the last 7 days."
- "Which AI companies are hiring the most right now?"
- "What do US companies pay a senior backend engineer, based on published salaries?"
- "Extract every table from this PDF and give me a CSV."
- "Read these 20 invoices and list invoice number, date, currency and total for each."

## Why use these instead of letting an agent browse

- **One index, many companies:** 300,000+ open jobs from 11,000+ companies answer in seconds. Browsing one careers page at a time cannot do that.
- **Fresh every night:** the busiest companies are read every night and every company at least every 2 days. Any company you name is read live.
- **Clean and honest data:** flat, documented fields, no duplicates, and salaries only where the employer published them. Nothing is estimated.
- **Legal sources only:** official public job-board feeds (Greenhouse, Lever, Ashby, Workable, Personio). No logins, no LinkedIn, no Indeed, no Workday.

## Responsible data

- The data comes from official public job feeds that companies publish for third parties.
- No personal data is returned. Recruiter names, emails and phone numbers are removed.
- DealMahal is not affiliated with Greenhouse, Lever, Ashby, Workable, Personio or Apify.
- Use the data for a legitimate purpose. Do not use it to train AI models where the source does not allow it.

## Contact

Questions or a missing company: dealmahal.official@gmail.com

This repository holds the MCP Registry listings (`server-hiring-data.json`, `server-pdf-tables.json`) for the official [MCP Registry](https://registry.modelcontextprotocol.io).
