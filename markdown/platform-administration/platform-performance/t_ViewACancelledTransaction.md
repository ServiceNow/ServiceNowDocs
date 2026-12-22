---
title: View a transaction cancelled because of a quota rule
description: The Quota Manager logs each canceled transaction as a warning message in the system log.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/platform-performance/t\_ViewACancelledTransaction.html
release: brazil
product: Platform Performance
classification: platform-performance
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Transaction quotas, Configure, Platform performance, Maintain and monitor, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# View a transaction cancelled because of a quota rule

The Quota Manager logs each canceled transaction as a warning message in the system log.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Logs** &gt; **System Log** &gt; **Warnings**.

2.  Edit the filter to add the condition **\[Message\] \[starts with\] \[Cancel\]**.

3.  Select **Run**.


