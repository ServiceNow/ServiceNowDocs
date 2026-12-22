---
title: Understand Solution navigation and layout
description: The solution navigation sidebar and layout settings control how buyers move between configurations and determine which controls apply to the entire solution vs. individual configurations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/solution-navigation-layout.html
release: brazil
topic_type: concept
last_updated: "2026-12-05"
reading_time_minutes: 3
keywords: [solution navigation, solution navigation sidebar, layout, solution configuration]
breadcrumb: [Navigate within a solution, Using solutions: the buyer workflow, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Understand Solution navigation and layout

The solution navigation sidebar and layout settings control how buyers move between configurations and determine which controls apply to the entire solution vs. individual configurations.

## How navigation works in a solution

The solution navigation sidebar automatically appears when the first child configuration is added to a solution session. The sidebar lists all configurable products in the current session, including the solution root. Buyers click any item to navigate to that configuration's view.

The sidebar also displays a **View Full Solution** button that buyers can click to see the consolidated bill of materials for the entire solution.

Buyers can also navigate to a configuration by clicking its configurable product entry in the solution BOM itself.

## Layout inheritance and configuration display

Each configuration in a solution displays its own layout, as defined by the blueprint associated with that configuration. When you configure blueprints, you do not need to perform any additional configuration to enable the solution navigation sidebar — it appears automatically.

However, some layout elements apply globally to the entire solution:

-   Header, background style, and branding come from the solution root layout and display consistently across all configurations.
-   Currency display settings in the root layout apply to all child configurations.
-   Default Product List display comes from the root layout \(and is replaced by the sidebar's **View Full Solution** button when the solution BOM is viewed\).
-   This can be customized on the default Product List component of the Solution Root, in the **Solution Settings** section.
-   Columns displayed in the Solution BOM will follow the settings on the default Product List of the Solution Root.
-   If you want to display an additional product list, add it in a tier on the layout of the blueprint. This Product List will be scoped to that Configuration and any Child Configurations.

## Header action scope

The header actions in the solution root layout have different scopes depending on the action:

-   **Solution-wide actions**
    -   **Save** — Saves the entire solution with all product selections across all configurations.
    -   **Cancel** — Cancels the entire solution session, discarding all changes in all configurations.
-   **Configuration-specific actions**
    -   **Reset** — Resets only the currently viewed configuration to its initial state.
    -   **Validate** — Validates only the currently viewed configuration \(if a validation enrichment exists on that blueprint\).
    -   **Change Layout** — Switches the layout for only the currently viewed configuration.

## Solution navigation sidebar controls

Depending on your solution design, buyers may see additional controls in the sidebar:

-   Add: Create a new blank configuration node.
-   Clone: Duplicate an existing configuration node and all its child configurations.
-   Delete: Remove a configuration node from the sidebar.

These controls appear alongside the configuration list and allow buyers to manage set-based solutions dynamically. For detailed information about each control, when it appears, and its scope, see [Node cloning for solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/node-cloning-for-solution-configuration.md).

## How to use solution configuration

-   See [Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md) to understand how buyers initiate a solution session.
-   See [Navigate within a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/navigate-solution.md) for step-by-step navigation instructions.
-   See [View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md) to understand how to access the consolidated product view.

**Parent Topic:**[Navigate within a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/navigate-solution.md)

