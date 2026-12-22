---
title: Create the record-triggered flow and Apex action for approvals
description: Create a record-triggered flow in Salesforce that sends the approval outcome to ServiceNow Quote Experience, and deploy the Apex action that makes the callout.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-approval-flow-and-apex.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 5
breadcrumb: [ServiceNow Quote Experience Integrate Salesforce approvals, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create the record-triggered flow and Apex action for approvals

Create a record-triggered flow in Salesforce that sends the approval outcome to ServiceNow Quote Experience, and deploy the Apex action that makes the callout.

## Before you begin

The Salesforce approval process and its approval status picklist must exist. For instructions, see [Configure a Salesforce approval process for Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-salesforce-approval-process.md) .

The approval events must exist. For instructions, see [Create the approval events and add the submit button](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-events-and-button.md).

You need the Salesforce CLI and Visual Studio Code installed.

Role required: admin

## About this task

The record-triggered flow starts when the approval status of a transaction changes. It then runs an Apex action that calls ServiceNow Quote Experience to move the transaction to the approved or revise stage.

The Apex code below sends the callout. Before you deploy it, replace the placeholder values with your own: the runtime token and the ServiceNow Quote Experience endpoint. Do not store a runtime token in source code. Store it in the tenant settings instead.

## Procedure

1.  Confirm that the approval status picklist on the **LGK\_\_Transaction\_\_c** object updates the record for approval, rejection, and pending approval.

    The following image shows the **Approval\_Status\_\_c** field that you created when you created the approval process. This field triggers the record-triggered flow.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-rt-flow-1.png"\] Alt text: Approval process

2.  Create a record-triggered flow.

    In the Start block, select **Edit**.

    Configure the trigger on the **LGK\_\_Transaction\_\_c** object based on the approval status field. Make sure that the UUID is not null. Also select **Run Asynchronously** and **Only when a record is updated to meet** the condition.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-rt-flow-3.png"\] Alt text: Configure trigger

3.  Add a decision block, and create an outcome for when the approval status is approved and an outcome for when it is rejected.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-rt-flow-4.png"\] Alt text: Decision block

    The following image shows what the flow looks like when it is complete.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-rt-flow-2.png"\] Alt text: Workflow

4.  Set up the Visual Studio Code environment by installing the extensions that the Sales Engineering team uses.

    For setup information, see [Sales Engineering Team Member Setup](https://logikio.atlassian.net/wiki/spaces/SE/pages/1340342294).

5.  Create a new Salesforce project with a manifest, and then create an Apex class and a `manifest.xml` file in the project directory.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-apex-code-1.png"\] Alt text: Menu

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-apex-code-2.png"\] Alt text: Package.xml option in the menu

    Use this Apex code for the class:

    ```
    global with sharing class TransactionManagerFlow {
        global class FlowInput {
            @InvocableVariable(label='Triggering Record' required=true)
            global LGK__Transaction__c triggeringRecord;
        }
        // Handle logic for Rejected status
        @InvocableMethod(label='Logik.io Transaction callout from Salesforce' description='Makes callout to transition Logik.io transaction stage.')
        global static void handleApprovalStatus(FlowInput[] requestInputs) {
            System.debug('Handling Rejected status for Record: ' + requestInputs[0].triggeringRecord.Id);
            LGK__ConfigurationTenant__c customSettings = LGK__ConfigurationTenant__c.getInstance();
            String updatedRuntimeToken = '<your-runtime-token>';
            String endpoint = '<your-quote-experience-endpoint>';
            for (FlowInput eachTxn : requestInputs) {
                // Make the API request to transfer a transaction from 'new' stage to 'rejected' stage
                // (compare with snippet from ApprovalProcessHandler.makeApiCall)
                String uuid = eachTxn.triggeringRecord.LGK__TransactionUUID__c;
                Http http = new Http();
                HttpRequest request = new HttpRequest();
                request.setHeader('Origin', endpoint);
                if (eachTxn.triggeringRecord.Approval_Status__c == 'Rejected') {    
                    request.setEndpoint(endpoint + '/api/t/' + String.valueOf(uuid) + '/events/revise'); // Example endpoint
                    System.debug('Endpoint set for rejection' + request.getEndpoint());
                } else if (eachTxn.triggeringRecord.Approval_Status__c == 'Approved') {
                    request.setEndpoint(endpoint + '/api/t/' + String.valueOf(uuid) + '/events/proceedToApproved'); // Example endpoint
                    System.debug('Endpoint set for approval' + request.getEndpoint());
                }
                request.setMethod('POST');
                request.setHeader('Authorization', 'Bearer ' + updatedRuntimeToken);
                request.setHeader('Content-Type', 'application/json');
                request.setBody('{}');  // Convert to JSON if inputs are needed
                System.debug(request);
                if (!Test.isRunningTest()) {
                    HttpResponse response = http.send(request);
                    if (response.getStatusCode() != 200) {
                        System.debug(LoggingLevel.ERROR, 'Error transitioning transaction: ' + response.getStatusCode());
                        System.debug(LoggingLevel.ERROR, response.getBody());
                    } else {
                        System.debug('Rejected API Call Failed: ' + response.getStatusCode() + ' - ' + response.getBody());
                    }
                } else {
                    eachTxn.triggeringRecord.LGK__TransactionUUID__c = 'testUUID';
                }
            }
        }
    }
    
    ```

    Use this XML for the manifest file:

    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <Package xmlns="http://soap.sforce.com/2006/04/metadata">
        <types>
            <members>TransactionManagerFlow</members>
            <name>ApexClass</name>
        </types>
        <version>61.0</version>
    </Package>
    ```

6.  Log in to the Salesforce org that you are deploying to by running `sf org login web`.

    This command opens login.salesforce.com. When the CLI is authorized, the result should resemble the following:

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-apex-code-3.png"\] Alt text: Script

    **Note:** If you are logged in to multiple orgs through the CLI, switch to the correct org by running `sf config set target-org=<username>`.

7.  Deploy the project by running `sf project deploy start --manifest manifest/package.xml`.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-apex-code-4.png"\] Alt text: Deployments

8.  In the flow, add the Apex actions after the decision blocks.

    Look for the name that matches the label parameter in the invocable method. Make sure that your flow looks similar to the screenshot.

9.  Activate the flow, and then test it.


## Result

When an approval status changes, the flow calls the Apex action, and the transaction moves to the matching stage in ServiceNow Quote Experience.

**Parent Topic:**[ServiceNow Quote Experience Integrate Salesforce approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrate-salesforce-approvals.md)

**Related topics**  


[Create the approval events and button](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-events-and-button.md)

[Check the approval status of a transaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-check-status.md)

