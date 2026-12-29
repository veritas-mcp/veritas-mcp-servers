# Veritas MCP — Ready-to-Import `n8n` Workflow Templates

Every workflow below runs on Apify's **`$5.00/mo` Free Tier credit**, calls the hosted REST API (`run-sync-get-dataset-items`), and enables `onlyNewItems: true` delta deduplication so scheduled runs only process newly published records.

| File | Use Case | Target Actor |
|---|---|---|
| [`academic-literature-mcp.json`](./academic-literature-mcp.json) | Weekly new PubMed, Crossref & arXiv papers alert | [apify.com/veritas-mcp/academic-literature-mcp](https://apify.com/veritas-mcp/academic-literature-mcp) |
| [`seo-deliverability-audit-mcp.json`](./seo-deliverability-audit-mcp.json) | Scheduled sitemap, SEO & DMARC/SPF domain drift monitor | [apify.com/veritas-mcp/seo-deliverability-audit-mcp](https://apify.com/veritas-mcp/seo-deliverability-audit-mcp) |
| [`sec-edgar-mcp.json`](./sec-edgar-mcp.json) | Daily SEC Form 4 insider / Form D startup funding watcher | [apify.com/veritas-mcp/sec-edgar-mcp](https://apify.com/veritas-mcp/sec-edgar-mcp) |
| [`federal-contracts-watch-mcp.json`](./federal-contracts-watch-mcp.json) | Daily US federal contracts, Grants.gov & Federal Register alert | [apify.com/veritas-mcp/federal-contracts-watch-mcp](https://apify.com/veritas-mcp/federal-contracts-watch-mcp) |
| [`pdf-to-rag-markdown-extractor.json`](./pdf-to-rag-markdown-extractor.json) | Batch PDF to Markdown & RAG JSONL ingestion pipeline | [apify.com/veritas-mcp/pdf-to-rag-markdown-extractor](https://apify.com/veritas-mcp/pdf-to-rag-markdown-extractor) |

## How to Import

1. Open `n8n` → **Workflows** → **Import from File** and select any `.json` file above.
2. Set the `APIFY_TOKEN` environment variable (from Apify Console → `Settings` → `API & Integrations`).
3. Adjust your query/domain/URL input and activate the `Schedule Trigger`.
