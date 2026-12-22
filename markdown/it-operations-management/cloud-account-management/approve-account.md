---
title: Approve a cloud account request
description: Approve or deny a cloud account request as an approver. A notification email is received when the requester creates an account request. When a cloud account is requested, the table captures and retrieves the details of the request. Once the Cloud Account Management request is approved, it’s assigned to a provisioner, such as CCOE, DevOps, or SRE.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-account-management/approve-account.html
release: brazil
product: Cloud Account Management
classification: cloud-account-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Creating a cloud account, Use, Cloud Account Management, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Approve a cloud account request

Approve or deny a cloud account request as an approver. A notification email is received when the requester creates an account request. When a cloud account is requested, the table captures and retrieves the details of the request. Once the Cloud Account Management request is approved, it’s assigned to a provisioner, such as CCOE, DevOps, or SRE.

## Before you begin

Role required: sn\_itom\_cam.cw\_approver

## About this task

Approvers don't have access to the Cloud Workspace home page. As an approver, you work from the list of requests that are pending your approval.

## Procedure

1.  Navigate to **All** &gt; **Cloud Workspace** &gt; **Manage and Configure** &gt; **Requests** &gt; **Pending approvals**.

2.  Review the request and select **Approve** or **Deny**.

3.  Confirm your decision.

    The following email notifications are sent:

    -   SA Approved Notification: sent to the requester when the request is approved for provisioning.
    -   Approved Notification: sent to the ITOM CW Admin Group when the request is approved for provisioning.
    -   Denied Notification: sent to the requester when the request is denied.

**Parent Topic:**[Creating a cloud account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-account-management/creating-an-account.md)

