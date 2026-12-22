---
title: Install the NIST RMF Use Case Accelerator
description: The NIST RMF Use Case Accelerator is used with the GRC core applications: Policy and Compliance Management, Risk Management, and Audit Management applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/install-nist-rmf.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [NIST RMF Use Case Accelerator, GRC use case accelerators, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Install the NIST RMF Use Case Accelerator

The NIST RMF Use Case Accelerator is used with the GRC core applications: Policy and Compliance Management, Risk Management, and Audit Management applications.

## Before you begin

Role required: none.

**Note:** Starting with version 10.1.0, the NIST RMF Use Case Accelerator will be supported only for customers who currently use the product. New and existing customers should consider using the GRC: Continuous Authorization Monitoring application. For details, [Continuous Authorization and Monitoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/continuous-risk-monitoring/grc-cam-landing-page.md).

Complete the following setup checklist prior to installation. These setup tasks are required for a smooth installation.

<table id="table_csf_install"><thead><tr><th>

Setup task

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Verify that the following applications have been installed:-   Policy and Compliance Management
-   Risk Management
-   Audit Management

</td><td>

To verify that these applications are activated, navigate to **Subscription Management** &gt; **Subscriptions** in your instance. The list displays the subscriptions your organization has purchased.

 For more information about the setup and activation of the Risk Management plugin, see [Install Risk Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/install-risk-store-app.md)

</td></tr><tr><td>

Verify that you have the required roles.

</td><td>

The System Admin \(admin\) assigns the following roles:

-   Policy and Compliance Management roles
    -   Attestation Creator \(sn\_compliance.attestation\_creator\)
    -   Compliance Administrator \(sn\_compliance.admin\)
    -   Compliance Developer \(sn\_compliance.developer\)
    -   Compliance Manager \(sn\_compliance.manager\)
    -   Compliance Reader \(sn\_compliance.reader\)
    -   Compliance User \(sn\_compliance.user\)
-   Risk Management roles
    -   Risk Admin \(sn.risk.admin\)
    -   Risk Reader \(sn.risk.reader\)
    -   Risk Manager \(sn.risk.manager\)
    -   Risk User \(sn.risk.reader\)
-   Audit Management roles
    -   Audit Admin \(sn\_audit.admin\)
    -   Audit Developer \(sn\_audit.developer\)
    -   Audit Manager \(sn\_audit.manager\)
    -   Audit User \(sn\_audit.user\)
    -   External Auditor \(sn\_audit.external\_auditor\)

</td></tr></tbody>
</table>## Procedure

1.  Log in to the instance you want to install the application on.

2.  Navigate to **System Applications** &gt; **All Available Applications** &gt; **All**.

3.  Locate the **GRC: NIST RMF Accelerator** application.

4.  If you want to load demo data, select the **Demo Data** check box.

5.  Click **Install**.


**Parent Topic:**[NIST RMF Use Case Accelerator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/grc-and-nistrmf-usecase-accelerator.md)

