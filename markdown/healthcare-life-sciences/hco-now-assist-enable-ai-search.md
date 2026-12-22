---
title: Enable ServiceNow Otto for AI Search for case intake
description: Enable AI search so that users can start the case intake process from the search menu in Care Team Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/hco-now-assist-enable-ai-search.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Care Team Portal, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable ServiceNow Otto for AI Search for case intake

Enable AI search so that users can start the case intake process from the search menu in Care Team Portal.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Properties**.

2.  Select **glide.service\_portal.enable\_ais\_portal.allow\_list**.

3.  In **Value**, add the `Care Team Portal` sys\_id.

4.  Select **Save**.


## Result

The case intake process can now be initiated from the search menu in Care Team Portal.

