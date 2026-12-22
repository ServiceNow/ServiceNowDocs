---
title: AI Admin Center release notes
description: The ServiceNow AI Admin Center application is a single, AI‑native control hub that brings together other AI capabilities and configuration functions, helping administrators to set up and manage generative‑AI solutions from a unified experience. See the following sections for release notes by version.The December 2026 release adds user interface improvements to the Lux experience along with new capabilities to assist your AI adoption and management.The October 2026 release adds an enhanced user experience along with new capabilities to assist your AI adoption and management.The September 2026 release adds an enhanced user experience along with new capabilities to assist your AI adoption and management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/ai-admin-center-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 7
keywords: [AI Admin Center, Now Assist Center, AI, AI setup, AI Admin Center, Now Assist Center, AI, AI setup, AI Admin Center, Now Assist Center, AI, AI setup, AI Admin Center, Now Assist Center, AI, AI setup]
breadcrumb: [AI Experiences release notes, Product release notes]
---

# AI Admin Center release notes

The ServiceNow® AI Admin Center application is a single, AI‑native control hub that brings together other AI capabilities and configuration functions, helping administrators to set up and manage generative‑AI solutions from a unified experience. See the following sections for release notes by version.

## About AI Admin Center

-   Accelerate and simplify setup of your AI solutions in a unified experience. AI Admin Center enables you to work with multiple AI applications from a single experience.
-   Easy-to-use conversational interface to perform common admin tasks, from basic setup to proposed AI implementations to guided help.
-   Get started right away with guided quick-start use cases that appear as actionable cards on the home page. This gives both new and experienced administrators a clear starting point for enabling AI.
-   Automated assessment of your instance readiness helps you prepare for AI adoption. The readiness assessment enables you to assess whether updates, installations, or customizations on your instance could affect AI implementation. It helps you to identify configuration gaps, view actionable insights, measure readiness over time.
-   Analyze your instance data to identify automation opportunities that provide the greatest efficiency gains. View and activate prebuilt AI agents that match the opportunities, or create and deploy new AI agents for them.
-   Use the ServiceNow Otto conversational experience to perform admin tasks, set up AI solutions, troubleshootand resolve common issues, and get guided help.
-   Review and evaluate the readiness of your instance for AI adoption and instance upgrades.

See [AI Admin Center \(formerly Now Assist Center\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md) for more information.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

-   **Activation information**

    AI Admin Center is available from the ServiceNow® Store.

    For more information about the installation of AI Admin Center, see [Configuring AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-now-assist-center.md).


## Accessibility and localization

-   **Localization information**

    AI Admin Center supports machine translation. Localization is applicable to AI Admin Center in all languages supported by the ServiceNow AI Platform.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/intelligent-experiences-rn-landing.md)

## Version 6.3

The December 2026 release adds user interface improvements to the Lux experience along with new capabilities to assist your AI adoption and management.

### What's new

-   **[Discover uninstalled AI tools that support your automation opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-implement-automation-opportunity.md)**

    Select the **Include tools not available on instance** option in the opportunity details to match resolution steps with AI tools from plugins that aren’t installed on the instance.

-   **[Automation opportunity preflight check](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md)**

    Create or update a data source analysis configuration to automatically run a preflight check for it separate from the analysis run. Use the remediation steps to make the necessary updates to the configuration.

-   **[Intent analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-assistant-details.md)**

    View the intents detected in chat conversations on the **Intent** tab of an assistant’s analytics page under the **Performance** tab.

-   **[Assist usage analytics across instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-assist-consumption.md)**

    View account-level assist usage across all your instances.


### What's changed

-   **[AI readiness enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-ai-readiness.md)**

    Several changes are added in the Lux interface to improve the AI readiness experience.

    -   **Readiness** is renamed to **AI readiness** on the home page, side navigation panel, and AI readiness page.
    -   **Instance health** is renamed to **Adoption health** on the home page and AI readiness page.
    -   The **Blocking** rating is renamed to **Critical** for an AI readiness check.
-   **[Automation opportunities enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-automation-opportunities.md)**

    Several changes are added in the Lux interface to improve the automation opportunities experience.

    -   Automation opportunity discovery is turned off by default. A data source analysis must be set up and run successfully before automation opportunities display.
    -   The **Create new** button is renamed to **Create analysis** on the Automation opportunities settings page.
    -   The automation opportunities section of the home page and the automation opportunities page display separate tabs for opportunities.

        The **Top recurring issues** tab shows the recurring issues in your instance that can be helped by building a custom AI agent. The **Recommended AI agents** tab shows the prebuilt agents that you can activate to address multiple issues.

    -   The automation opportunity cards on the automation opportunities section of the home page are selectable in place of the **Review** button. The **Edit advisor settings** link is renamed to **Edit settings**.
    -   The statuses of automation opportunities are changed to **New**, **In progress**, and **Done** for top recurring issues. The statuses are **Active** and **Inactive** for recommended AI agents.
    -   The **Personalize columns** box is renamed to **Personalize fields** and it is divided into **Selected** and **Available** tabs.
-   **[Asset library enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-ai-assets.md)**

    Several changes are added in the Lux interface to improve the asset library experience.

    -   The **Create asset** button is moved under the individual asset tabs and renamed with the specific asset type. For example, **Create data asset** under the **Data assets** tab.
    -   Selecting the button to create an asset links directly to the related application, no longer opening an asset selection box.
-   **[Assist usage page enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-assist-consumption.md)**

    Several changes are added in the Lux interface to improve the assist management experience.

    -   **Assist consumption** is renamed to **Assist usage** on the Assist usage page and the side navigation panel.
    -   The **Overview** tab is divided into two views, **Current instance** and **All instances**, with separate widgets for each view.
-   **Analytics enhancements**

    Several changes are added in the Lux interface to improve the AI analytics experience.

    -   The **Performance Explorer** tab is renamed to **Performance** on the Analytics page.
    -   The **Agents** tab is renamed to **AI Agents &amp; Workflows** under the **Performance** tab.
    -   The **Performance** dashboard is updated to provide improved reports and labels on all three asset tabs.

### What's deprecated or removed

-   **[AI Admin Center Next Experience workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-workspace.md)**

    The Next Experience AI Admin Center workspace is planned for deprecation in a future release and will no longer be supported. Lux is the new experience for AI Admin Center.

-   **[Asset library tabs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-ai-assets.md)**

    The tabs and lists for topics, subflows, actions, and catalog items are removed from the asset library.

-   **[Automation opportunity cost savings on the home page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-automation-opportunities.md)**

    Cost savings estimates are removed from the automation opportunity cards on the home page.


## Version 6.1

The October 2026 release adds an enhanced user experience along with new capabilities to assist your AI adoption and management.

### What's new

-   **[AI readiness enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-ai-readiness.md)**

    Use the Instance health tab on the AI readiness page to view the installation integrity and version currency of your installed AI applications and perform the required repair actions. Use the Data quality page to view the status of data quality checks.

-   **[Upgrade readiness pre-check](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-plan-upgrade.md)**

    Use the upgrade readiness pre-check to plan and prepare your instance for an upgrade to a selected release and minimize post-upgrade remediation.

-   **[View prebuilt automations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-ai-assets.md)**

    View a list of prebuilt AI agents available for the automation opportunities on your instance.

-   **[System property registry](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-manage-system-properties.md)**

    View and edit the system properties of AI applications in your instance using the system property registry.

-   **[View assist consumption](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-assist-consumption.md)**

    View your total assist consumption for the instance, along with visualizations that show assists by asset, asset type, users, and departments.

-   **[Custom metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-custom-metric.md)**

    Define custom deflection metrics, configure deflection logic, and test definitions against live data. Map assistants to custom or default definitions and activate or deactivate custom definitions with automatic fallback to the default definition.

-   **[Intent discovery with AI agent matching](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-set-up-data-source.md)**

    Set up analysis of interaction data to identify intents, generate detection and resolution criteria for them, and provide a review workflow for intent curation and AI agent mapping.


### What's changed

-   **[Updated AI Admin Center experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-user-experience.md)**

    The new AI Admin Center experience provides a fresh look and feel, featuring revised pages and navigation to enhance your user experience. The Next Experience AI Admin Center workspace is still supported in this release.


### What's deprecated or removed

-   **[AI Admin Center Next Experience workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-workspace.md)**

    The Next Experience AI Admin Center workspace is planned for deprecation in a future release and will no longer be supported. Lux is the new experience for AI Admin Center.


## Version 6.0

The September 2026 release adds an enhanced user experience along with new capabilities to assist your AI adoption and management.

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


