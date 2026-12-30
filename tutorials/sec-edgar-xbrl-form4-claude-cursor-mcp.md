# Zero-Hallucination SEC 10-K/10-Q Standalone Free Cash Flow & Form 4 Cluster-Buy Signals in Claude & Cursor (2ms Remote MCP)

Asking an LLM to recall Apple's quarterly Free Cash Flow or executive insider trades from memory produces confident hallucinations. Even naive SEC EDGAR scripts routinely fail on **three classic SEC quirks**:

1. **Cumulative `10-Q` Cash Flows (6M/9M YTD Trap)**: SEC XBRL `companyfacts` reports operating cash flow and CapEx cumulatively in Q2 and Q3. Dividing or reading raw values inflates quarterly FCF by **2×–3×**.
2. **XSLT Viewer Prefix Trap (`xslF345X06/`)**: In `submissions/CIK*.json`, Form 4 `primaryDocument` paths often include an `xslF345X06/` prefix that returns rendered **HTML** instead of raw `<ownershipDocument>` **XML**.
3. **Rule `10b5-1` Noise**: Most executive sales are pre-arranged automatic diversification plans. Blending them with discretionary open-market sales hides real conviction signals.

Here is how to connect **Claude Code, Cursor, Windsurf, or Claude Desktop** to a hosted, zero-proxy **SEC EDGAR MCP server** that solves all three deterministically in `256 MB` RAM — with a **`2ms` global edge handshake** and **100–165 free runs/month** on Apify's `$5.00/mo` Free Tier (no credit card required).

---

## 10-Second Setup

1. Create a free Apify account (`$5.00/mo` free credits included) and copy your token from **Apify Console → `Settings` → `API & Integrations`**.
2. Add this server block to your MCP client config (`claude_desktop_config.json`, `.cursor/mcp.json`, or Claude Code MCP settings):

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

- **Prefer 1-Click OAuth (no token copy-paste)?** Use `https://mcp.apify.com?tools=veritas-mcp/sec-edgar-mcp`.
- **Direct Apify Standby URL**: `https://veritas-mcp--sec-edgar-mcp.apify.actor/mcp`.
- **Glama Verified Listing**: [glama.ai/mcp/connectors/io.github.veritas-mcp/sec-edgar-mcp](https://glama.ai/mcp/connectors/io.github.veritas-mcp/sec-edgar-mcp) (`Healthy` · 4 tools)
- **Store Docs & Pricing**: [apify.com/veritas-mcp/sec-edgar-mcp](https://apify.com/veritas-mcp/sec-edgar-mcp)

---

## 3 Copy-Paste Financial Research Prompts

### 1. Standalone Quarterly Free Cash Flow & Margin Audit
> *"Use `extract_xbrl_financials` for `NVDA` (`periodType: "both"`, `annualPeriods: 4`, `quarterlyPeriods: 8`). Show standalone quarterly revenue, YoY %, gross margin, operating margin, derived standalone Free Cash Flow, and net cash in a clean Markdown table."*

### 2. Executive Insider Conviction vs. Rule `10b5-1` Sales
> *"Run `analyze_insider_form4` for `META` (`maxFilings: 20`, `daysBack: 180`). Separate Rule 10b5-1 scheduled sales from discretionary sales and tell me whether a 30-day multi-insider cluster buy occurred."*

### 3. Cross-Check Filings + Fundamentals in One Chain
> *"Call `search_company_filings` with `identifier: "MSFT"`, `forms: ["10-K", "10-Q", "8-K"]`, `limit: 10`, then call `extract_xbrl_financials` for `MSFT` to explain the latest quarter's margin expansion with exact SEC filing links."*

---

## What It Returns (Example Output Schema)

| Period | Form | Revenue | YoY | Gross % | Op. Margin | Diluted EPS | Derived Standalone FCF |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| FY2025 | `10-K` | `$416.2B` | `+6.4%` | `46.9%` | `32.0%` | `$7.46` | `$98.8B` |
| Q3 FY2025 | `10-Q` | `$94.0B` | `+9.6%` | `46.5%` | `30.0%` | `$1.57` | `$24.4B` |

*(Illustrative output schema preview — live runs fetch directly from official `www.sec.gov`, `data.sec.gov`, and `efts.sec.gov` endpoints with polite `< 8 req/s` rate limiting and zero LLM estimation.)*

---

## Transparent Pay-Per-Event Pricing

- `search-company-filings` *(Primary)*: `$0.03` / call (~**166 free calls/mo**)
- `analyze-insider-form4`: `$0.04` / company (~**125 free scans/mo**)
- `extract-xbrl-financials`: `$0.05` / company (~**100 free models/mo**)
- `scan-form-d-funding`: `$0.05` / batch up to 15 startups (~**100 free batches/mo**)
- Automatic **10%–30% volume discounts** for Bronze/Silver/Gold Apify tiers. `$0` charged on failed or empty lookups.

*Informational financial data only — not investment advice.*
