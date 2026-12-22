---
title: Attach a Java Key Store certificate for MS Teams
description: Enable the JWT Bearer Grant token authentication by attaching a valid Java Key Store \(JKS\) certificate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/attach-a-java-key-store-certificate-for-ms-teams.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use certificate for authentication, Establish Microsoft Teams Graph connection on ServiceNow AI Platform, Integrate, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Attach a Java Key Store certificate for MS Teams

Enable the JWT Bearer Grant token authentication by attaching a valid Java Key Store \(JKS\) certificate.

## Before you begin

Log in to your ServiceNow instance to perform the following procedure.

-   Valid Java Key Store certificate
-   Role required: admin

## Procedure

1.  Navigate to **System Definition** &gt; **Certificates**.

2.  Open the record **Microsoft Teams Connector Certificate**.

    Ensure to use the default record **Microsoft Teams Connector Certificate** only.

3.  Enter the password associated with the JKS file in **Key store password**.

4.  Select the attachments icon \(\[Omitted image "attachments-icon.png"\] Alt text: Attachments icon\) and attach the JKS certificate you had generated.

    For more information, see [Configure OAuth application in Microsoft Azure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/configure-oauth-application-in-microsoft-azure.md).

5.  Select **Validate Stores/Certificates**.

6.  Select **Update**.


**Parent Topic:**[Use certificate for authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-certificates-for-authentication.md)

