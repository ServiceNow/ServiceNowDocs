---
title: Tables
description: The Configuration item summarization AI agent reads tables to collect the data for a CI summary and to check the status of the CI summarization skill.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-tables.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Configuration item summarization AI agent tables, cmdb\_ci]
breadcrumb: [Reference, Configuration item summarization AI agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Tables

The Configuration item summarization AI agent reads tables to collect the data for a CI summary and to check the status of the CI summarization skill.

|Table|Access|Use|
|-----|------|---|
|Configuration Item \[cmdb\_ci\]|Read|Provides the CI to summarize. The agent checks that you can read the CI, and reads the ownership attribute when the ownership property specifies a different attribute.|
|Alert \[em\_alert\]|Read|Provides the counts of open alerts for the CI, grouped by severity. Alerts that are closed or have no severity are excluded.|
|Vulnerable Item \[sn\_vul\_vulnerable\_item\]|Read|Provides the counts of active vulnerable items for the CI, grouped by risk rating.|
|CMDB 360 Data \[cmdb\_multisource\_data\]|Read|Provides the discovery sources of the CI when CMDB 360 is enabled.|
|Now Assist Skill Config Status \[sn\_nowassist\_skill\_config\_status\]|Read|Shows whether the CI summarization skill is active.|
|Now Assist Skill Config Var Set \[sn\_nowassist\_skill\_config\_var\_set\] and Value \[sys\_variable\_value\]|Read|Provide the related lists configuration of the skill when the aggregation property is true.|
|The tables of the related lists that are configured for the skill|Read|Provide the related list counts when the aggregation property is true.|

**Parent Topic:**[Configuration item summarization AI agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-reference.md)

