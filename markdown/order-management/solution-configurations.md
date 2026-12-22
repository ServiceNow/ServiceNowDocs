---
title: Solution configurations
description: Solution configurations let you link multiple blueprints together so buyers complete related product configurations in a single, connected session with a consolidated bill of materials.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/solution-configurations.html
release: brazil
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 4
keywords: [solution configuration, CPQ, blueprints, solution root]
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Solution configurations

Solution configurations let you link multiple blueprints together so buyers complete related product configurations in a single, connected session with a consolidated bill of materials.

**Important:** Solution configuration is an environment-level feature that is off by default. Contact ServiceNow Support with your environment details to request enablement for your instance. See [Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md) for verification steps.

## What is solution configuration

Solution configuration is a CPQ feature that combines two or more blueprints into a coordinated configuration session. When a buyer reaches a product that requires additional configurable components, each component opens in its own child configuration — linked to the parent through configurable product actions. The result is a unified session with a consolidated bill of materials \(BOM\) that rolls up all products across every configuration.

Solution configurations suit complex products that span multiple independent blueprints, such as a platform product with separately configurable hardware, software, and services. Each blueprint can be deployed and updated independently, and the same blueprint can participate in multiple solutions.

## How it works

A buyer launches a configurable product — this becomes the solution root. As the buyer configures the root product, rules evaluate conditions. When a condition is met, a configurable product action automatically creates a child configuration using a specified child blueprint. Multiple children, and even grandchildren, can be created this way.

Throughout the session, the buyer navigates between configurations using the solution navigation sidebar and sees all products from every configuration consolidated in a single solution BOM. When the buyer saves the solution, they save the entire hierarchy with all product selections across all configurations.

## Key terms

-   **Solution root**

    The top-level configurable product that the buyer launches. All other configurations in the session are descendants of the root.

-   **Parent \(source\) blueprint**

    A blueprint that includes a configurable product action rule, which triggers creation of child configurations.

-   **Child \(target\) blueprint**

    A blueprint used to create a child configuration when its parent's rule condition is met.

-   **Configurable product action**

    A specialized product action that defines which child blueprint to use and what condition triggers its creation. Also specifies optional field mappings.

-   **Solution hierarchy**

    The parent-child relationship between configurable products in a session. This is separate from the BOM hierarchy. Maximum depth is 4 levels, including the root.

-   **Solution BOM**

    The consolidated bill of materials that rolls up all products added across every configuration in the session, including descendants to any depth.

-   **Solution navigation sidebar**

    An auto-appearing interface element that lists all configurable products in the current session. Buyers click items to navigate between configurations.


## Benefits

For administrators:

-   Independent deployment: Each blueprint can be deployed independently, allowing finer granularity when making changes or updates.
-   Separation of concerns: Segment logical components and allow different teams to work on blueprints without conflicting.
-   Blueprint reusability: Blueprints can be reused as part of a solution, multiple solutions, or as independently configurable products, reducing duplication and maintenance overhead.

For end users:

-   Seamless multi-configuration workflow: Navigate between configurations without relaunching the application.
-   Configuration cloning: In set-based solutions, duplicate valid nodes to avoid re-entering configuration data.
-   Consolidated view: See all products across all configurations in one bill of materials.

## When to use solution configurations vs. alternatives

Solution configurations work best when you need to manage complex products as separate, independently deployable blueprints while keeping the buyer experience connected. For simpler scenarios, consider these alternatives:

-   **Sets**

    Use when managing large numbers of similar rows within the same blueprint, each with potentially different configurations. Sets support row cloning and repeat controls but do not require separate blueprints.

-   **Product Pickers**

    Use for lightly configurable products that do not require a separate blueprint. Product Pickers allow selection but do not add complex configuration logic per selection.

-   **Multiple independent configurations**

    Use when downstream systems require separate, unlinked configuration outputs. Each configuration is a standalone session with no connection to others.


## Explore the details

To understand specific aspects of solution configurations, see:

-   [Field mapping in solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/field-mapping-in-solution-configuration.md) — How values pass from parent to child blueprints
-   [Bill of materials in solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/bill-of-materials-in-solution-configuration.md) — How products consolidate across configurations
-   [Understand Solution navigation and layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-navigation-layout.md) — How buyers navigate between configurations

**Related topics**  


[Setting up Solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-setup.md)

[Using solutions: the buyer workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-using.md)

