---
title: Domain properties installed with Event Management
description: Use the domain properties installed with Event Management to provide metadata that identifies the appropriate domain table for event creation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/installed-domain-properties.html
release: brazil
product: Event Management
classification: event-management
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Reference, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Domain properties installed with Event Management

Use the domain properties installed with Event Management to provide metadata that identifies the appropriate domain table for event creation.

<table id="table_e5g_lsy_nxb"><thead><tr><th align="left">

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

evt\_mgmt. connector\_domain\_info\_table\_name

</td><td>

Table that stores domain information.

-   **Type**: string
-   **Default value**: core\_company

</td></tr><tr><td>

evt\_mgmt. connector\_domain\_info\_column\_name

</td><td>

Table field to identify the provided domain.-   **Type**: string
-   **Default value**: name

</td></tr><tr><td>

evt\_mgmt. connector\_domain\_id\_column\_name

</td><td>

Field that provides the domain ID.-   **Type**: string
-   **Default value**: sys\_domain

</td></tr><tr><td>

evt\_mgmt. connector\_domain\_path\_column\_name

</td><td>

Field that provides the domain path.-   **Type**: string
-   **Default value**: sys\_domain\_path

</td></tr></tbody>
</table>**Parent Topic:**[Event Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/event-management/event-management-reference.md)

