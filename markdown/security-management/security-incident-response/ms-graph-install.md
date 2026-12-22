---
title: Install and configure the ServiceNow application for Microsoft Graph Security API alert ingestion integration
description: Before you run the integration on your ServiceNow AI Platform instance, complete these installation and configuration steps so the application properly integrates with the Security Incident Response and Security Operations products on your ServiceNow AI Platform instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/ms-graph-install.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [Microsoft Graph Security API, installation, configuration]
breadcrumb: [Set up instance, Microsoft Graph Security API alert ingestion integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Install and configure the ServiceNow application for Microsoft Graph Security API alert ingestion integration

Before you run the integration on your ServiceNow AI Platform® instance, complete these installation and configuration steps so the application properly integrates with the Security Incident Response and Security Operations products on your ServiceNow AI Platform instance.

## Before you begin

Role required: sn\_si.admin

## Procedure

1.  If you have not installed the Microsoft Graph Security API application from the ServiceNow Store for the integration, see [Install a Security Operations integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/install-non-core-apps.md) and follow the steps to install it.

2.  After you have successfully installed the application, navigate to **Integrations** &gt; **Integrations Configurations** and locate the Microsoft Graph Security API - Alert Ingestion tile.

    \[Omitted image "ms-graph-config-tile.png"\] Alt text: Microsoft Graph Security API: configure

3.  To configure the application, select **Configure**.

4.  In the Alert Ingestions Configuration dialog that is displayed, fill in the fields.

<table id="choicetable_rrp_bwk_kdb"><thead><tr><th align="left" id="d71022e148">

Field

</th><th align="left" id="d71022e151">

Description

</th></tr></thead><tbody><tr><td id="d71022e157">

**Name**

</td><td>

Name of the Microsoft Azure Cloud instance. You can enter only alphanumeric values and hyphens \(-\) in this field.

</td></tr><tr><td id="d71022e172">

**Tenant ID**

</td><td>

The Microsoft Azure Tenant ID. This is the instance from which all the alerts in the Microsoft Azure portal are retrieved.

</td></tr><tr><td id="d71022e187">

**Client ID**

</td><td>

The Client ID for the application that you have registered in the Microsoft Azure portal. See [Configure the Microsoft Azure portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/ms-graph-configure-azure.md) for details.

</td></tr><tr><td id="d71022e212">

**Client Secret**

</td><td>

The password for your registered application.

</td></tr></tbody>
</table>5.  Select **Submit**.

    After it is successfully validated and submitted, each alert ingestions server configuration is saved on the Security Integrations page as a tile. If your saved configuration tiles are not displayed on the Security Integrations page, on the top right corner of the page, from the Show Configurations list, select **Yes**.


## What to do next

You have successfully installed and configured the application. The next step is to create an alert profile.

