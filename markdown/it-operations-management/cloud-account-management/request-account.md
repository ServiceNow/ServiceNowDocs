---
title: Request a cloud account
description: Request a cloud account as a requester. A notification email is sent when the requester creates an account request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/cloud-account-management/request-account.html
release: australia
product: Cloud Account Management
classification: cloud-account-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Creating a cloud account, Use, Cloud Account Management, ITOM Cloud Accelerate, IT Operations Management]
---

# Request a cloud account

Request a cloud account as a requester. A notification email is sent when the requester creates an account request.

## Before you begin

The ServiceNow admin must have populated the data for the account owner, cost center, business unit, department, and business application.

Role required: sn\_itom\_cam.cw\_requester

## Procedure

1.  Navigate to **All** &gt; **Cloud Workspace** &gt; **Manage and Configure** &gt; **Requests** &gt; **All requests**.

2.  Select **Create new request**.

3.  On the Request new cloud account form, fill in the fields.

    For a description of the field values, see [New cloud account request fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/account-creation-details.md).

    **Note:** To create your custom catalog, see [Configure a custom catalog ID in Cloud Account Management account request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/configuring-catalog-ids-in-cam-account-request.md).

4.  Select **Submit**.

    The request is submitted for approval, and the following email notifications are sent:

    -   Request Notification: sent to the requester.
    -   SA Request Notification: sent to the approvers of the request.

**Parent Topic:**[Creating a cloud account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/creating-an-account.md)

