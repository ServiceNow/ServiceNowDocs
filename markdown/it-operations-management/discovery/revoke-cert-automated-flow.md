---
title: Revoke certificates using automated certificate management
description: Revoke certificate for an application. Revocation doesn't require approval if order Id and certificate Id are present in the Certificate Extension table. If order Id and certificate Id aren't present in the Certificate Extension table, then you need approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/revoke-cert-automated-flow.html
release: australia
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Automated certificate management for TLS certificates, Configure, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
---

# Revoke certificates using automated certificate management

Revoke certificate for an application. Revocation doesn't require approval if **order Id** and **certificate Id** are present in the Certificate Extension table. If **order Id** and **certificate Id** aren't present in the Certificate Extension table, then you need approval.

## Before you begin

[Set up routing policy for automated certificate management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/setup-routing-policy.md) to ensure the Certificate Management catalog is enabled.

To revoke an existing certificate, make sure the certificate has its extension details populated in the \[sn\_disco\_certmgmt\_certificate\_extension\] table. You don't need to include an endpoint URL. The system will automatically hardcode the revoke URLs for the discovery. Currently, these details populate automatically by the Discovery DigiCert CA Pattern or for any certificates created through the automated flow. However, for Entrust certificates, this only works if you [Request certificates using automated flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/request-new-cert-automated-flow.md).

Role required: sn\_disco\_certmgmt.pki\_admin, sn\_disco\_certmgmt.pki\_approver, or admin

**Note:** Currently, approvals are only supported in the Fulfiller approval experience.

## Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Certificate Management** &gt; **Automated Flow**.

2.  Select **Revoke Certificate \(Automated\)**.

3.  Enter the Issued Certificate which you want to revoke \(for instance: www.undefined.com\).

    Multiple Certificates can be selected for revoking.

4.  Provide an appropriate reason for revoking the certificate.

    For Microsoft CA the reason should be an integer. If any other value is given, a default value of 0 will be used which means unspecified.

5.  To place the revoke order, select **Submit**.

6.  In the confirmation pop-up, select **OK**.


## Result

The system creates a revocation task. The task is processed as follows:

-   If **order Id** and **certificate Id** are present in the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table, revocation does not require approval and proceeds automatically.
-   If **order Id** and **certificate Id** aren't present, or if the serial number for Entrust CA Gateway is missing, the task requests approval. A user with the **sn\_disco\_certmgmt.pki\_approver** role must select **Approve &amp; Choose Routing Policy** to proceed.

The system maps the certificate to the CA based on the routing policy and triggers the revocation using the CA APIs. Details are stored in the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table and the certificate status is set to revoked. Every 30 minutes, the Track Certificate Order Status scheduled job runs and checks for status. This job applies to DigiCert, Microsoft CA, and CyberArk. Every 5 minutes, a scheduled job runs and marks failed certificate orders. Daily, a scheduled job runs and removes private keys from completed certificate tasks.

**Note:** Certificates can't be revoked if the Certificate Authority or Certificate Id details are missing in the Certificate Extension \[sn\_disco\_certmgmt\_certificate\_extension\] table. For Entrust CA Gateway, certificates can't be revoked if the serial number is missing. Discover the certificate via [Certificate Authority query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/run-cert-discovery.md) to populate the required details, then select the routing policy and approve the task.

