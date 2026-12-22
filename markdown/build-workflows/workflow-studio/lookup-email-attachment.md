---
title: Look up email attachments action
description: Look up files that are attached to an email so that you can perform an action on the files.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/lookup-email-attachment.html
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

# Look up email attachments action

Look up files that are attached to an email so that you can perform an action on the files.

## Roles and availability

Available as a Workflow Studio ServiceNow core action. Users with the flow\_designer or admin role can add an action to a flow and define configuration details.

## Fields

|Field|Description|
|-----|-----------|
|Email record \[Email\]|Record from the Email \[sys\_email\] table. For example, select the email record from the flow trigger. After you select an email record, the related Email Attachment \[sys\_email\_attachment\] record and its fields become available as data pills.|

## Output

This action generates a list of Email Attachment \[sys\_email\_attachment\] records, which list the attachments that are associated with a given email record. To perform an action on an attachment, add flow logic that runs for each Attachment pill under the Email Attachment Record pill. For more information, see [For each flow logic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/flow-logic-for-each.md).

## Example

In the following example, a process owner adds the Look up email attachments action under an inbound email trigger. In the **Email record \[Email\]** field, the user selects to look up files that are attached to the email that triggered the flow.

\[Omitted image "lookup-email-attach-example.png"\] Alt text: Email attachments action in a flow

**Parent Topic:**[Workflow Studio actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/flow-actions.md)

