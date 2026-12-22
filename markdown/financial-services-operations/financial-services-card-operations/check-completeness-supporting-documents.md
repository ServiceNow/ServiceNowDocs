---
title: Check the completeness of the supporting documents for a customer
description: Check that a customer's supporting documents are complete so that you can complete the credit card request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/financial-services-card-operations/check-completeness-supporting-documents.html
release: brazil
product: Financial Services Card Operations
classification: financial-services-card-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Setting up a new credit card account, Manage credit card service requests, Banking, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Check the completeness of the supporting documents for a customer

Check that a customer's supporting documents are complete so that you can complete the credit card request.

## Before you begin

Role required: sn\_bom\_document.agent

## About this task

This document verification task is automatically created for a new credit card case when the task to [retrieve credit assessment and evaluate risk for the customer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/financial-services-card-operations/retrieve-credit-assessment-evaluate-risk.md) completes.

## Procedure

1.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

2.  Select the lists icon \(\[Omitted image "inline-data-vis-96px-list.png"\] Alt text: lists icon\).

3.  In the **Lists** tab, under **Document Verification**, open the task list.

    -   For your assigned tasks, click **Assigned to me**.
    -   For all document tasks, click **All**.
4.  In the list, select the task that you want to work on.

    To work on a task that is not assigned to you yet, assign it to yourself by clicking **Assign to me**.

5.  In the **Document information** section, fill out the details of the document you are verifying.

6.  Select **Submit Document**.

7.  In the **Work notes** field, enter any comments.

8.  Verify that all supporting documents that the customer has submitted are complete.

9.  Select an outcome action.

    -   Select **Reject** to reject the document verification. Fill in the **Rejection reason** and **Rejection remarks**.
    -   Select **Verify** to verify the document.

## Result

-   The document verification task moves to the Verified state.
-   A credit card task to determine the card's terms and conditions and disclosures and update the customer agreement is automatically generated in the **Tasks** tab of the associated case. The task is created in the Open state and assigned to an assignment group or a credit card agent in the credit card services department. The assignment group or user that the task is assigned to is based on the assignment rule.

