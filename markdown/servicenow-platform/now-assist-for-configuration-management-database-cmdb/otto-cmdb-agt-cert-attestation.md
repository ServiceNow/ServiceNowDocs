---
title: CMDB data certification and attestation manager AI agent
description: Checks whether CI classes have data certification and attestation policies and identifies the policy that applies to each class.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-cert-attestation.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [data certification, data attestation, CMDB governance, AI agent]
breadcrumb: [CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB data certification and attestation manager AI agent

Checks whether CI classes have data certification and attestation policies and identifies the policy that applies to each class.

## Overview of the CMDB data certification and attestation manager AI agent

Certification policies validate that CI attribute values meet specified requirements. Attestation policies confirm that a CI is still in use and that its status in the CMDB matches its actual status. Checking which CI classes have these policies means reviewing each class separately.

The CMDB data certification and attestation manager AI agent checks the CI classes that you name, or all principal classes. For each class, it reports the certification policy, the attestation policy, or the retirement definition that applies, and links to each record.

## Benefits

-   Check the policy coverage of several CI classes, or of all principal classes, in one conversation.
-   Identify whether a policy applies to a CI class directly or through a parent class.
-   Open a policy, a retirement definition, or the Data Manager page from the response.

