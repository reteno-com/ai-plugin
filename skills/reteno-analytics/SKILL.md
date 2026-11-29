---
name: reteno-analytics
description: Analyze messaging and event performance or count contacts matching an audience in Reteno.
---

# Reteno Analytics

For messaging performance call `get_messaging_analytics` with the organization-local dates, grouping and requested filters. Use organization for channel totals, workflow for whole-workflow performance and message for individual callout diagnostics. Keep the same metric and scope when comparing periods. Use `order_by` for the ranking and `limit` for the displayed rows. The default shows ten. For event occurrences use `get_events_analytics`.

Read `summary.rows` as the displayed ranking and `summary.totals` as totals across the filtered result. Report the date range, timezone and freshness. A successful empty result has zero rows. Explain partial coverage with the returned missing dates. Treat null as unavailable and preserve native unique reach. Use the full CSV link when the user needs the detail.

For people matching conditions use `list_segment_definitions` to resolve actual account fields and operators and `count_segment_contacts` with the complete unsaved UI schema. Keep exclusions and time windows. Use `get_segment_contacts` for an existing saved audience. An event occurrence count measures occurrences, and a contact count measures people.
