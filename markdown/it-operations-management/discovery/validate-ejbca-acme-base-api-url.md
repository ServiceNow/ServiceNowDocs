---
title: Validate EJBCA ACME base API URL
description: Validate that your Base URL for EJBCA ACME has been updated to your organization's root URL address.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/validate-ejbca-acme-base-api-url.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integration with KeyFactor EJBCA, Automated certificate management with ACME, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Validate EJBCA ACME base API URL

Validate that your Base URL for EJBCA ACME has been updated to your organization's root URL address.

## Before you begin

Role required: discovery\_admin, Public Key infrastructure \(PKI\) admin, admin

## Procedure

1.  Navigate to **Workspaces** &gt; **Certificate Management**.

2.  Select the **Certificate Records** tab.

3.  Select **Certificate Authority**.

4.  Select **EJBCA ACME** in the table.


## Result

The UI is redirected to the certificate field and its Base URL.

## What to do next

Review the URL and confirm that it's not the standard default settings.

To connect with EJBCA, you must change the default URL to your specific environment \(env\) URL. If you still see the default setting, reconfigure your base API URL. For more information, see [Configure base API URL for EJBCA ACME](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/configure-base-api-url-for-ejbca-acme.md).

