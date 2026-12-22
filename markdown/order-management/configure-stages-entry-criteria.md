---
title: Configure stages and entry criteria
description: Configure the entry criteria for each approval stage so that a transaction enters a stage only when its approval state matches that stage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-stages-entry-criteria.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [stages, entry criteria, approval state, stage transition, approvals]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure stages and entry criteria

Configure the entry criteria for each approval stage so that a transaction enters a stage only when its approval state matches that stage.

## Before you begin

The approval events must be configured. For more information, see [Configure approval events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-approval-events.md).

Role required: admin or sn\_adv\_appr\_mgmt.approval\_rule\_admin

## About this task

An event's stage transition, configured on the event, selects the destination stage. The destination stage accepts the transaction only when its entry criteria are met. Entry criteria validate the approval state in *txn.approvalState* before a transaction enters the stage.

The following table shows the example process.

|Stage|Entry criteria \(txn.approvalState\)|
|-----|------------------------------------|
|Draft|None, because Draft is the initial stage|
|Pending Approval|Equals requested|
|Approved|Equals approved|
|Completed|Based on your process|

## Procedure

1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Stages**.

    The Stages list opens.

2.  Confirm that the stages for your approval process exist.

    The example process uses Draft, Pending Approval, Approved, and Completed. You can name the stages as your process requires.

3.  Confirm that the Draft stage has no entry criteria.

    Draft is the initial stage, so it needs no entry criteria. Transactions return to Draft after a recall or a rejection, when the event's stage transition sets Draft as the destination.

4.  Configure the entry criteria for the Pending Approval stage.

    1.  Open the Pending Approval stage.

    2.  Set **Allow Entry When** to **All Conditions Are Met**.

    3.  Add the condition **\[Approval State \(txn.approvalState\)\] \[Equals\] \[requested\]**.

    4.  Select **Save**.

    Set these criteria on the stage that the Request Approval event's forward transition moves the transaction to. The criteria prevent a transaction from entering the stage unless a request is in progress.

5.  Configure the entry criteria for the Approved stage.

    1.  Open the Approved stage.

    2.  Set **Allow Entry When** to **All Conditions Are Met**.

    3.  Add the condition **\[Approval State \(txn.approvalState\)\] \[Equals\] \[approved\]**.

    4.  Select **Save**.

    Set these criteria on the stage that the Approve Approval event's forward transition moves the transaction to.

6.  Configure the entry criteria for the Completed stage, if your process requires them.

    1.  Open the Completed stage.

    2.  Add the entry criteria that your process requires.

    3.  Select **Save**.

    The example process leaves the Completed stage criteria to your process.


## What to do next

After you configure the stages, end users can submit approval requests from the approval interface. For more information, see Submit a quote for approval and Review and approve a submitted quote.

