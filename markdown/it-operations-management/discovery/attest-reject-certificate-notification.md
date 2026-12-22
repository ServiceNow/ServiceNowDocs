---
title: Attest or reject certificate ownership via email
description: Attest or reject ownership of a certificate from your certification attestation email notification.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/attest-reject-certificate-notification.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "0256-02-22"
reading_time_minutes: 1
breadcrumb: [Certificate attestation for certificate owners, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Attest or reject certificate ownership via email

Attest or reject ownership of a certificate from your certification attestation email notification.

## Before you begin

-   Verify that your system is configured to send certificate attestation notifications. For more information, see [Configure certificate attestation reviews](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/configure-certificate-attestation.md)
-   Role required: pki\_admin or admin

## Procedure

1.  Select **Review CIs** in your email notification.

2.  Select each certificate by selecting the check box next to it.

3.  Select **Attest**.

4.  Select all certificates you want to reject.

5.  Select **Reject**

6.  In the text box that appears, explain why you are rejecting the certificate.

7.  Select **Submit**.

8.  In the Submit Attestation confirmation window, select **Submit**.


## Result

For the certificates that you attest ownership, you receive further notifications at monthly intervals, unless otherwise configured. For the certificates that you reject ownership, you no longer receive certificate attestation notifications.

