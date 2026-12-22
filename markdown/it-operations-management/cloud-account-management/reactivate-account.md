---
title: Reactivate a cloud account
description: Reactivate an account that was previously suspended if there is a need retrieve the account. After reactivating an account, the account status changes from suspended to active. Only Cloud Account Management managed accounts can be reactivated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-account-management/reactivate-account.html
release: brazil
product: Cloud Account Management
classification: cloud-account-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing cloud accounts, Use, Cloud Account Management, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Reactivate a cloud account

Reactivate an account that was previously suspended if there is a need retrieve the account. After reactivating an account, the account status changes from suspended to active. Only Cloud Account Management managed accounts can be reactivated.

## Before you begin

A suspend profile must exist for an account to be reactivated. For more details, see [Set up suspension of an AWS account using service control policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-account-management/configure-suspension-policy.md).

Role required: sn\_itom\_cam.cw\_admin or sn\_itom\_cam.cw\_requester

## About this task

Only an admin or account owner can view the reactivated account.

## Procedure

1.  Navigate to **All** &gt; **Cloud Workspace**.

2.  Navigate to**Manage and Configure** &gt; **Cloud accounts** &gt; **Accounts** and set the **Account status** filter to **Suspended**.

3.  Select an entry in the list of suspended accounts and select **Reactivate**.

4.  Enter a reason for reactivation in the **Reason** field and select **Yes**.

    -   The reactivation request is sent for approval.
    -   The Reactivate Request Notify email notification is sent to the requester and to the approvers of the request.

**Parent Topic:**[Managing cloud accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-account-management/managing-an-account.md)

