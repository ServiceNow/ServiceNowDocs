---
title: Check the approval status of a transaction
description: Retrieve the state of the most recent Salesforce approval process for a transaction, which helps you debug the approval flow in ServiceNow Quote Experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-approval-check-status.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ServiceNow Quote Experience Integrate Salesforce approvals, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Check the approval status of a transaction

Retrieve the state of the most recent Salesforce approval process for a transaction, which helps you debug the approval flow in ServiceNow Quote Experience.

## Before you begin

The record-triggered flow and the ServiceNow Quote Experience blueprint must exist. For instructions, see [Create the record-triggered flow and Apex action for approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-flow-and-apex.md).

Role required: admin

## About this task

You can use this SOQL query to check the state of the most recent approval process in Salesforce.

## Procedure

1.  Create a Salesforce integration that receives the approval status.

    -   Connection: Salesforce
    -   Method: GET
    -   Additional path: `/services/data/v61.0/query/?q=SELECT+Id,Status,TargetObjectId+FROM+ProcessInstance+WHERE+TargetObjectId={{sfRecordId}}+ORDER+BY+CreatedDate+DESC`
    -   Query type: SOQL Query
2.  Run the following SOQL query in Salesforce to check the approval status for a specific transaction.

    ```
    SELECT Id, Status, TargetObjectId 
    FROM ProcessInstance 
    WHERE TargetObjectId = '<transaction-object-id>' -- The Salesforce ID of the opportunity or transaction object
    ORDER BY CreatedDate DESC
    ```


## Result

The query returns the status of the most recent approval process for the transaction.

**Parent Topic:**[ServiceNow Quote Experience Integrate Salesforce approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrate-salesforce-approvals.md)

**Related topics**  


[Create the record-triggered flow and Apex action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-flow-and-apex.md)

[Create the integrations that submit transactions for approval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-integrations.md)

