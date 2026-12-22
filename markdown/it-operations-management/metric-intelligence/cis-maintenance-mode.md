---
title: CIs in maintenance mode
description: Configure anomaly detection to exclude metrics for CIs that are in maintenance mode from model learning.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/metric-intelligence/cis-maintenance-mode.html
release: brazil
product: Metric Intelligence
classification: metric-intelligence
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Exploring Metric Intelligence, Metric Intelligence, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# CIs in maintenance mode

Configure anomaly detection to exclude metrics for CIs that are in maintenance mode from model learning.

You can change the settings of system properties to include or exclude metric data for CIs while they are in maintenance mode.

When the system property [sa.model\_learner.maint\_event\_record\_history\_enabled](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/installed-with-metrics.md) is set to true \(default\), Metric Intelligence stores historical information about the times CIs enter and exit maintenance mode. When the system property [sa\_metric.maint\_exclusion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/installed-with-metrics.md) is set to true \(default\), metrics from CIs that are in maintenance mode are excluded from model learning.

