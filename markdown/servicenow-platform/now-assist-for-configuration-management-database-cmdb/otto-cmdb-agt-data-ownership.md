---
title: CMDB data ownership manager AI agent
description: Evaluates the quality of CI ownership data for a CI class and returns an ownership health score of Poor, Average, or Healthy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-data-ownership.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [data ownership, CI ownership, CMDB governance, AI agent]
breadcrumb: [CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB data ownership manager AI agent

Evaluates the quality of CI ownership data for a CI class and returns an ownership health score of Poor, Average, or Healthy.

## Overview of the CMDB data ownership manager AI agent

To keep CMDB data updated, corrected, and maintained, each CI should have a user or group that owns it and is responsible for managing it.

The CMDB data ownership manager AI agent determines which field holds ownership for a CI class. The agent then evaluates how many of the CIs in the class have a valid owner.

The response includes a health score of Poor, Average, or Healthy and a breakdown of the CIs that have no owner or an inactive owner.

## Benefits

-   Measure the ownership quality of any CI class that contains CIs and get a Poor, Average, or Healthy score.
-   Get counts of CIs that have no owner, an inactive user or group as owner, or an owner group with no members.
-   Evaluate ownership by the default Managed By Group field or by another field that references the User or Group table.

