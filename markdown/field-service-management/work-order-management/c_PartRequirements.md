---
title: Part requirements
description: After all work order tasks are qualified and the parent work order state automatically changes to Qualified, you can request more information from the qualifier, if necessary, and source any part required for the tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/c\_PartRequirements.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage inventory in FSM, Manage work order tasks, Prepare work orders, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Part requirements

After all work order tasks are qualified and the parent work order state automatically changes to **Qualified**, you can request more information from the qualifier, if necessary, and source any part required for the tasks.

If a work order was created from a [work order template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/c_WorkOrderTemplates.md), the part requirements are automatically added to the work order task. Part requirements can be used with any [Service Management application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-management-for-the-enterprise/c_ServiceManagement.md).

To create part requirements and source parts, enable the **Part requirements are needed by agents** configuration option on the Field Service Configuration screen.

To automatically reserve the required parts in agent stockroom, enable the **Reserve parts in agent stockroom** configuration option on the Field Service Configuration screen.

**Note:** The required parts must be available in the agent personal stockroom or group stockroom to reserve them for a work order task.

