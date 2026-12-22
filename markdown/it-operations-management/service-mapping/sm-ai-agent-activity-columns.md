---
title: Service Mapping AI Agent activity list tables
description: Use this reference to interpret the tables in the Service Mapping AI Agent activity list.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/sm-ai-agent-activity-columns.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: reference
last_updated: "2026-09-18"
reading_time_minutes: 1
keywords: [AI Agent activity, mapping results, ITOM, Business App Identification skill]
breadcrumb: [Service Mapping reference, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Service Mapping AI Agent activity list tables

Use this reference to interpret the tables in the Service Mapping AI Agent activity list.

<table><thead><tr><th>

Column

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

The name of the service map created or evaluated by the AI Agent.

</td></tr><tr><td>

Mapping results

</td><td>

The outcome of the mapping attempt:

 -   **Map created** – The AI Agent successfully created a new service map.
-   **Already exists** – A service topology already exists for this candidate; the agent skipped creation.
-   **Missing service context** – The agent could not identify a valid service from the candidate data.
-   **Missing data** – Insufficient candidate data was available to create a map.
-   **Failed** – The mapping attempt failed.

</td></tr><tr><td>

Created

</td><td>

The date and time the activity record was created.

</td></tr></tbody>
</table>**Parent Topic:**[Service Mapping reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/service-mapping-reference.md)

