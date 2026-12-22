---
title: Activate MS Teams chat connector for MS Teams Graph Spoke user
description: If you are an existing user, then follow the procedure in this section to activate Microsoft Teams chat connector for MS Teams Graph Spoke user.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/activate-microsoft-teams-chat-connector-for-existing-users.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Using Client Secret value, Establish Microsoft Teams Graph connection on ServiceNow AI Platform, Integrate, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Activate MS Teams chat connector for MS Teams Graph Spoke user

If you are an existing user, then follow the procedure in this section to activate Microsoft Teams chat connector for MS Teams Graph Spoke user.

## Before you begin

Complete this procedure only if your ServiceNow environment already has Microsoft Teams Graph Spoke configured for another integration \(for example, Virtual Agent or HR Service Delivery\). If this is a fresh Microsoft Teams integration, this procedure is not required.

Role required: Azure admin \(for the Azure portal permission steps\),admin\(for the ServiceNow OAuth token refresh steps\)

## Procedure

1.  **If you are an existing Microsoft Teams Graph Spoke user, follow the below steps:**

    -   Navigate to your registered application on Azure portal which is used by Microsoft Teams Graph Spoke.
    -   Navigate to **API Permissions** section to configure the required API permissions.
    -   Select **Add a permission**.
    -   Select **Microsoft Graph**.
    -   To use the Microsoft Teams Connector application, you need to add two more delegated permissions to your application from the Azure portal: "ChannelMember.ReadWrite.All" and "TeamMember.ReadWrite.All".
    -   After adding the above required permissions, select **Grant admin consent**.
    **Configure MS Teams on ServiceNow AI Platform Instance for an existing user:**

    -   Navigate to **Connection &amp; Credential Aliases**.
    -   Select **Microsoft Teams Spoke** record.
    -   Select the Credential record associated with Microsoft Teams Spoke.
    -   Select **Get OAuth Token**. A confirmation message displays that the OAuth Refresh token is available.
    As an existing user, you have now completed integrating Microsoft Teams chat connector application with Microsoft Teams Graph API.


**Parent Topic:**[Using Client Secret value](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-client-secret-value.md)

