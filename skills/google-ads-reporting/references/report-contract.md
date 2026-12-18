# Google Ads reporting contract

Start with two complete equal periods in the customer account time zone. Select a customer ID, not a manager account; retain ISO currency and reporting time zone. Prefer a campaign totals query with ID, name, channel type, status and spend, impressions, clicks, conversions and conversion value. Validate version-specific resource, fields and segment compatibility using the [official field reference](https://developers.google.com/google-ads/api/fields/) for the connected version. Select one date interval at a time. Avoid requiring an API client if the user's export suffices.

Illustrative totals query (replace dates; confirm supported fields against the client's API version):
```sql
SELECT campaign.id, campaign.name, campaign.advertising_channel_type,
       metrics.impressions, metrics.clicks, metrics.cost_micros,
       metrics.conversions, metrics.conversions_value
FROM campaign
WHERE segments.date BETWEEN '2026-11-01' AND '2026-11-14'
```

- Prefer integer micros for cost input and convert to the account currency before calculating. Conversion value is not cost micros; label the source unit. Divide sums to compute cost per conversion, return on ad spend and click-through rate. For a zero or unavailable denominator show N/A. Preserve fractional attributed conversions. Use the same reporting date semantics in both periods.
- Search terms, assets, listing groups, campaign-day and conversion actions can each introduce a different grain. Build separate queries for diagnosis and never add them to campaign totals. Avoid non-additive metrics such as impression share across rows without common scope. Report suppressed queries and incomplete pages separately.
- Reconcile campaign spend and conversion totals to an unsegmented control query. A discrepancy may reflect differences in filters, goals, windows, attribution or reporting delay, not lost data. Do not silently combine account currencies. Map quality pipeline or sales outcomes only from an authorized aggregate.
- Show customer label with identifiers redacted unless needed, precise window and scope, data timestamp, primary conversion actions, metrics and caveats. If using screenshots, distinguish reported values from recomputed values.

References: [GAQL overview](https://developers.google.com/google-ads/api/docs/query/overview), [primary vs. secondary actions](https://support.google.com/google-ads/answer/11461796), [search terms and reporting limits](https://support.google.com/google-ads/answer/2472708).
