---
title: Using the CMDB governance agentic workflow
description: Enter a request to start the governance agentic workflow. The options that the agentic workflow offers depend on your access.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-19"
reading_time_minutes: 1
keywords: [CMDB governance, agentic workflow, Otto panel]
breadcrumb: [CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Using the CMDB governance agentic workflow

Enter a request to start the governance agentic workflow. The options that the agentic workflow offers depend on your access.

## Options and required access

Open the ServiceNow Otto panel and enter `Help me with my CMDB Governance`. The options that the agentic workflow offers depend on your access.

|AI agent|Options and required access|
|--------|---------------------------|
|Data certification and attestation manager|Manage the data certification and attestation policies of CI classes if you can write to CMDB Data Management Policy \[cmdb\_data\_management\_policy\] records. Otherwise, Review the data certification and attestation policies of CI classes.|
|Data ownership manager|Manage the ownership of CI classes if you can write to Configuration Item \[cmdb\_ci\] records. Otherwise, Review the ownership of CI classes.|
|Health metrics manager|Manage the CMDB health metrics if you have the system\_scheduler\_admin role. Otherwise, Review the CMDB health metrics.|
|Life cycle manager|Manage the lifecycle policies of CI classes, or Review the lifecycle policies of CI classes if you have read-only access. The agent reads policy records with your access rights.|
|Principal class manager|Review the lists of principal classes and recommended classes. To mark or unmark a class, you must also have write access to the CMDB Class Information \[cmdb\_class\_info\] table.|

## Utterances

Utterances such as the following invoke the agentic workflow: `Help me with my CMDB Governance`

