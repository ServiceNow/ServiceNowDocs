---
title: Move Attachment action
description: Associates a record from the Attachment \[sys\_attachment\] table with a target record. Removes the attachment from any other associated records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/move-attachment.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Actions, Flows, subflows, and actions reference, Flows, subflows, and actions, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Move Attachment action

Associates a record from the Attachment \[sys\_attachment\] table with a target record. Removes the attachment from any other associated records.

## Roles and availability

Available as a Workflow Studio ServiceNow core action. Users with the flow\_designer or admin role can add an action to a flow and define configuration details.

**Note:** Server-side validation rules, such as data policies, business rules, and dictionary-defined mandatory fields are enforced. UI policies do not apply.

## Fields

|Field|Description|
|-----|-----------|
|Source Attachment Record \[Attachment\]|Select an attachment record from the Attachments \[sys\_attachment\] table.|
|Target Record|Drag a Record data pill from the data panel to attach the **Source Attachment Record** to.|
|Table|Automatically populates with the **Source Record** table.|

**Parent Topic:**[Workflow Studio actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/flow-actions.md)

