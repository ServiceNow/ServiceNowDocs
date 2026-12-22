---
title: Create integrations to submit transactions for approval
description: Create two Salesforce integrations in ServiceNow Quote Experience: one that retrieves the Salesforce record ID for a transaction, and one that submits that record for approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-approval-integrations.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow Quote Experience Integrate Salesforce approvals, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create integrations to submit transactions for approval

Create two Salesforce integrations in ServiceNow Quote Experience: one that retrieves the Salesforce record ID for a transaction, and one that submits that record for approval.

## Before you begin

The Salesforce approval process must be active. For instructions, see [Configure a Salesforce approval process for Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-salesforce-approval-process.md).

You need the ID of a Salesforce system administrator user. You can find it in Setup under **Users**, in the URL of the user page.

Role required:

## About this task

The two integrations are designed to work in sequence. The first integration receives the Salesforce record ID, which is used to fill in the custom field from the approval process. The second integration submits the record for approval.

To test these calls in Postman, use your Salesforce org URL, for example `https://<your-org>.my.salesforce.com`.

## Procedure

1.  Create an integration that receives the Salesforce record ID by using the transaction UUID.

    -   Connection: Salesforce
    -   Method: GET
    -   Additional path:

        ```
        /services/data/v62.0/query/?q=SELECT Id, CreatedDate, LGK__TransactionUUID__c FROM LGK__Transaction__c WHERE LGK__TransactionUUID__c = '{{http://txn.id/}}'ORDER BY CreatedDate DESC
        ```

    Use this response transformation:

    ```
    {
      "fields": [
        {
          "variableName": "txn.custom.sfRecordID",
          "value": {{#each records}}{{#if @first}}"{{this.Id}}"{{/if}}{{/each}}
        },
        {
          "variableName": "txn.custom.opportunityName",
          "value": {{#each records}}{{#if @first}}"{{this.LGK__OpportunityId__r.Name}}"{{/if}}{{/each}}
        },
        {
          "variableName": "txn.custom.accountName",
          "value": {{#each records}}{{#if @first}}"{{this.LGK__AccountId__r.Name}}"{{/if}}{{/each}}
        }
      ]
    }
    ```

    Use the following query instead, which also returns the opportunity and account fields:

    ```
    /services/data/v62.0/query/?q=SELECT Id, CreatedDate,LGK__OpportunityId__c,LGK__OpportunityId__r.Name, LGK__AccountId__r.Name, LGK__AccountId__c,LGK__TransactionUUID__c FROM LGK__Transaction__c WHERE LGK__TransactionUUID__c ='{{txn.id}}'ORDER BY CreatedDate DESC
    ```

    **contextActorId** refers to the system administrator record ID in Salesforce that you found in the prerequisites.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-integrations-1.png"\] Alt text: Integrations

2.  Create an integration that submits the record for approval.

    -   Connection: Salesforce
    -   Method: POST
    -   Additional path: `/services/data/v62.0/process/approvals`
    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-integrations-2.png"\] Alt text: Approval process

    Use this request transformation:

    ```
    {
      "requests" : [{
      "actionType": "Submit",
      "contextId": "{{txn.custom.sfRecordID}}",
      "nextApproverIds": [],
      "comments":"The line item has a discount percentage of {{txn.custom.overallDealDiscount}}%",
      "contextActorId": "<system-administrator-user-id>",
      "processDefinitionNameOrId" : "TM_SF_Approval",
      "skipEntryCriteria": "true"}]
    }
    ```

    In **contextActorId**, replace the placeholder with the system administrator user ID. In **processDefinitionNameOrId**, use the unique name of the approval process definition that you created.

3.  Make sure that the transform template has these values correctly.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-integrations-3.png"\] Alt text: Code


## Result

Two Salesforce integrations exist in ServiceNow Quote Experience. The first fills in the Salesforce record ID for a transaction, and the second submits that record for approval.

**Parent Topic:**[ServiceNow Quote Experience Integrate Salesforce approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrate-salesforce-approvals.md)

**Related topics**  


[Configure a Salesforce approval process for Quote Experience approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-salesforce-approval-process.md)

[Create the approval events and button](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-events-and-button.md)

