---
title: Set up billing exclusion properties
description: Add the accounts and billing profiles to exclude from billing by creating or editing system properties.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/setup-billing-exclusion-properties.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Excluding accounts and billing profiles from billing, Use, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Set up billing exclusion properties

Add the accounts and billing profiles to exclude from billing by creating or editing system properties.

## Before you begin

Role required: insights\_admin

## About this task

You can exclude specific cloud accounts from billing data by adding their IDs to these system properties: sn\_clin\_core.service\_account\_id\_exclusion\_list and sn\_clin\_core.billing\_profileId\_exclusion\_list. Excluded accounts don't appear in cost reports.

## Procedure

1.  Navigate to **All** &gt; **System properties** &gt; **All properties**.

2.  Create or edit properties.

    -   If the two properties mentioned in the earlier section already exist, open each property and edit it's **Value**.
    -   If these properties don't exist, create them using the following steps:
        1.  Switch your application scope to **Cloud Cost Management Core**.
        2.  Create a property with the suffix `service_account_id_exclusion_list`, and a second with the suffix `billing_profileId_exclusion_list`.
        3.  Set the type to **String**.
        4.  Verify that the **Name** field shows **sn\_clin\_core.** as the prefix.
3.  Verify the following:

    -   The **Private** check box is clear. A private property can't be read by the billing integration and will silently have no effect.
    -   The **Ignore cache** check box is selected.
4.  Select **Save**.


## Result

The exclusion lists are active for the next billing job that starts. A job already in progress doesn't pick up the change.

**Parent Topic:**[Excluding accounts and billing profiles from billing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/excluding-accounts-billing-profiles.md)

