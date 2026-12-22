---
title: Explore Setup Agent
description: Setup Agent simplifies installing, configuring, and deploying ServiceNow products by automating setup, applying best practices, tracking progress, and packaging changes for production.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ia-explore.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Setup Agent, Get started, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Explore Setup Agent

Setup Agent simplifies installing, configuring, and deploying ServiceNow products by automating setup, applying best practices, tracking progress, and packaging changes for production.

## Setup Agent overview

Setup Agent offers a guided approach for installing, configuring, and deploying ServiceNow products. It streamlines the end‑to‑end setup by automating installation tasks, applying recommended configurations, monitoring setup progress, and preparing changes for production, making deployments more efficient and less manual.

This application is available to all users with Foundation SKUs for ITSM, CBS, ITOM, Employee Slate and ESM, and Pro+ SKUs for Simplified ITSM, ITOM and HRSD.

**Note:** Setup Agent supports tiered SKUs \(Advanced and Prime\) for ITOM, Simplified IT Service Management, HAM and CBS, including entitlement-driven flows and experiences.

The **Manage platform** navigation menu is organized into two sections: **Product Setup** and **Apps &amp; Tools**. Select **Overview** to return to Admin Home, or **All products** to access a dedicated, bookmarkable page listing all available products. Both options remain accessible regardless of the number of products associated with your instance.

Under **Product Setup**, Product Hubs appear in alphabetical order. The entries under **Apps &amp; Tools** are ordered by the teams responsible for those applications and tools.

For AI-native customer, the Get Guided Help banner appears on the Admin Home page. Select **Turn on Otto** from the banner to enable the Otto AI assistant.

\[Omitted image "ia-turn-otto.png"\] Alt text:

After the assistant is enabled, a confirmation message appears and the Otto chat icon becomes available in the header bar. Select the Otto chat icon to open the conversational interface and start a conversation. Enabling the Otto AI assistant is a one-time platform setting.

\[Omitted image "ia-after-otto-turn.png"\] Alt text:

Product cards on the Admin Home page provide separate options for accessing Product Hub and performing setup actions. Select a product title to open its Product Hub overview, regardless of the product's current state. For most products, the action button displays **Manage** when the product is ready for installation or requires attention. When the product is ready for configuration, the button displays **Configure**. Select **Configure** to open Configuration Console directly in the same window.

The Impact product card is pinned as the first product card on the Admin Home page and displays a Set Up First indicator. Currently, the card displays **Install** until installation is complete. After installation is complete, the button changes to **Configure**, providing direct access to Configuration Console. The remaining product cards appear in alphabetical order.

Zero touch install automatically installs Setup Agent along with selected applications and plugins for net new ServiceNow customers in supported non‑production instances, displays installation status, and enables users to begin configuration without manual setup. A contextual banner appears during initial onboarding to help you get started and you can dismiss it when you no longer need it.

For newly provisioned non-production instances, supported entitled applications for Impact, Vault, and IT Service Management \(ITSM\) are preinstalled based on the instance's entitlements. For the list of additional products and applications eligible for zero touch installation, see [Applications eligible for zero touch installation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-apps-zero-touch.md).

The conversational interface provides AI-assisted guidance for product setup and configuration. Access the Otto chat panel directly from Admin Home or other supported configuration experiences to get setup guidance and configure supported console items. For more information, see [Conversational product configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-conv-intfc.md).

The Setup Agent capability helps you with the following:

-   Automatic installation of the required products and implementation of default configurations.
-   Visually clear and modular UI for focused task management.
-   Provides an intuitive and critical tools interaction.
-   Ensures maintaining control with minimal effort by significantly improving task completion speed through centralized access and reduced navigation steps.
-   Supports customizations as per user entitlements.

## Setup Agent users

Setup Agent has the following roles.

|Users|Description|
|-----|-----------|
|admin|The admin role helps you assign product family specific roles to users|

See [ServiceNow Otto for Setup personas and role assignments](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2809388) depending on the product family for more information.

## Setup Agent benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Set up an application with Setup Agent|[Set up an application with Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-setup-apps.md)|admin|
|Set up ServiceNow Otto|[Set up ServiceNow Otto with Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-setup-now-assist.md)|admin|
|Upload update set batch file|[Manage update set for Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-update-set.md)|admin|
|Configure an application with Setup Agent|[Product modules configuration in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-bu-conf.md)|admin|
|General guidelines for Setup Agent|[General guidelines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-des-conf.md)|admin|

## What to explore next

To learn more about using Setup Agent, see:

-   [Administer Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-administer.md)
-   [Product modules configuration in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-bu-conf.md)
-   [Setup Agent references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-reference.md)

-   **[Conversational product configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-conv-intfc.md)**  
Use the conversational interface with Setup Agent to get AI-assisted guidance for product setup and configuration. Access the Otto chat panel directly from Admin Home or other supported configuration experiences.
-   **[Applications eligible for zero touch installation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-apps-zero-touch.md)**  
Zero touch install automatically installs supported applications on newly provisioned, non-production ServiceNow instances based on the entitlements available for the instance.

**Parent Topic:**[Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-landing.md)

