---
title: Define maximum retries for auto-renewal
description: Use the system property sn\_disco\_certmgmt.auto\_renewal\_max\_retries to set the maximum retries the system enables for automatic certificate renewal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/define-max-retries-cert-auto-renew.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-01-22"
reading_time_minutes: 1
breadcrumb: [Configuring automated certificate renewal, Automated certificate renewal, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Define maximum retries for auto-renewal

Use the system property sn\_disco\_certmgmt.auto\_renewal\_max\_retries to set the maximum retries the system enables for automatic certificate renewal.

## Before you begin

Role required: pki\_admin or admin

## About this task

If an automatic certificate renewal fails, the system reattempts to renew the next day until it exhausts the maximum number of retries. Set this property to configure the maximum number of retries the system makes to renew a certificate. The default value is `0`, which disables retries. The **auto\_renew\_retry\_count** field tracks the current number of retry attempts.

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  Search for **auto\_renew**.

3.  Select**sn\_disco\_certmgmt.auto\_renewal\_max\_retries**

4.  Set the **Value** field to the maximum retries that you want.


