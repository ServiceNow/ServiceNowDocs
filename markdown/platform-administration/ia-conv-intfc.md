---
title: Conversational product configuration
description: Use the conversational interface with Setup Agent to get AI-assisted guidance for product setup and configuration. Access the Otto chat panel directly from Admin Home or other supported configuration experiences.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ia-conv-intfc.html
release: brazil
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
breadcrumb: [Explore, Setup Agent, Get started, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Conversational product configuration

Use the conversational interface with Setup Agent to get AI-assisted guidance for product setup and configuration. Access the Otto chat panel directly from Admin Home or other supported configuration experiences.

Access the Otto chat panel in any of the following ways:

-   From Admin Home, select the Otto chat button in the header bar to open the conversational interface. If the Otto AI assistant isn't enabled, use the Get Guided Help banner to turn on Otto first. After the assistant is enabled, the Otto chat icon becomes available in the header bar.
-   From Product Hub, select **Configure** to access Configuration Console. The Otto chat panel opens automatically with Configuration Console. See [Understand the Configuration page flow in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-configure-il.md) for more information.
-   From Configuration Console, select **Configure with AI** for a console item that supports AI-assisted configuration to work with Setup Agent on the selected configuration. See [Understand the Configuration page flow in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-configure-il.md) for more information.

From Admin Home, use the Otto chat panel to get product setup or configuration guidance. The information provided depends on whether a setup page is available:

-   Setup page available: Otto chat panel provides information about the product and the available setup areas. You can review the setup areas and start configuring an area from the conversation.
-   Setup page not available: Otto chat panel provides information about the product and its installed applications and provides guidance to help you determine the next action.

From Configuration Console, use the Otto chat panel to provide configuration details. For console items that support AI-assisted configuration, select **Configure with AI** to start AI-assisted configuration for the selected console item. Otto evaluates the existing configuration, retains applicable settings, and prompts you for additional information or clarification when required. You can also request configuration options and examples to help determine the appropriate settings. Before applying configuration changes, Otto provides a summary of the proposed configuration for review. Changes aren't applied until you approve the proposed configuration. After approval, Otto provides information about the completed changes and identifies any changes that couldn't be completed.

For example, you're a change manager and Incident Management is already configured. You want to establish change governance and prepare for an audit before Q1. Provide your requirements for the change freeze period, standard and emergency changes, change team, and CAB. Otto evaluates the existing configuration, prompts you for the required configuration decisions, and provides configuration options and examples when requested. Otto then presents a summary of the proposed configuration. Review and approve the proposed configuration to apply the changes.

-   **[Access product setup and configuration information with ServiceNow Otto](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-conv-intfc-steps.md)**  
Use the ServiceNow Otto chat panel from Admin Home to get AI-assisted guidance for setting up or configuring a product.

**Parent Topic:**[Explore Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-explore.md)

