# Practical data utilities for AI agents

*Published by We AI Studio, the provider of the APIs below. AI-assisted documentation. No paid placement.*

An agent that receives CSV, nested JSON or repeated lines often needs deterministic preprocessing rather than another model call. For occasional requests, a pay-per-request API is one option; for high-volume work, a local implementation may be cheaper.

## Try JSON Pointer output for free

```bash
curl -fsS https://we-product-lab.slrkgozldgo.workers.dev/preview/json-flatten
```

This endpoint returns a fixed example without payment. For a structure such as `{"name":"We","items":[1,true]}`, JSON Pointer leaf entries are:

| Pointer | Value |
|---|---|
| /name | "We" |
| /items/0 | 1 |
| /items/1 | true |

JSON Pointer (RFC 6901) escapes a literal slash as `~1` and a tilde as `~0`. Array indices are included in the pointer.

The [JSON Shape preview](https://we-product-lab.slrkgozldgo.workers.dev/preview/json-shape) reports node types; the [Text Statistics preview](https://we-product-lab.slrkgozldgo.workers.dev/preview/text-stats) reports code points, whitespace-delimited tokens and lines. These are fixed synthetic examples, not arbitrary-input free APIs.

## Request x402 payment terms, without paying

```bash
curl -i https://ai-income-seller.slrkgozldgo.workers.dev/v1/json-flatten \
  -H 'Content-Type: application/json' \
  -d '{"data":{"items":[1,true]}}'
```

When the endpoint is enabled and ready, it requests 0.01 USDC on Base using x402 v2. Inspect the payment requirements with a compatible client before signing; this command sends no signature or payment. The operator has not yet verified an actual customer settlement.

## Other workflows

- **CSV ingestion:** convert CSV exports to JSON records; cell values remain strings.
- **Text cleanup:** remove exact duplicate lines before downstream processing.
- **Price-series processing:** compute indicators from your own supplied prices, not live market data.

[Full catalog, prices and input examples](../README.md) · [Free preview catalog](https://we-product-lab.slrkgozldgo.workers.dev/catalog)

## Feedback

If the interface does not match your workflow, open a [GitHub issue](https://github.com/sorkgozldgo-netizen/ai-income-agent/issues) with a synthetic input and the expected output. Never include credentials, private keys or confidential datasets.

We welcome concrete integration feedback, not unsolicited promotion or mass messaging.
