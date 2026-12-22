---
title: Establish Microsoft Teams Graph connection on ServiceNow AI Platform
description: Integrate ServiceNow AI Platform instance and Microsoft Teams account by establishing a Microsoft Teams Graph connection.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/msim-micorsoft-team-requirements.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Integrate, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Establish Microsoft Teams Graph connection on ServiceNow AI Platform

Integrate ServiceNow AI Platform instance and Microsoft Teams account by establishing a Microsoft Teams Graph connection.

## Before you begin

If you want, you can use the same application that you created for SharePoint to establish the Microsoft Teams Graph connection.

Role required: admin, Azure admin

**Register a new application on Azure for Microsoft Teams Graph Connection**

## Procedure

1.  Sign in to [Azure](https://portal.azure.com/#home) portal using your Microsoft account.

2.  Navigate to **Azure Services** &gt; **Application Registration** &gt; **New Registration**.

3.  Enter name of the application.

    For example, Microsoft Teams Graph.

4.  Select the **Supported account types** option that applies to your organization.

    For example, select **Accounts in this organizational directory only \(ServiceNow only - Single tenant\)** option.

    **Note:** For information on supported account types, see [Register an application with the Microsoft identity platform](https://docs.microsoft.com/en-us/graph/auth-register-app-v2).

5.  Select **Web** from the Dropdown list under **Redirect URL**.

6.  Enter ServiceNow AI Platform instance redirect URL in the allowed redirect URL field.

    For example, https://&lt;&lt;InstanceName&gt;&gt;.service-now.com/oauth\_redirect.do

7.  Select **Register** to register your new application and verify that the **Overview** section is displayed.


-   **[Use certificate for authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-certificates-for-authentication.md)**  
Request an access token with a certificate credential.
-   **[Using Client Secret value](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-client-secret-value.md)**  
Use client secret value to configure the Graph application registry record.

**Parent Topic:**[Integrating Major Security Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/integrate-with-other-applications.md)

**Related topics**  


[Integrate Major Security Incident Management with Microsoft SharePoint]()

[Integrate Major Security Incident Management with Microsoft Teams]()

[Major Security Incident Management Conference Call Integration]()

