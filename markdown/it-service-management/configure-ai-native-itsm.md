---
title: Configure ITSM experiences in Simplified IT Service Management
description: Configure requester, fulfiller, and platform experiences from the Configure IT Service Management page using guided configuration or the conversational AI agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/configure-ai-native-itsm.html
release: australia
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure and integrate, Simplified IT Service Management, IT Service Management]
---

# Configure ITSM experiences in Simplified IT Service Management

Configure requester, fulfiller, and platform experiences from the Configure IT Service Management page using guided configuration or the conversational AI agent.

## Before you begin

Role required: See the configuration topics for each area.

Ensure that both the Setup Agent and the relevant IT Service Management application based on your subscription are installed on your ServiceNow instance.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **Admin** &gt; **Admin Home**.

2.  From the **Manage your products** section, select IT Service Management.

    \[Omitted image "aiNativegetStartedwithInstall.png"\] Alt text: Set up Simplified ITSM application

3.  On the Product Hub page for IT Service Management, from the **Configure your product** section, select **Configure**.

    \[Omitted image "ai-native-configure-product-hub.png"\] Alt text: configuring IT Service Management

4.  From the Configure IT Service Management page, perform any of the following tasks.

<table><thead><tr><th align="left" id="d450290e145">

Choice

</th><th align="left" id="d450290e148">

Description

</th></tr></thead><tbody><tr><td id="d450290e154">

**Configuration summary in the left navigation pane**

</td><td>

Provides the summary of configuration activity and progress.

</td></tr><tr><td id="d450290e163">

**Configure with AI**

</td><td>

Configures Simplified IT Service Management using the Now Assist agent. It also displays all available AI agents in IT Service Management. Ensure that the ServiceNow Otto with Setup Agent application is installed. See [Set up ServiceNow Otto with Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/ia-setup-now-assist.md).

</td></tr><tr><td id="d450290e196">

**Configurations for Platform setup, employee, and fulfiller experiences in the left navigation pane**

</td><td>

For each module in the left navigation pane, view the default configurations \(if available\) and modify if necessary. -   Platform setup and integrations. See [Platform module configuration in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/ia-config-platform-il.md).
-   Employee experience. See [Configuring the employee experience in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/configuring-employee-experience-ai-native-itsm.md).
-   Fulfiller experience. See [Configuring the fulfiller experience in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/configuring-fulfiller-experience-ai-native-itsm.md).
For information about configuration page options, see [Understand the Configuration page flow in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/ia-configure-il.md).

**Important:** For each configuration, use the guided configuration experience or the conversation AI agent \(if available\). You can use the conversation AI agent by selecting **Configure with AI** on that configuration UI page. For information about AI agents for configurations, see [AI agents and agentic workflows in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/agents-ai-native-it-service-desk.md).

</td></tr><tr><td id="d450290e264">

**Package and download**

</td><td>

Packages all configuration changes into an update set \(XML file\) and downloads it. You can upload this file for simplified migration to another instance.

</td></tr></tbody>
</table>    \[Omitted image "ai-native-config-summary.png"\] Alt text: Configuring ITSM


-   **[Configuring the employee experience in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/configuring-employee-experience-ai-native-itsm.md)**  
Configure an AI-first employee experience across the employee portal, service channels, Virtual Agent, catalog items, and surveys.
-   **[Configuring the fulfiller experience in Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/configuring-fulfiller-experience-ai-native-itsm.md)**  
Configure an AI-first fulfiller experience across incident, request, problem, change, and other IT service management workflows.

**Parent Topic:**[Configuring Simplified IT Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/configuring-ai-native-itsm.md)

