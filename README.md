# Veritas MCP — Zero-Proxy Cloud MCP Servers & B2B APIs

Five deterministic, `256 MB` pure-HTTPS **Model Context Protocol (MCP) servers, REST APIs, and `n8n` automation pipelines** hosted on Apify Cloud (`veritas-mcp`).

- **Zero residential proxies / zero headless browser bloat** — every server uses official public APIs or coordinate-level deterministic parsing on port 443.
- **Pay-Per-Event transparency** — try all 5 servers free with Apify's **`$5.00/mo` Free Tier credit** (250+ entry calls/month at `$0.02/call`).
- **Two instant connection modes** — 1-Click OAuth via Apify's hosted MCP gateway (`mcp.apify.com`) or instant zero-cold-start Edge Streamable-HTTP MCP gateway (`https://veritas-mcp.bypandotech.workers.dev/<server>/mcp` → Apify Standby `*.apify.actor/mcp`).

---

## Hosted Server Catalog

| Server | Best For | Entry Event | 1-Click OAuth URL (`mcp.apify.com`) | Edge MCP Gateway (`2ms` handshake) | Apify Store |
|---|---|---|---|---|---|
| **Academic Literature MCP** (`academic-literature-mcp`) | PubMed, Crossref & arXiv search, dedup, BibTeX/RIS/APA 7th citations & evidence matrices | `$0.02` | `https://mcp.apify.com?tools=veritas-mcp/academic-literature-mcp` | `https://veritas-mcp.bypandotech.workers.dev/academic-literature-mcp/mcp` | [Open Store](https://apify.com/veritas-mcp/academic-literature-mcp) |
| **SEO & DMARC/SPF Audit MCP** (`seo-deliverability-audit-mcp`) | XML/gzip sitemaps, bulk URL status, RDAP expiry, DNSSEC & MX/SPF/DMARC/DKIM/BIMI checks | `$0.02` | `https://mcp.apify.com?tools=veritas-mcp/seo-deliverability-audit-mcp` | `https://veritas-mcp.bypandotech.workers.dev/seo-deliverability-audit-mcp/mcp` | [Open Store](https://apify.com/veritas-mcp/seo-deliverability-audit-mcp) |
| **SEC EDGAR MCP** (`sec-edgar-mcp`) | 10-K/10-Q/8-K filings, normalized XBRL financials, Form 4 insider trades & Form D funding leads | `$0.03` | `https://mcp.apify.com?tools=veritas-mcp/sec-edgar-mcp` | `https://veritas-mcp.bypandotech.workers.dev/sec-edgar-mcp/mcp` | [Open Store](https://apify.com/veritas-mcp/sec-edgar-mcp) |
| **Federal Contracts & Grants.gov MCP** (`federal-contracts-watch-mcp`) | Daily delta monitor across USAspending.gov, Grants.gov & Federal Register notices | `$0.02` | `https://mcp.apify.com?tools=veritas-mcp/federal-contracts-watch-mcp` | `https://veritas-mcp.bypandotech.workers.dev/federal-contracts-watch-mcp/mcp` | [Open Store](https://apify.com/veritas-mcp/federal-contracts-watch-mcp) |
| **PDF to Markdown, Table & RAG MCP** (`pdf-to-rag-markdown-extractor`) | Multi-column PDF layout, table reconstruction & token-budget RAG chunks (JSONL) | `$0.02` | `https://mcp.apify.com?tools=veritas-mcp/pdf-to-rag-markdown-extractor` | `https://veritas-mcp.bypandotech.workers.dev/pdf-to-rag-markdown-extractor/mcp` | [Open Store](https://apify.com/veritas-mcp/pdf-to-rag-markdown-extractor) |

*(Direct Apify Standby endpoints remain available at `https://veritas-mcp--<server>.apify.actor/mcp` with `Authorization: Bearer <APIFY_TOKEN>`.)*

---

## Quick Setup (Claude Code, Cursor, Claude Desktop & Windsurf)

### Option A — Hosted Apify OAuth Gateway (No API Key Copy-Paste)

Use any single server (or combine all 5 into one endpoint):

```json
{
  "mcpServers": {
    "veritas-all": {
      "url": "https://mcp.apify.com?tools=veritas-mcp/academic-literature-mcp,veritas-mcp/seo-deliverability-audit-mcp,veritas-mcp/sec-edgar-mcp,veritas-mcp/federal-contracts-watch-mcp,veritas-mcp/pdf-to-rag-markdown-extractor"
    }
  }
}
```

### Option B — Edge Streamable-HTTP MCP Endpoint (Instant Discovery + Bearer Token Execution)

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

*(Direct Apify Standby URL `https://veritas-mcp--sec-edgar-mcp.apify.actor/mcp` also works identically. Get a free token with `$5.00/mo` credits in Apify Console → `Settings` → `API & Integrations`.)*

---

## Practical Guides & Tutorials

- **Claude / Cursor Financial Research**: [Zero-Hallucination SEC 10-K/10-Q Standalone Free Cash Flow & Form 4 Cluster-Buy Signals (2ms Remote MCP)](./tutorials/sec-edgar-xbrl-form4-claude-cursor-mcp.md)
- **`n8n` Deal-Flow Automation**: [Automate Daily SEC Form D Startup Funding Leads in `n8n` (Filtering Out VC & Hedge Fund SPVs)](./tutorials/sec-form-d-startup-funding-leads-n8n.md)

[![Glama SEC EDGAR MCP connector](https://glama.ai/mcp/connectors/io.github.veritas-mcp/sec-edgar-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.veritas-mcp/sec-edgar-mcp)

---

## Ready-to-Import `n8n` Workflows

See [`n8n-workflows/`](./n8n-workflows/README.md) for 5 pre-built scheduled/delta-watch `n8n` JSON templates (using `onlyNewItems` state deduplication so scheduled runs never re-process old records).

---

## Official MCP Registry Manifests

See `registry/<server-name>/server.json` for `2025-12-11` schema-compliant manifests pointing directly to each live Streamable-HTTP Standby `/mcp` endpoint.

---

## License & Support

- Runtime & documentation: **Veritas MCP** on Apify Store (`https://apify.com/veritas-mcp`)
- Bug reports & feature requests: open an issue on the corresponding Actor's Apify Store `Issues` tab (`<24h` SLA).
