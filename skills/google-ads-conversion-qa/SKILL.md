---
name: google-ads-conversion-qa
description: Diagnose inaccurate or missing Google Ads conversions, duplicate actions, tracking lag, and poor lead quality.
license: MIT
---

# Google Ads conversion tracking QA

Use authorized read-only reports or user-provided data. Work at the minimum account and date scope. Never change live settings, spend money, download unnecessary customer data or claim to have run a query you did not run. If evidence is incomplete, label what is inferred and request only the smallest useful export.

- Inventory conversion actions by source, outcome, primary/secondary status, goal membership, count method, value and currency. Verify campaign goal overrides and custom goals before claiming what bidding optimizes. Separate the Google Ads Conversions and All conversions columns.
- Check whether the same event is counted twice across the native tag and an analytics import. Compare order or lead counts in aggregate against the source of truth with equivalent windows, currency, attribution and counting rules. Do not request raw identifiers or upload customer records. A mismatch alone is not a duplicate.
- For lead gen, separate raw form fills from qualified leads or sales. For ecommerce, check transaction deduplication, transaction value and currency, refunds or cancellations, and test versus real orders. Do not assume more tracked events means better bidding signals.
- Check tag diagnostics and import status, and isolate immature conversion windows before blaming campaign performance. Distinguish interaction-date from conversion-date reporting.
- Return a conversion-action table, suspected failure point, safe evidence to collect and what should not be changed until measurement is trusted. Do not modify tags or goals.
