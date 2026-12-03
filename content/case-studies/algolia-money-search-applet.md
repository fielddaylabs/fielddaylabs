---
slug: algolia-money-search-applet
title: Turning a transaction prompt into a usable report
description: Field Day Labs built an article applet that turns a natural-language request into an editable Algolia transaction view over synthetic data.
lede: A bounded Agent Studio tool flow creates the first view; ordinary search keeps it editable, with the demo’s data and limits visible.
year: "2026"
client: Algolia
category: Interactive applet + search integration
canonicalUrl: https://fieldday.dev/work/algolia-money-search-applet/
ctas:
  - label: Read the Authors Collective case study
    href: https://authorscollective.org/work/algolia-money-search-applet/
  - label: Visit Field Day Labs
    href: https://fieldday.dev/
facts:
  - label: Dataset
    value: 194 fictional transactions
  - label: Example
    value: Eight Cancún trip transactions in August 2026
  - label: Filters
    value: Editable trip and date chips
  - label: Follow-up edits
    value: Algolia search only
roles:
  - label: Client
    name: Algolia
    href: https://www.algolia.com/
    description: The search and agent platform used by the article example.
  - label: Editorial partner
    name: Authors Collective
    href: https://authorscollective.org/work/algolia-money-search-applet/
    description: Article framing and reader-facing explanation of the demo.
  - label: Development
    name: Field Day Labs
    description: Applet architecture, Agent Studio integration, and bounded search adapter.
---

## A report, not a transcript

The sample request is “Show me the expenses for the Cancún trip in August.” The result is a compact view with a trip filter, an August date range, a match summary, and a chronological transaction table. The interface foregrounds the rows readers came to inspect instead of presenting a conversation transcript.

## Make each filter testable

The two chips represent different constraints. August sets the date range; Cancún selects records whose fixture membership identifies them as part of that trip. Together they return eight fictional transactions. The one-time Tally, Ho! Trip Pass sorts first. The displayed total is computed from integer cents in application code after checking the result set.

Removing the Cancún chip leaves August active and includes unrelated groceries, rent, and rail fare. Restoring the chip narrows the search again. Both edits use regular Algolia search and do not start another agent run.

## Keep retrieval bounded

The applet uses an existing pre-seeded `transactions` index in the Algolia dev-experience demo application. A fixed adapter accepts structured search inputs and constrains requests to that index; the browser does not choose an index or send provider query syntax. The Agent Studio agent selects supported view components, while the application validates the request, retrieves and sanitizes the records, verifies fixture membership, and computes any total. It does not call OpenAI directly.

The browser experience is a standalone, article-oriented JavaScript applet. Its native renderer owns the chips, summary, and table; agent output cannot provide markup, styles, executable code, or arbitrary links. An explicit non-AI fallback can run the same bounded search flow when the agent is unavailable. The prototype has been exercised locally; the public embed and the article CMS still need their publication checks.

## Keep the sample boundary clear

All 194 records are fictional, with dates from June through November 2026. Merchant names make the examples recognizable, but the charges, prices, dates, accounts, and billing arrangements are invented. The Tally, Ho! line is a one-time fictional trip charge, not a current product price.

This applet reads the pre-seeded index. It does not demonstrate the separate Neon/community-connector ingestion rehearsal or a proactive Command Center agent.

## Keep exploring

Read the [Authors Collective case study](https://authorscollective.org/work/algolia-money-search-applet/) for the article and reader experience.
