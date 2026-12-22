---
title: Retrieve a credit assessment and evaluate the risks for a customer
description: Retrieve a credit assessment and evaluate the risks for a customer. You can approve or reject the credit card request based on your findings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/financial-services-card-operations/retrieve-credit-assessment-evaluate-risk.html
release: brazil
product: Financial Services Card Operations
classification: financial-services-card-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Setting up a new credit card account, Manage credit card service requests, Banking, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Retrieve a credit assessment and evaluate the risks for a customer

Retrieve a credit assessment and evaluate the risks for a customer. You can approve or reject the credit card request based on your findings.

## Before you begin

Role required: sn\_bom\_credit\_asmt.b2c\_agent or sn\_bom\_credit\_asmt.b2c\_agent\_connector

**Important:** For the agent connector role to work, it must be combined with one of the CSM industry data model roles. For more information, see [Roles and Personas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-combine-csm-industry-roles.md).

## About this task

This credit assessment task is automatically created in one of the following conditions:

-   On completion of the [evaluate product eligibility task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/financial-services-card-operations/evaluate-product-eligibility.md) for a new credit card case
-   With a credit card service case for [increasing credit limit request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/financial-services-card-operations/work-increase-credit-limit-case.md)

## Procedure

1.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

2.  Select the lists icon \(\[Omitted image "inline-data-vis-96px-list.png"\] Alt text: lists icon\).

3.  In the **Lists** tab, navigate to **Credit Tasks** and open the task list.

    -   For your assigned tasks, click **Assigned to me**.
    -   For all credit assessment tasks, click **All**.
4.  In the list, select the task that you want to work on.

    To work on a task that is not assigned to you yet, assign it to yourself by clicking **Assign to me**. The **State** updates to Work in Progress.

5.  In the **Risk score** field, select a risk score that is based on your findings.

6.  In the **Approved credit limit** field, enter a credit limit that is based on your assessment for the customer.

7.  In the **Work notes** field, enter any comments.

8.  Select an outcome action.

    -   Select **Reject** to reject the credit assessment. **Credit approved** is set to No.
    -   Select **Approve** to approve the assessment. **Credit approved** is set to Yes.

## Result

-   The credit assessment task moves to the Closed Complete state if approved, or Closed Rejected if rejected.
-   If you approved the credit request, the following occurs:
    -   **For a new credit card request**
        -   The stage of the associated credit card service case changes from Credit Risk Assessment to Customer Agreement.
        -   A document task to check the completeness of the customer's supporting documents is automatically generated in the **Tasks** tab of the associated case. The task is created in the Open state and assigned to an assignment group or a document agent in the document services department. The assignment group or user that the task is assigned to is based on the assignment rule.
    -   **For an increase credit limit request**
        -   The stage of the associated credit card service case changes from Credit Risk Assessment to Update Account.
        -   A credit card task that increases the credit limit is automatically generated in the **Tasks** tab of the associated case. The task is created in the Open state and assigned to an assignment group or a credit card agent in the credit card services department. The assignment group or user that the task is assigned to is based on the assignment rule.
-   If you rejected the credit request, the associated credit card service case is automatically closed and the stage of the case changes from Credit Risk Assessment to Closed Rejected.

