---
title: Configure approval events
description: Configure the approval system events that control the approval buttons and stage transitions for a ServiceNow CPQ implementation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-approval-events.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [approvals, approval events, event access, stage transition, configuration]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure approval events

Configure the approval system events that control the approval buttons and stage transitions for a ServiceNow CPQ implementation.

## Before you begin

The approval events must be seeded in your instance. For more information, see [Set up approvals prerequisites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-approvals-prerequisites.md).

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

The approval system includes six events. You don't create additional events. The events fall into two groups based on how they are triggered.

|Event|Trigger type|What you configure|
|-----|------------|------------------|
|Preview Approval \(**txn.approval.preview**\)|Layout button|Event access and a layout button|
|View Approval \(**txn.approval.view**\)|Layout button|Event access and a layout button|
|Recall Approval Request \(**txn.approval.recall**\)|Layout button|Event access, a layout button, and a stage transition|
|Request Approval \(**txn.approval.request**\)|Fired by the embedded component|Event access and a stage transition|
|Approve Approval \(**txn.approval.approve**\)|Fired by the embedded component|Event access and a stage transition|
|Cancel Approval \(**txn.approval.cancel**\)|Fired by the embedded component|Event access and a stage transition|

## Procedure

1.  [Configure the Preview Approval event](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-preview-approval-event.md).

2.  [Configure the View Approval event](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-view-approval-event.md).

3.  [Configure the Recall Approval Request event](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-recall-approval-request-event.md).

4.  [Configure the Request, Approve, and Cancel Approval events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-request-approve-cancel-events.md).


## What to do next

Configure the stages and entry criteria that validate each approval state transition. For more information, see [Configure stages and entry criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-stages-entry-criteria.md).

