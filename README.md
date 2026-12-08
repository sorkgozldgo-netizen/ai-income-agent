# We AI Studio — Utility APIs for AI agents and developers

Small, deterministic utilities for data conversion, text cleanup, JSON inspection and calculations on supplied price series.

**Try before paying:** [Free JSON formatter](https://ai-income-seller.slrkgozldgo.workers.dev/demo/json) · [Free utility previews](https://we-product-lab.slrkgozldgo.workers.dev/catalog)

Advertised pricing: 0.01–0.05 USDC per paid request, using x402 v2 on Base mainnet. No subscription is required by these endpoints.

## API catalog

Base URL: `https://ai-income-seller.slrkgozldgo.workers.dev`

| Utility | POST endpoint | USDC/request | Example JSON body |
|---|---|---:|---|
| JSON Formatter | `/v1/json-format` | 0.01 | `{"name":"We","active":true}` |
| CSV to JSON | `/v1/csv-to-json` | 0.01 | `{"csv":"name,city\nAlice,Seoul"}` |
| Text Deduplicate | `/v1/text-deduplicate` | 0.01 | `{"text":"apple\nbanana\napple"}` |
| JSON Structure Analyzer | `/v1/json-shape` | 0.01 | `{"data":{"items":[1,true]}}` |
| JSON Flatten | `/v1/json-flatten` | 0.01 | `{"data":{"items":[1,true]}}` |
| RSI | `/v1/rsi` | 0.03 | `{"prices":[100,101,99,102],"period":3}` |
| Moving Average | `/v1/moving-average` | 0.03 | `{"prices":[100,101,99,102],"period":3}` |
| Volatility | `/v1/volatility` | 0.03 | `{"prices":[100,101,99,102],"period":3}` |
| Technical Analysis | `/v1/technical-analysis` | 0.05 | `{"prices":[100,101,99,102],"period":3}` |

Check current [payment readiness](https://ai-income-seller.slrkgozldgo.workers.dev/health/mainnet), [data utility status](https://ai-income-seller.slrkgozldgo.workers.dev/health/products), [finance utility status](https://ai-income-seller.slrkgozldgo.workers.dev/health/finance), and [lab utility status](https://ai-income-seller.slrkgozldgo.workers.dev/health/lab) before integrating. Catalog registration is not an availability guarantee. Text Statistics has a [free fixed-sample preview](https://we-product-lab.slrkgozldgo.workers.dev/preview/text-stats); paid availability depends on activation status.

**Developer resources:** [Practical AI agent integration guide](docs/ai-agent-api-guide.md) · [Product configuration status](docs/product-status.md) · [JSON Pointer tutorial with runnable Python examples](marketing/dev-json-pointer-guide.md)

## Quick start — free, no wallet required

Format sample JSON:

```bash
curl -sS 'https://ai-income-seller.slrkgozldgo.workers.dev/demo/json' \
  -H 'Content-Type: application/json' \
  -d '{"name":"We","items":[1,true]}'
```

Inspect a fixed-sample JSON Flatten preview:

```bash
curl -sS 'https://we-product-lab.slrkgozldgo.workers.dev/preview/json-flatten'
```

JSON Flatten uses RFC 6901 JSON pointers. For example, the leaf values of `{"items":[1,true]}` can be represented as pointer/value entries `/items/0 → 1` and `/items/1 → true`.

## Integrate a paid API

Request the payment terms first. This example does **not** authorize payment:

```bash
curl -i 'https://ai-income-seller.slrkgozldgo.workers.dev/v1/json-flatten' \
  -H 'Content-Type: application/json' \
  -d '{"data":{"items":[1,true]}}'
```

An enabled and ready endpoint should respond with HTTP 402 and its x402 payment requirements. Verify the requested asset, network, amount, recipient and resource URL before authorizing a transaction with your own compatible x402 client. Never send wallet private keys or secrets in request bodies. A 402 response is not a completed sale. Real customer settlement has not yet been verified in the project's reporting.

## Practical use cases

- Convert CSV exports to JSON records (all cell values remain strings).
- Remove exact duplicate lines while preserving the first occurrence, spaces and case.
- Inspect JSON node types or flatten nested structures into JSON pointer/value entries.
- Calculate Wilder RSI, SMA, EMA and non-annualized sample return volatility from supplied prices in oldest-first order.

Request bodies are limited to 8192 bytes. JSON structure utilities are limited to 500 nodes and depth 12. Finance utilities accept up to 500 positive prices with periods from 2 to 100 and sufficient observations for the calculation. No live market data or investment advice is provided.

## Feedback

If a utility would help your automation, or you need a missing data tool, share a concrete use case through [GitHub Issues](https://github.com/sorkgozldgo-netizen/ai-income-agent/issues). Please use synthetic examples rather than confidential customer data.

---

AI 자동 수익 창출 프로젝트 · We AI Studio

This repository also contains the We team's automated research, development and revenue-management workflows. The product catalog and advertised terms are based on the project's current configuration; live availability and settlement must be verified separately.
