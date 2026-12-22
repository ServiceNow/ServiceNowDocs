---
title: Turn off automatic source type deletion in Health Log Analytics
description: By default, Health Log Analytics deletes a data input's default source type when you delete the data input. Turn this off if you want to keep those source types instead.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/health-log-analytics/hla-source-type-cleanup-disable.html
release: brazil
product: Health Log Analytics
classification: health-log-analytics
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [ServiceNow, Health Log Analytics, HLA, source type, cleanup, delete, system properties]
breadcrumb: [Source type life cycle management, Administer HLA, Configuring, Health Log Analytics, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Turn off automatic source type deletion in Health Log Analytics

By default, Health Log Analytics deletes a data input's default source type when you delete the data input. Turn this off if you want to keep those source types instead.

## Before you begin

For an overview of source type cleanup, see [Source type life cycle management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup.md).

Role required: evt\_mgmt\_admin

## Procedure

1.  Navigate to **All** &gt; **Health Log Analytics** &gt; **Health Log Analytics Administration** &gt; **System Properties**.

2.  Search and open the **source\_type.delete\_with\_data\_input** property.

3.  In the **Value** field, enter **false**.

    When this property is **false**, HLA leaves a data input's default source type in place when you delete the data input.

4.  Select **Update**.


**Parent Topic:**[Source type life cycle management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup.md)

**Related topics**  


[Source type cleanup rules in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup-rules.md)

