---
title: CMDB Staleness Agent tables
description: The CMDB Staleness Agent writes to the remediation tables and reads the CIs, options, and reason codes that the weekly job uses.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness-tables.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [CMDB Staleness Agent tables, stale CI]
breadcrumb: [Reference, CMDB Staleness Agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB Staleness Agent tables

The CMDB Staleness Agent writes to the remediation tables and reads the CIs, options, and reason codes that the weekly job uses.

## Tables

The agent and the weekly job read and write these tables. The sn\_cmdb\_editor role grants access to the remediation tables.

|Table|Use|
|-----|---|
|CMDB Staleness Remediation Detail \[sn\_cmdb\_gen\_ai\_stale\_remediation\_detail\]|Stores one record for each stale CI that the weekly job assesses, with its recommended remediation, the selected option, and its review state. The agent sets the records in a group to accepted when you accept the group.|
|CMDB Staleness Remediation Options \[sn\_cmdb\_gen\_ai\_stale\_remediation\_options\]|Lists the remediation options for each group and whether you can automate each option. The agent reads this table to present the options for a group.|
|CMDB Staleness Remediation Control Setting \[sn\_cmdb\_gen\_ai\_stale\_remediation\_control\_setting\]|Stores whether you automated each group and which option applies. The agent updates the record for a group when you choose to automate it.|
|CMDB Staleness Reason Code \[sn\_cmdb\_gen\_ai\_stale\_reason\_code\]|Stores the reason codes that explain why the job assessed a CI as stale. Each remediation detail record references one reason code.|
|Configuration Item \[cmdb\_ci\]|Provides the CIs that the weekly job assesses for staleness. For the refresh group, the job updates the last updated date of each accepted CI.|
|CMDB Advisor Remediation Action \[sn\_cmdb\_gen\_ai\_advisor\_remediation\_action\]|Defines the actions on the Data Foundations advisor dashboard cards, such as **Remediate with Otto** on the **Stale CIs** card, with the role that each action requires.|

