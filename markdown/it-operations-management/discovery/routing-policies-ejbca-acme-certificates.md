---
title: Create routing policies for EJBCA ACME certificates
description: Automate your EJBCA ACME workflows by creating a routing policy that aligns with your Certificate Signing Requests \(CSRs\) to request, renew, and revoke certificates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/routing-policies-ejbca-acme-certificates.html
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

# Create routing policies for EJBCA ACME certificates

Automate your EJBCA ACME workflows by creating a routing policy that aligns with your Certificate Signing Requests \(CSRs\) to request, renew, and revoke certificates.

## Before you begin

Role required: discovery\_admin, Public Key infrastructure \(PKI\) admin, admin

## About this task

Streamline your certificate life-cycle workflow by filling out a routing policy form. This form configures your routing policy fields to make sure your Certificate Signing Request \(CSR\) aligns with the correct Certificate Authority \(CA\) routing policy.

**Note:** Routing policies cannot be deleted. To deactivate a routing policy, clear the **Is active** check box for the routing policy.

## Procedure

1.  Navigate to **All** &gt; **Certificate Management** &gt; **Certificate Routing Policies**.

2.  Select **New**.

3.  On the Certificate Routing Policy form, fill in the fields.

    For a description of the field values, see [Certificate routing policy form for EJBCA ACME](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/certificate-routing-policy-form-table.md).

    **Warning:** For your automated workflow to work, you must fill all required fields in your routing policy form. If you don't, your CSR requires manual steps. You can see all the fields and values at the [Certificate routing policy form for EJBCA ACME](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/certificate-routing-policy-form-table.md).

4.  Select **Submit**.


## What to do next

Navigate to **All** &gt; **Certificate Management** &gt; **Certificate Routing Policies**.

By locating your routing policy on the Certificate Routing Policies page, you validate your EJBCA ACME Certificate routing policy.

