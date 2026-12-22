---
title: Configure Autonomous Engineer
description: Configure Autonomous Engineer by installing it from the ServiceNow Store and enabling the features required for planning and parallel execution on your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/configure-autonomous-engineer.html
release: australia
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 3
keywords: [Autonomous Engineer, Build Agent, configure, install, agent packs, ServiceNow Studio, setup]
audience: programmer
breadcrumb: [Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Configure Autonomous Engineer

Configure Autonomous Engineer by installing it from the ServiceNow Store and enabling the features required for planning and parallel execution on your instance.

Autonomous Engineer is a separate application available in the ServiceNow Store. Installing Autonomous Engineer also installs Build Agent as a dependency. Configuring Autonomous Engineer involves installing the application and confirming the required roles and permissions.

## Prerequisites

Before configuring Autonomous Engineer, verify the following:

-   Autonomous Engineer is installed on your instance. For installation instructions, see [Install Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/install-autonomous-engineer.md).
-   You have the admin role.

## Installation

For installation steps, see [Install Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/install-autonomous-engineer.md).

## Agent packs

Autonomous Engineer uses agent packs with platform knowledge to run implementations. You don't install agent packs. They ship as part of each release, and Autonomous Engineer activates the right pack when it needs it. For more information, see [Agent packs for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).

## Settings

Because Autonomous Engineer uses Build Agent as its execution layer, both products share the same settings. Use the following topics to configure settings for Autonomous Engineer:

-   [Configure web search for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-settings.md)
-   [Connect Autonomous Engineer to a supported MCP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-connect-mcp-server.md)
-   [Configure custom skills and rules for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-configure-custom-skills-rules.md)
-   [Configure auto test prompting and UI tests for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-config-testing.md)

-   **[Install Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/install-autonomous-engineer.md)**  
Install Autonomous Engineer from the ServiceNow Store to make it available on your instance.
-   **[Properties, tables, and roles installed with Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-properties-installed-with.md)**  
Installing Autonomous Engineer also installs Build Agent, which adds system properties that control operational settings and resource limits. Tables store chat, message, checkpoint, and telemetry data. Roles define access control for properties and features.
-   **[Autonomous Engineer plugins](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-plugins.md)**  
Autonomous Engineer requires the plugins that Build Agent requires, and the required plugins vary by version.
-   **[Configure web search for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-settings.md)**  
Enable the web search tool so that Autonomous Engineer can search the public web and retrieve relevant information when responding to queries.
-   **[Configure auto test prompting and UI tests for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-config-testing.md)**  
Configure test settings to enable automatic test prompting and execution of UI tests in Autonomous Engineer.
-   **[Enable auto-advance for work item execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/enable-auto-advance.md)**  
Configure Autonomous Engineer to advance dependent work items to the pending review state without waiting for a parent work item to reach the completed state.
-   **[Configure custom skills and rules for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-configure-custom-skills-rules.md)**  
Create and manage custom skills and rules, or instructions to control how Autonomous Engineer behaves during a session. Rules are preloaded into every session automatically. Skills are available on demand when you or the agent invokes them by name.
-   **[Connect Autonomous Engineer to a supported MCP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-connect-mcp-server.md)**  
Connect a supported MCP server to Autonomous Engineer to access external tools and resources when planning and implementing apps.

**Parent Topic:**[Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/autonomous-engineer.md)

