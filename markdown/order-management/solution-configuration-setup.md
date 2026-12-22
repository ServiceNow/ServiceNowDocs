---
title: Setting up Solution configuration
description: Understand the admin setup workflow for solution configuration, including prerequisites, the three essential configuration tasks, and what admins enable for end users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/solution-configuration-setup.html
release: brazil
topic_type: concept
last_updated: "2026-12-05"
reading_time_minutes: 5
keywords: [solution configuration setup, admin workflow, prerequisites, enable solution configuration, configurable product actions, field mappings, blueprint hierarchy]
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Setting up Solution configuration

Understand the admin setup workflow for solution configuration, including prerequisites, the three essential configuration tasks, and what admins enable for end users.

## Solution configuration setup overview

Solution configuration is an environment-level feature that allows admins to link multiple blueprints into connected configuration sessions. Setting up solution configuration involves three main tasks: enabling the feature in your environment, creating the blueprint links through configurable product actions, and defining how data flows between blueprints through field mappings.

Once configured, solution configuration provides end users with a seamless experience—they launch a single root product and work through multiple related configurations without needing to restart or re-launch. The configuration navigation sidebar appears automatically, and all configurations are saved together as a unified solution.

## Admin responsibilities in solution configuration

As a ServiceNow CPQ admin, your role in solution configuration setup includes:

-   Enabling the feature: Request feature enablement from ServiceNow Support for your environment\(s\).
-   Designing the blueprint hierarchy: Plan which blueprints will be parent blueprints, which will be child blueprints, and how they link together.
-   Creating configurable product actions: Define the conditions that trigger child configuration creation and specify which blueprint each action uses.
-   Defining field mappings: Decide which values should flow from parent blueprints to child blueprints and set up those mappings.
-   Testing and deploying: Verify the configuration works correctly, then deploy to production.

## Prerequisites for setup

Before you begin setting up solution configuration, ensure you have:

-   Admin role in your ServiceNow CPQ environment
-   Access to the blueprint admin console
-   Knowledge of your existing blueprint structure and product catalog
-   A clear plan for which blueprints will be parent/child and their relationships
-   Solution configuration enabled in your environment \(request from Support\)

## Three-step setup workflow

Solution configuration setup follows a logical sequence of three tasks, each building on the previous one:

-   **Step 1: Enable solution configuration \(prerequisite\)**

    Solution configuration is off by default. Contact ServiceNow Support to request enablement for your environment. After support enables it, verify that the **Configurable Product Action** option appears in the product action type selector. See [Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md) for detailed steps.

-   **Step 2: Create configurable product actions \(core configuration\)**

    Create configurable product actions on your parent blueprints to link them to child blueprints. Each action specifies a child blueprint and a condition that triggers its creation. When a buyer's configuration meets the condition, a child configuration is automatically added to the solution. See [Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md) for detailed steps.

-   **Step 3: Define field mappings**

    To pass values from parent blueprints to child blueprints, define field mappings on each configurable product action. This enables data to flow automatically—when a buyer fills in a value in the parent configuration, the mapped child field is populated. Field mappings are optional but provide a better user experience. See [Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md) for detailed steps.


## What admins enable for end users

When you set up solution configuration, end users experience these improvements:

-   Seamless multi-blueprint workflow: Buyers launch a single root product and work through child configurations without restarting or re-launching the application.
-   Automatic child configuration creation: When rule conditions are met, child configurations are added automatically—no manual steps required.
-   Solution navigation sidebar: A sidebar appears with all configurations in the solution, allowing buyers to navigate between them easily, and in set-based configurations, to clone or manage nodes.
-   Unified bill of materials: When a configuration becomes a solution, the **View Full Solution** button shows the entire aggregated BOM across all configurations.
-   Automatic data propagation: If field mappings are defined, values flow automatically from parent to child when configurations are created and when source values change.

## Common setup scenarios

Solution configuration setup varies based on your business needs:

-   Simple hierarchy \(1 parent + 1 child\): A root computer blueprint has one child blueprint for adding storage. Enable feature → create Configurable Product Action \(CPA\) → map fields.
-   Multi-level hierarchy \(up to 4 levels\): A parent blueprint has multiple child blueprints; some child blueprints have their own children. Plan the hierarchy upfront, then set up each parent-child link independently.
-   Set-based configurations: When child blueprints are set-based, buyers can clone nodes in the sidebar. Set up the CPA once; cloning is automatic.
-   Complex field mapping: If parent and child blueprints share many fields, define mappings to pass values automatically, reducing buyer re-entry.

## Key design considerations before setup

-   Hierarchy depth: Maximum 4 levels \(including root\). Plan your blueprint structure to fit within this limit.
-   Circular references: A blueprint cannot appear twice in any path from child back to root. Ensure your hierarchy is tree-like, not circular.
-   Field type matching: Mapped fields must be of the same type. If a parent field is number and a target field is text, the mapping will not work.
-   Deployment order: Both parent and child blueprints must be deployed before the CPA becomes active.
-   Testing: Always test in a non-production environment first. Verify that child configs are created correctly and field mappings work as expected.

## After setup: Testing and ongoing maintenance

Once you've completed the three setup steps, verify your configuration:

-   Launch the root product in your quoting application and confirm that child configurations are created when expected.
-   Verify that field mappings work—values should appear in child configurations.
-   Test cloning if your configurations are set-based.
-   Verify the solution navigation sidebar appears and works correctly.
-   Check the solution BOM to confirm all products are aggregated correctly.

For end-user workflows after setup is complete, see the [Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md) and related topics in the Use section.

## Troubleshooting setup issues

If you encounter problems during setup, see [Troubleshoot configurable product actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/troubleshoot-configurable-product-actions.md) for common errors and resolutions. Common issues include:

-   Configurable product action not appearing after enablement \(contact Support\)
-   Child configuration not creating \(check condition and blueprint deployment status\)
-   Field mapping not working \(verify field types match and both fields exist\)
-   Navigation sidebar not appearing \(ensure at least one child config is created\)

**Related topics**  


[Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md)

[Using solutions: the buyer workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-using.md)

[Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md)

