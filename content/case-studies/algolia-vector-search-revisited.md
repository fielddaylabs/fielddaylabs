---
slug: algolia-vector-search-revisited
title: An offline semantic-search demo grounded in product copy
description: How Field Day Labs built a compact, article-ready search comparison with real embeddings, manufacturer-sourced product text, and precomputed results.
lede: Three queries describe a need without naming the product category. The applet shows what one embedding setup retrieves—and makes the evidence and limits visible.
year: "2026"
client: Algolia
category: Interactive demo + retrieval engineering
canonicalUrl: https://fieldday.dev/work/algolia-vector-search-revisited/
ctas:
  - label: Try the interactive demo
    href: https://www.authorscollective.org/applets/v1/vector-search-revisited-preview.html
  - label: Read the Authors Collective case study
    href: https://authorscollective.org/work/algolia-vector-search-revisited/
facts:
  - label: Catalog
    value: 20 real products from manufacturer listings
  - label: Embeddings
    value: OpenAI text-embedding-3-small, 1536 dimensions
  - label: Retrieval modes
    value: BM25, cosine similarity, and reciprocal-rank fusion
  - label: Runtime
    value: Static precomputed results; no browser model call
roles:
  - label: Client
    name: Algolia
    href: https://www.algolia.com/
    description: The company and technical audience for the article companion.
  - label: Editorial direction
    name: Authors Collective
    href: https://authorscollective.org/work/algolia-vector-search-revisited/
    description: The reader problem, article framing, and factual explanation of what the example does and does not establish.
  - label: Development partner
    name: Field Day Labs
    description: Product-source preparation, offline embeddings and rankings, the standalone applet, and its CMS-friendly embed.
---

## The implementation brief

The article asks where vector search helps, where it falls short, and why it does not remove the need for lexical precision or deterministic constraints. The companion needed to demonstrate one narrow capability with real model output while avoiding the look of a production benchmark.

We built a standalone JavaScript applet around a fixed catalog of 20 real products: 12 shoes and 8 chargers. It compares Keyword · BM25, Vector · cosine, and Hybrid · RRF rankings for the same selected query. A separate requirements control shows application filtering as its own policy layer.

## Product text and query design

Each product embedding uses its name, brand, category, description, facts, and a short manufacturer-sourced note. That last field matters: a ranking cannot retrieve a product feature the indexed text never says. Manufacturer pages describe, for example, the New Balance 1080v14 as Extra Soft and for all-day wear, the ASICS GEL-NIMBUS 27 as softly cushioned, and the Saucony Ride 18 as plush with all-day comfort.

Before generating the vectors, we fixed three paraphrased queries: sore feet after a long shift on hard floors; jarring steps after hours standing; and an unforgiving feel while walking on concrete. They avoid the terms “shoe” and “cushioning.” The wider preset set also includes brand, technical-specification, and exact-model queries.

## What the recorded run returned

For the three paraphrases, Vector placed 3, 2, and 3 of the three records with explicit manufacturer copy about soft or plush cushioning or all-day wear/comfort in its respective top fives. BM25 returned 0, 1, and 3 records. The third query already produces lexical matches, so the example does not claim vector search wins every time.

The product links expose the source copy behind the simple feature flag. No person rated the results: the count checks a declared text condition in manufacturer listings. It does not decide whether a result satisfies a shopper or predict how a shoe feels in use.

## Offline ranking and browser boundary

The generator sends the exact product and query text to the OpenAI embeddings endpoint during content preparation, then computes cosine similarities and all result lists. BM25 uses lowercase tokens, stop-word removal, and simple plural normalization. Hybrid ranking uses equal-weight reciprocal-rank fusion with `k=60`. The resulting artifact records model, dimensions, input text, scores, and query states.

The published applet bundles only the precomputed lists. It uses a classic script and Shadow DOM mount, so the host article can select a query and method without downloading vectors, calling an embedding API, or computing rankings in the browser. Product illustrations are original category drawings rather than product photography.

## Scope and limits

This is a small recorded comparison, not a vendor benchmark or a live Algolia search integration. The three queries and 20 records cannot establish general relevance quality, shopper preference, satisfaction, latency, or production performance. The rule-based feature count is deliberately narrower: it helps readers inspect whether the returned product pages contain the stated language.

## Keep exploring

[Try the interactive demo](https://www.authorscollective.org/applets/v1/vector-search-revisited-preview.html) or read the [Authors Collective case study](https://authorscollective.org/work/algolia-vector-search-revisited/) for the editorial approach. The linked feature statements come from [New Balance](https://www.newbalance.com/pd/fresh-foam-x-1080v14/M1080V14-47512-PMG-NA-PR.html), [ASICS](https://www.asics.com/ph/en-ph/gel-nimbus-27/p/1011B958-300.html), and [Saucony](https://www.saucony.com/UK/en_GB/ride-18/59943M.html).
