---
title: Create the approval events and add the submit button
description: Create the events that move a transaction forward for approval or back for revision. Then add the Submit for Approval button and approval status field to the draft layout in ServiceNow Quote Experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-approval-events-and-button.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow Quote Experience Integrate Salesforce approvals, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create the approval events and add the submit button

Create the events that move a transaction forward for approval or back for revision. Then add the **Submit for Approval** button and approval status field to the draft layout in ServiceNow Quote Experience.

## Before you begin

The approval integrations must exist. For instructions, see [Create integrations to submit transactions for approval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-integrations.md).

Role required:

## About this task

The Slack approvals integration is implemented through headless event API calls. The events you create here are triggered by a record-triggered flow in Salesforce, which performs the callout through Apex actions. For more information, see [Create the record-triggered flow and Apex action for approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-flow-and-apex.md).

The approval integrations can also run on the Open Transaction action, by adding the same configuration at that stage.

## Procedure

1.  Create two events that move the transaction stage: one that moves it forward for approval, and one that moves it backward for revision.

    Note the variable name of each event. You need these names when you configure the API callout.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-create-events-1.png"\] Alt text: Create events

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-create-events-2.png"\] Alt text: Transition stages

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-create-events-3.png"\] Alt text: Decline

2.  Add the Submit for Approval button to the `default_draft` layout by using the following JSON.

    ```
    {
      "type": "button",
      "event": "submitForApproval",
      "label": "Revise",
      "columnOrder": 2,
      "variableName": "revise"
    },
    ```

3.  Add the approval status field to the `draft fields` section of the layout.

    It is not necessary to include the custom field in the layout itself. To display the Salesforce record ID on the layout, add this read-only text element:

    ```
    {
      "type": "ReadOnlyText",
      "label": "SF Record ID",
      "variableName": "txn.custom.sfRecordID"
    },
    ```


## Result

The approval events exist, and the draft layout includes the Submit for Approval button.

**Parent Topic:**[ServiceNow Quote Experience Integrate Salesforce approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrate-salesforce-approvals.md)

**Related topics**  


[Create the integrations that submit transactions for approval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-integrations.md)

[Create the record-triggered flow and Apex action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-flow-and-apex.md)

