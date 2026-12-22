---
title: AI Agent Advisor release notes
description: The ServiceNow AI Agent Advisor application is an AI solution that automatically discovers automation opportunities in your instance and helps you to deploy AI agents to implement them. See the following sections for release notes by version.The December 2026 release adds user interface improvements to the Lux experience along with new capabilities to assist your AI adoption and management.The October 2026 release adds the ability to view your automation opportunities in AI Agent Studio and deploy existing and custom AI agents for them in the agent builder.The September 2026 release adds features to help you configure data source analysis and view your automation opportunities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/ai-agent-advisor-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [AI Agent Advisor, Agent Miner, AI, AI agents, AI Agent Advisor, Agent Miner, AI, AI agents, AI Agent Advisor, Agent Miner, AI, AI agents, AI Agent Advisor, Agent Miner, AI, AI agents]
breadcrumb: [AI Experiences release notes, Product release notes]
---

# AI Agent Advisor release notes

The ServiceNow® AI Agent Advisor application is an AI solution that automatically discovers automation opportunities in your instance and helps you to deploy AI agents to implement them. See the following sections for release notes by version.

## About AI Agent Advisor

-   Quickly discover automation opportunities for your instance. AI Agent Advisor analyzes actual instance data to identify and propose AI automations that provide the greatest efficiency gains.
-   Match identified automation opportunities to existing AI agents on the platform, shortening the path from insight to action.
-   Create and deploy new AI agents to implement automation opportunities.

See [AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-agent-advisor-landing-page.md) for more information.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

-   **Activation information**

    AI Agent Advisor installs and runs automatically as part of the standard ServiceNow AI setup. AI Agent Advisor is available from the ServiceNow® Store.

    For more information about the installation of AI Agent Advisor, see [Configuring AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-ai-agent-advisor.md).


## Accessibility and localization

-   **Localization information**

    AI Agent Advisor supports machine translation. Localization is applicable to AI Agent Advisor in all languages supported by the ServiceNow AI Platform.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/intelligent-experiences-rn-landing.md)

## Version 1.6

The December 2026 release adds user interface improvements to the Lux experience along with new capabilities to assist your AI adoption and management.

### What's new

-   **[Discover uninstalled AI tools that support your automation opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-implement-automation-opportunity.md)**

    Select the **Include tools not available on instance** option in the opportunity details to match resolution steps with AI tools from plugins that aren’t installed on the instance.

-   **[Automation opportunity preflight check](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md)**

    Create or update a data source analysis configuration to automatically run a preflight check for it separate from the analysis run. Use the remediation steps to make the necessary updates to the configuration.


### What's changed

-   **[Automation opportunities enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-automation-opportunities.md)**

    Several changes are added in the Lux interface to improve the automation opportunities experience.

    -   The automation opportunities section of the home page and the automation opportunities page display separate tabs for opportunities.

        The **Top recurring issues** tab shows the recurring issues in your instance that can be helped by building a custom AI agent. The **Recommended AI agents** tab shows the prebuilt agents that you can activate to address multiple issues.

    -   The automation opportunity cards on the automation opportunities section of the home page are selectable in place of the **Review** button. The **Edit advisor settings** link is renamed to **Edit settings**.
    -   The statuses of automation opportunities are changed to **New**, **In progress**, and **Done** for top recurring issues. The statuses are **Active** and **Inactive** for recommended AI agents.
    -   The **Personalize columns** box is renamed to **Personalize fields** and it is divided into **Selected** and **Available** tabs.
-   **[Automation opportunities settings enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md)**

    Several changes are added in the Lux interface to improve the automation opportunities settings.

    -   Automation opportunity discovery is turned off by default. A data source analysis must be set up and run successfully before automation opportunities display.
    -   The **Create new** button is renamed to **Create analysis** on the Automation opportunities settings page.

### What's deprecated or removed

-   **[AI Admin Center Next Experience workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-workspace.md)**

    The Next Experience AI Admin Center workspace is planned for deprecation in a future release and will no longer be supported. Lux is the new experience for AI Admin Center.

-   **[Automation opportunity cost savings on the AI Admin Center home page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-automation-opportunities.md)**

    Cost savings estimates are removed from the automation opportunity cards on the AI Admin Center home page.


## Version 1.5

The October 2026 release adds the ability to view your automation opportunities in AI Agent Studio and deploy existing and custom AI agents for them in the agent builder.

### What's new

-   **View automation opportunities in AI Agent Studio**

    View automation opportunities on the AI Agent Studio home page. Select the opportunity to create a custom AI agent or edit an existing AI agent in the agent builder.


### What's changed

-   **Updated AI Admin Center experience**

    The new AI Agent Advisor experience in AI Admin Center provides a fresh look and feel, featuring revised pages and navigation to enhance your user experience. The Next Experience AI Admin Center workspace is still supported in this release.


### What's deprecated or removed

-   **[AI Admin Center Next Experience workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-workspace.md)**

    The Next Experience AI Admin Center workspace is planned for deprecation in a future release and will no longer be supported. Lux is the new experience for AI Admin Center.


## Version 1.4

The September 2026 release adds features to help you configure data source analysis and view your automation opportunities.

### What's new

-   **[Automation opportunities enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-view-automation-opportunities.md)**

    Use the automation opportunities enhancements to refine your view and identify opportunities. The automation opportunities list shows quick-select filters. The Resolution steps page for an automation opportunity is enhanced to show matched opportunities for default AI agents, agent status, and tooltips with links.

-   **[Delete custom data set analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-agent-advisor-delete-data-source.md)**

    Delete a custom data source analysis that you no longer want to run for automation opportunity discovery.


### What's deprecated or removed

-   **[Calculate savings projections for automation opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-set-up-data-source.md)**

    Use a single savings profile formula when configuring custom data sets for automation opportunity discovery. Multiple savings projections are no longer supported.

-   **[Daily recommendation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-set-up-data-source.md)**

    The daily recommendation is no longer visible. Only three default configurations are available for custom data sets.


