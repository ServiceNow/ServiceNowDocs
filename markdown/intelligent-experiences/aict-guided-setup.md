---
title: Guided setup
description: Configure Super Intelligence Control Tower in a logical sequence and track your progress from a single summary page, instead of navigating separate Settings pages.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-guided-setup.html
release: brazil
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Guided setup

Configure Super Intelligence Control Tower in a logical sequence and track your progress from a single summary page, instead of navigating separate Settings pages.

## Key benefits

-   Track setup progress across all configuration areas from a single summary page, so you can see which items are complete and which remain.
-   Move between setup items in any order and complete them as your organization is ready, because each item's status is tracked independently rather than in a fixed sequence.
-   Start from default configuration where it's provided, and confirm or adjust it to fit your organization instead of configuring every item manually.
-   Review every configuration change made during setup, including the update set that captured it and who made it, from the Configuration activity list on the summary page.

## Setup areas

Guided setup organizes configuration into areas. Some areas contain smaller groups of setup items. For a list of every setup item and the topic to reference for more detail, see [Guided setup areas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-guided-setup-modules.md).

-   Users and roles: Assign users to the AI Stewards, AI Product Owners, and AI Risk and Compliance Managers groups.
-   AI asset inventory: Bring ServiceNow and external AI assets into your inventory, and decide which assets to manage.
    -   Discover external AI assets: Create connectors to discover AI agents from external AI platforms such as AWS, Azure, Copilot, Snowflake, and Google Cloud Platform \(GCP\) Vertex AI, for centralized governance. Set up traces, or add assets manually if a connector can't reach them.

        **Note:** The connectors item is available only when the com.sn\_ai\_disc and sn\_sgc\_central plugins are installed.

    -   Mark AI assets as Managed: Mark assets as managed manually, or set rules that mark discovered assets as managed automatically.
-   Value &amp; cost configuration: Configure the templates and cost inputs used to calculate the value your AI assets deliver.
-   ServiceNow AI settings: Configure data sharing, deployment approval, and AI model provider settings that apply across your instance.

Guided setup is visible only when the required plugins are installed.

## ServiceNow Otto for Setup

Guided setup opens in a configuration console in ServiceNow Otto for Setup. When you open a page from a setup step, such as creating a template or adding a user, the page opens inside the step. You can also ask the console to help with setup, such as updating data controls, builder controls, and managed-asset rules, and assigning users and roles.

-   **[Access guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-access-guided-setup.md)**  
Configure Super Intelligence Control Tower in a logical sequence and track your progress toward a complete setup.
-   **[Guided setup areas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-guided-setup-modules.md)**  
Area-by-area listing of the setup items in Super Intelligence Control Tower guided setup, with cross-references to the topic each item relates to.

**Parent Topic:**[Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring.md)

