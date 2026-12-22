---
title: Set up an AI spend limit
description: Spend limits define the maximum amount of consumption AI spend permitted each month. Align this spend limit with your organization's AI budget thresholds.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/set-up-spend-limits.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set up an AI spend limit

Spend limits define the maximum amount of consumption AI spend permitted each month. Align this spend limit with your organization's AI budget thresholds.

You can set spend limits for consumption AI accounts, cost centers, and departments. You can also set thresholds as percentages of that spend limit. User spend limits are imported directly from Anthropic, but you can set thresholds for the spend in AI Cost Management.

**Note:** Spend limits aren't enforced and don't block AI usage. They are used only for alerting purposes.

AI Cost Management evaluates the percentage of spend every three hours. When that percentage exceeds a threshold, the application generates an alert. You can configure notification of the alert to be in the UI, by email, or both. The notification is available and sent to the owner of the account and the owner of the entity that reached the threshold. For more information on AI spend alerts, see [Review AI spend alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/review-resolve-alerts.md)

Alerts are cleared on the 10th day of the month and clear the previous month's alerts.

**Note:** User spend limits are imported directly from Anthropic.

