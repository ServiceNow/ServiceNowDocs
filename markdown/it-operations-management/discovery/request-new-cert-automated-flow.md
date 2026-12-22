---
title: Request certificates using automated flow
description: Request a new certificate and automatically retrieve the certificates for an application using automated certificate management. Certificate Inventory and Management Version 2.1.0 supports requesting certificates from DigiCert and Entrust CA Gateway. Version 2.3.2 also supports Microsoft CA.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/request-new-cert-automated-flow.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Automated certificate management for TLS certificates, Configure, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Request certificates using automated flow

Request a new certificate and automatically retrieve the certificates for an application using automated certificate management. Certificate Inventory and Management Version 2.1.0 supports requesting certificates from DigiCert and Entrust CA Gateway. Version 2.3.2 also supports Microsoft CA.

## Before you begin

-   Verify the certificate management catalog is enabled and that a routing policy is created.
-   For DigiCert only: Get a domain validated API key from DigiCert. If you submit a certificate request with a new domain that is not validated by DigiCert, the request status is displayed as Pending. When the automated flow can't fetch the certificate information, the request status is marked as Failed.
-   Role required: Certificate requester \[sn\_disco\_certmgmt.certificate\_requester\], PKI admin \[sn\_disco\_certmgmt.pki\_admin\], PKI user \[sn\_disco\_certmgmt.pki\_user\], or admin.

**Note:** Approvals are only supported in the Fulfiller approval experience at this time.

## Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Certificate Management**.

2.  Select **Automated flow**, and then select **Request New Certificate \(Automated\)**.

3.  Provide details for the mandatory fields: **CSR**, Certificate Purpose and **Validity Period**.

4.  Fill in or choose additional information related to CSR generation options, Certificate Format, PKCS12 condition on the form, and then select **Submit** to proceed with the order.

    The Routing Policy \[sn\_disco\_certmgmt\_routing\_policy\] table helps to fetch the CA routing policy ID. If a single routing policy ID is not returned, then the approver must select the routing policy and approve the task. For more information, see [Approve certificate tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/automated-cert-requests.md).

    This creates a certificate task which then triggers the automated flow. In the routing policy, if Approval Required field was checked, the task requires approval before the automated flow begins.


## Result

-   After the request is submitted, the automated flow makes the request to the CA to get the certificate.

    **Note:** Powershell Step is used for Microsoft CA. This requires the plugin: com.glide.hub.action\_step.powershell.

-   A record is created in the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table once the certificate is successfully fetched.
-   Every 30 minutes, the Track Certificate Order Status scheduled job runs and checks for status. This job applies to DigiCert, Microsoft CA, and CyberArk.
-   Every 5 minutes, a scheduled job runs and marks failed certificate orders.
-   Daily, a scheduled job runs and removes private keys from completed certificate tasks.
-   If the certificate is available, it is attached to the certificate task.
-   The certificate task is then marked Completed and a change request is created.
-   If multiple tasks are created for the same CSR and Allow Duplication is not checked in the routing policy, the task fails.
-   If the validity period exceeds the matched routing policy validity period, the task fails.

