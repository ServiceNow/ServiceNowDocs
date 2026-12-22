---
title: Configure approval workflow for Gifts and Entertainment Compliance
description: Review the flows installed with the Gifts and Entertainment Compliance application and configure them to align to your company's policy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-gifts-and-entertainment/lsd-ge-approval-workflow.html
release: australia
product: Legal Gifts and Entertainment
classification: legal-gifts-and-entertainment
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure, Gifts and Entertainment Compliance, Legal Service Delivery Practice Applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure approval workflow for Gifts and Entertainment Compliance

Review the flows installed with the Gifts and Entertainment Compliance application and configure them to align to your company's policy.

## Before you begin

Ensure that the Gifts and Entertainment Compliance application scope is selected.

Role required: sn\_lg\_gifts.gifts\_config

## About this task

Gifts and Entertainment Compliance uses the Gifts Approval flow to trigger multi-level approvals when an employee submits a gifts and entertainment disclosure request

The flows are built using ServiceNow Workflow Studio, so make sure you’re familiar with the [Flow Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/flow-designer.md) basics.

## Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Flow Designer**.

2.  Find the **Gifts Approval** and click the name of the flow to open.

3.  Modify the trigger to set the conditions for the flow to trigger, and actions to add or update the approval levels.

    For information on how to create or modify flows, see [Create a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/build-workflows/create-flow.md).

4.  Click **Save**.

5.  Test the flow by clicking **Test**.

    For more information, see [Test a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/build-workflows/flow-test.md).

6.  If not already active, click **Activate** to enable the flow.


**Parent Topic:**[Configure Gifts and Entertainment Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-gifts-and-entertainment/lsd-ge-administration.md)

