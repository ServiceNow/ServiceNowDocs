---
title: Source type cleanup rules in Health Log Analytics
description: Health Log Analytics uses these rules to delete source types automatically. These rule specify the conditions a source type must meet and the settings that control each rule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/health-log-analytics/hla-source-type-cleanup-rules.html
release: brazil
product: Health Log Analytics
classification: health-log-analytics
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [ServiceNow, Health Log Analytics, HLA, source type, cleanup, rules, thresholds]
breadcrumb: [Health Log Analytics reference, Health Log Analytics, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Source type cleanup rules in Health Log Analytics

Health Log Analytics uses these rules to delete source types automatically. These rule specify the conditions a source type must meet and the settings that control each rule.

## Cleanup rules

|Rule|When it runs|When a source type is deleted|Default threshold|Settings|
|----|------------|-----------------------------|-----------------|--------|
|Data input deletion|Manual deleting of a data input|The source type is the data input's default source type, including the variants that the system creates when the log classifier populates it. The source type must have a mapping only for the data input that you delete and no mapping for another data input. The system deletes the source type structure along with it.|Not applicable|**source\_type.delete\_with\_data\_input**|

For instructions on turning off the data input deletion rule, see [Turn off automatic source type deletion in Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup-disable.md).

**Parent Topic:**[Health Log Analytics reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-reference.md)

**Related topics**  


[Source type life cycle management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-source-type-cleanup.md)

