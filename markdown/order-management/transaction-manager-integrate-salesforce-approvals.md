---
title: ServiceNow Quote Experience Integrate Salesforce approvals
description: Integrate Salesforce approvals into ServiceNow Quote ExperienceServiceNow Quote Experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/transaction-manager-integrate-salesforce-approvals.html
release: brazil
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ServiceNow Quote Experience Integrate Salesforce approvals

Integrate Salesforce approvals into ServiceNow Quote ExperienceServiceNow Quote Experience.

-   **[Configure a Salesforce approval process for Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-salesforce-approval-process.md)**  
Create and activate a Salesforce approval process, and add the approval status field, so that transaction records can be submitted for approval from ServiceNow Quote Experience.
-   **[Create integrations to submit transactions for approval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-integrations.md)**  
Create two Salesforce integrations in ServiceNow Quote Experience: one that retrieves the Salesforce record ID for a transaction, and one that submits that record for approval.
-   **[Create the approval events and add the submit button](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-events-and-button.md)**  
Create the events that move a transaction forward for approval or back for revision. Then add the **Submit for Approval** button and approval status field to the draft layout in ServiceNow Quote Experience.
-   **[Create the record-triggered flow and Apex action for approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-flow-and-apex.md)**  
Create a record-triggered flow in Salesforce that sends the approval outcome to ServiceNow Quote Experience, and deploy the Apex action that makes the callout.
-   **[Check the approval status of a transaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-check-status.md)**  
Retrieve the state of the most recent Salesforce approval process for a transaction, which helps you debug the approval flow in ServiceNow Quote Experience.

**Parent Topic:**[Integrating ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/integrations.md)

