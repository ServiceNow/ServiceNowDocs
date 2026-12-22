---
title: Configure a Salesforce approval process for Quote Experience
description: Create and activate a Salesforce approval process, and add the approval status field, so that transaction records can be submitted for approval from ServiceNow Quote Experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-salesforce-approval-process.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow Quote Experience Integrate Salesforce approvals, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a Salesforce approval process for Quote Experience

Create and activate a Salesforce approval process, and add the approval status field, so that transaction records can be submitted for approval from ServiceNow Quote Experience.

## Before you begin

Your Salesforce org must have the Quote Experience transaction object set up.

Role required:

## About this task

An approval process in Salesforce automates record approval workflows in an organization. It defines the approval steps, which set the sequence of steps and approvers for a record. Actions update records or send notifications based on the approval outcome. This reduces manual effort and helps maintain a consistent approval workflow.

Refer to these Salesforce resources for background:

-   Postman: [Quick Start: Connect Postman to Salesforce](https://trailhead.salesforce.com/content/learn/projects/quick-start-connect-postman-to-salesforce)
-   Submit for Approval: [Salesforce Developers: Submit a Record for Approval](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/dome_process_approvals_submit.htm)

## Procedure

1.  Go to Setup, click **Approval Processes**, and then select the transaction record.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-1.png"\] Alt text: Salesforce Setup page showing the Approval Processes option

2.  In **Manage Approval Processes For**, select **Opportunity**.

3.  Click **Create New Approval Process**.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-2.png"\] Alt text: Create New Approval Process

4.  Make sure that the **Add the Submit for Approval and Approval History** option is selected.

    If needed, specify conditions in the Entry-Specific Criteria section.

5.  Choose **Automatically assign approvers**, and then set it to anyone with the SysAdmin role.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-rt-flow-3.png"\] Alt text: Automatically assign approvers

6.  Create a custom picklist field on the transaction record.

    In Setup, click **Object Manager**, and then click **Transaction**.

    Make sure that the field is not a multi-select picklist.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-4.png"\] Alt text: Object Manager page showing the Transaction object selected

7.  Give the picklist field three values to distinguish between Pending Approval, Approved, and Rejected.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-5.png"\] Alt text: New custom field

8.  Add the custom field to the Transaction Layout.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-6.png"\] Alt text: Transaction Layout page showing the custom field added

    If you skipped this step, you can add the field to the Transaction Layout as shown:

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-7.png"\] Alt text: Transaction Layout page showing the field placement

9.  In the approval process, click **Initial Submission Actions**, click **Add New**, and then select **Field Update**.

    Configure the field update with the required values.

10. Repeat the previous step for the **Approval Actions** and **Rejection Actions** sections so that the relevant fields update based on the outcome of the approval process.

    \[Omitted image "cpq-txn-mgr-integration-get-retrieve-opp-8.png"\] Alt text: Approval process showing field update actions for Initial Submission, Approval, and Rejection

    If you included email alerts along with field updates, the approval process should resemble the following:

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-9.png"\] Alt text: Approval process

    If the final approval process has only field updates, it should resemble the following:

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-10.png"\] Alt text: Approval process

11. Click **Activate**.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-11.png"\] Alt text: Approval process page showing the Activate button

12. In the Setup search bar, search for `CORS`, or navigate to **Setup** &gt; **Security** &gt; **CORS**.

    Verify that the Quote Experience URL is listed in CORS.

    \[Omitted image "cpq-txn-mgr-integrate-SF-approvals-sf-setup-12.png"\] Alt text: CORS settings page showing the Quote Experience URL in the allowed origins list


## Result

The approval process is active, the approval status field is on the transaction layout, and CORS allows the Quote Experience URL.

**Parent Topic:**[ServiceNow Quote Experience Integrate Salesforce approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-integrate-salesforce-approvals.md)

**Related topics**  


[Set up approvals prerequisites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-approvals-prerequisites.md)

[Create the approval integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-approval-integrations.md)

