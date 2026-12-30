# Automate Daily SEC Form D Startup Funding Leads in `n8n` (Filtering Out VC & Hedge Fund SPVs)

SEC Form D filings are one of the highest-signal public feeds for **freshly funded US startups** — often days or weeks before press releases hit Crunchbase or TechCrunch.

The problem: raw Form D feeds are **heavily polluted by pooled investment funds** (VC fundraises, feeder vehicles, real-estate syndicates, and hedge-fund LP SPVs claiming `3C.1` / `3C.7` exemptions). If you pipe raw EFTS alerts into Slack or HubSpot, 70%+ of your leads are investment funds instead of operating startups.

This guide shows how to build a **daily zero-duplicate startup lead pipeline in `n8n`** in under 2 minutes using the free `$5.00/mo` Apify credit tier (**100 free Form D batches/month**, no credit card required).

---

## Step 1: Test the Filtered API in 5 Seconds (`cURL`)

Replace `YOUR_APIFY_TOKEN` with your free token from **Apify Console → `Settings` → `API & Integrations`**:

```bash
curl -X POST "https://api.apify.com/v2/acts/veritas-mcp~sec-edgar-mcp/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "scan_form_d_funding",
    "query": "artificial intelligence",
    "excludePooledFunds": true,
    "minOfferingUsd": 1000000,
    "limit": 10
  }'
```

What happens under the hood:
- Searches official SEC EFTS `D` / `D/A` private placements;
- Strips `xslFormDX01/` viewer prefixes to parse raw `<edgarSubmission>` XML;
- Excludes pooled investment funds (`isPooledFund`, `3C`, `3C.1`, `3C.7`) when `excludePooledFunds: true`;
- Extracts **issuer name, state, industry group, Rule `506(b)`/`506(c)`, offering/sold USD, investor count, executives/directors, and placement agents**.

---

## Step 2: Import the Ready-Made 4-Node `n8n` Workflow

1. Download [`n8n-workflows/sec-edgar-mcp.json`](../n8n-workflows/sec-edgar-mcp.json) from this repository.
2. In `n8n`, go to **Workflows → Import from File** and select `sec-edgar-mcp.json`.
3. Set your `APIFY_TOKEN` credential/environment variable and set the HTTP Request body to:

```json
{
  "action": "scan_form_d_funding",
  "query": "artificial intelligence",
  "excludePooledFunds": true,
  "minOfferingUsd": 1000000,
  "limit": 15,
  "onlyNewItems": true,
  "stateKey": "form-d-ai-daily"
}
```

### Why `onlyNewItems: true` Matters
On daily scheduled runs, the Actor stores seen filing accession IDs in your named Apify Key-Value Store (`stateKey: "form-d-ai-daily"`). Only **brand-new startup filings** are pushed to your downstream Slack, HubSpot, Airtable, or Google Sheets node — zero duplicate CRM records and zero extra database to host.

---

## Step 3: Optional — Pair with AI Agents via Remote MCP

Want Claude or Cursor to research a newly flagged Form D sector or check public peers? Connect the same Actor as a `2ms` edge MCP server:

```json
{
  "mcpServers": {
    "sec-edgar": {
      "url": "https://veritas-mcp.bypandotech.workers.dev/sec-edgar-mcp/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

- **Store Page & Docs**: [apify.com/veritas-mcp/sec-edgar-mcp](https://apify.com/veritas-mcp/sec-edgar-mcp)
- **Glama Verified Listing**: [glama.ai/mcp/connectors/io.github.veritas-mcp/sec-edgar-mcp](https://glama.ai/mcp/connectors/io.github.veritas-mcp/sec-edgar-mcp)
- **Pricing**: `$0.05` / Form D batch (up to 15 parsed filings) — **~100 free batches/month** with Apify's `$5.00/mo` free credits. `$0` charged on empty scans.
