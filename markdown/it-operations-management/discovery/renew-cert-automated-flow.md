---
title: Renew certificates using automated certificate management
description: Request renewal for a certificate and automatically retrieve the certificate for an application. This maintains secure and uninterrupted services as you extend the validity period of the certificate, preventing potential service disruptions due to expired certificates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/renew-cert-automated-flow.html
release: australia
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Automated certificate management for TLS certificates, Configure, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
---

# Renew certificates using automated certificate management

Request renewal for a certificate and automatically retrieve the certificate for an application. This maintains secure and uninterrupted services as you extend the validity period of the certificate, preventing potential service disruptions due to expired certificates.

## Before you begin

[Set up routing policy for automated certificate management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/setup-routing-policy.md) to ensure the Certificate Management catalog is enabled.

To renew an existing certificate, make sure the certificate has its extension details populated in the \[sn\_disco\_certmgmt\_certificate\_extension\] table. Currently, these details populate automatically by the Discovery DigiCert CA Pattern or for any certificates created through the automated flow. However, for Entrust certificates, this occurs when automatic certificates is enabled. See [Request certificates using automated flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/request-new-cert-automated-flow.md).

Role required: sn\_disco\_certmgmt.pki\_admin, sn\_disco\_certmgmt.pki\_approver, or sn\_disco\_certmgmt.pki\_user. The user must also be set as the assigned user or be a member of the assignment group on the certificate task.

**Note:** If the user does not meet the role and assignment condition, the task fails with the error: `Incorrect Renew Request`. Approvals are only supported in the Fulfiller approval experience.

## About this task

To renew an existing certificate, request a new certificate with the same details as the original certificate. Currently, there is no Renew API available for Entrust CA Gateway and Microsoft CA certificates. During a renewal request, a new certificate is generated internally with the same attributes as the selected certificate.

For renewing an existing certificate, CSR is required. The requester can either use an existing CSR if available or use a new CSR. If you want to use an existing CSR, use the same CSR to request a new certificate from the CA. If fields are entered using vault and Java APIs, the CSR is generated.

## Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Certificate Management** &gt; **Automated Flow**.

2.  Select **Renew Certificate \(Automated\)**.

3.  Provide details for the required fields: **CSR** and **Validity Period**.

4.  Fill in information on the form, and then select **Submit** to proceed with the order.


## Result

The system looks up the CA routing policy from the Routing Policy \[sn\_disco\_certmgmt\_routing\_policy\] table and creates a task in the New Certificate Tasks \[sn\_disco\_certmgmt\_new\_task\] table. The task is processed as follows:

-   If a single routing policy matches and all required details are available in the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table, the automated flow requests the renewed certificate from the CA.
-   The task requests approval when any of the following conditions apply: no single routing policy matches, the CSR domain name differs from the issued certificate domain name, or renewal details are missing from the Certificate Extension table. A user with the **sn\_disco\_certmgmt.pki\_approver** role must select **Approve &amp; Choose Routing Policy** to proceed.

The order ID is stored in the Certificate Task \[sn\_disco\_certmgmt\_certificate\_task\] table and the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table. For Entrust CA Gateway, the Certificate Serial Number and Enrollment ID are fetched and the Serial Number is stored in the Certificate Extension table. Every 30 minutes, the Track Certificate Order Status scheduled job runs and checks for status. This job applies to DigiCert, Microsoft CA, and CyberArk. Every 5 minutes, a scheduled job runs and marks failed certificate orders. Daily, a scheduled job runs and removes private keys from completed certificate tasks.

**Note:**

For Microsoft CA, a PowerShell step is used. This requires the com.glide.hub.action\_step.powershell plugin.

Certificates can't be renewed if the Certificate Authority, Order ID, or thumbprint details are missing from the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table. Discover the certificate via [Certificate Authority query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/run-cert-discovery.md) to populate the required details, then select the routing policy and approve the task.

