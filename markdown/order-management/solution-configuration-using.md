---
title: Using solutions: the buyer workflow
description: Solution configuration lets buyers build complex product bundles by launching a parent product and automatically adding child configurations as conditions are met. The result is a complete bill of materials that reflects the entire solution.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/solution-configuration-using.html
release: brazil
topic_type: concept
last_updated: "2026-11-27"
reading_time_minutes: 7
keywords: [solution configuration, buyer workflow, parent-child hierarchy, configurable product, solution BOM, configuration session]
breadcrumb: [Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Using solutions: the buyer workflow

Solution configuration lets buyers build complex product bundles by launching a parent product and automatically adding child configurations as conditions are met. The result is a complete bill of materials that reflects the entire solution.

When you configure a solution, you are building a hierarchical bundle of products. At the core is the root product — the parent configuration you launch. As you make selections and enter values, the system automatically triggers rules that add child configurations. Each child can itself have child configurations, creating a multi-level hierarchy that represents the complete solution.

Solution configuration is designed to streamline complex product bundling. Instead of manually selecting every component, the system guides you by automatically adding products when their conditions are met. This reduces errors, speeds up quoting, and ensures that bundled products are consistent with your choices.

## Typical buyer workflow

A solution configuration session follows a predictable pattern:

1.  Launch a solution. You select a configurable product to become the root node. The configuration form opens and is ready for input. See [Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md).
2.  Answer configuration questions. As you complete fields and select values, you trigger rules that add child configurations. Each rule is designed to bring in related products at the right time.
3.  Manage child configurations. Child configurations appear in the navigation sidebar. You can move between them, edit each one independently, and add or remove them as your needs change. See [Navigate within a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/navigate-solution.md) and [Add configurable products to a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-configurable-products-solution.md).
4.  Review the complete solution. At any time, you can view the solution bill of materials to see all products added across the entire hierarchy. This bill aggregates products from the root configuration and all child configurations. See [View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md).
5.  Finalize or iterate. If a solution component is no longer needed, you can remove it by unsatisfying its triggering condition. Changes propagate immediately through the hierarchy. See [Remove a configurable product from a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/remove-child-configuration.md).

## Key concepts

-   **Root node**

    The root node is the parent configuration you launch to start a session. It is the entry point for all other configurations in the solution. All child and grandchild configurations exist within the hierarchy rooted at this node.

-   **Child configurations**

    Child configurations are automatically created when their triggering rules are satisfied. Each child is a complete configuration with its own set of fields, products, and optionally its own children. Children are independent in the sense that edits to a child do not affect the parent or siblings, but their existence depends on the parent's condition remaining true.

-   **Configuration hierarchy**

    Solutions can be nested up to four levels deep. A parent can have multiple children, each child can have its own children \(grandchildren of the parent\), and grandchildren can have great-grandchildren. This hierarchical structure lets you model complex product relationships and bundling rules. When you clone a node or remove a parent configuration, the entire subtree beneath it is affected.

-   **Field values and mappings**

    As you configure the parent, field values are automatically passed to child configurations through field mappings. For example, if the parent's "Customer Type" field is set to "Enterprise," the child's "Support Level" field is automatically set to "Premium." These mappings reduce manual data entry.

-   **Solution bill of materials**

    The solution bill of materials \(BOM\) aggregates all products from every configuration in the hierarchy. It reflects the complete set of items that will be delivered as part of the solution. Products are organized hierarchically in the BOM, so you can see which products come from which configurations. The BOM updates in real time as you add, remove, or modify configurations.

-   **Cloning configurations**

    You can duplicate a configuration node by cloning it — for example, to replicate a fully configured child configuration with slight changes. Cloning creates an independent copy with all field values, child configurations, and nested hierarchies. Changes to the original do not affect the clone. Cloning is available from the solution navigation sidebar. See [Node cloning for solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/node-cloning-for-solution-configuration.md).


## When solution configuration is useful

Solution configuration is most effective for products that come in related bundles or multi-tier packages. Common use cases include:

-   Multi-component systems: A main product \(e.g., platform\) with optional add-ons \(e.g., modules, integrations, services\) that are triggered by user choices.
-   Tiered offerings: A base product with premium or enterprise configurations that include additional features, support, or compliance options.
-   Complex configurations: Products where the selection of one component triggers the need for other components — for example, selecting a high-performance option automatically includes cooling and power management components.
-   Customer-specific customizations: Solutions tailored to customer type, industry, or use case, where different customer types require different bundled products and services.

## Before you start configuring

To configure a solution effectively, you should understand the structure your administrator has set up:

-   What is the root product, and what does it represent?
-   What are the main configuration questions or decision points?
-   What child configurations are available, and what triggers them?
-   Are there any field mappings from parent to child that will pre-fill values automatically?
-   What is the expected hierarchy depth, and are there maximum limits on the number of configurations?

If you are unsure about any of these, ask your sales or support team to clarify the solution structure before you begin. Understanding the design upfront makes the configuration process faster and more accurate.

## Navigating the solution sidebar

As you configure a solution, the solution navigation sidebar on the left displays the hierarchy of all configurations you have created or will create. The sidebar is your control center for the entire solution. From the sidebar, you can:

-   See the complete hierarchy of parent, child, and grandchild configurations.
-   Click to navigate between configurations and edit each one.
-   Use controls to clone, delete, or add new configurations.
-   Click **View Full Solution** to see the aggregated bill of materials.

The sidebar appears once the first child configuration is added. Before that, only the root configuration is visible in the form.

-   **[Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md)**  
Start a solution configuration session by launching a configurable product. The product you launch becomes the solution root node.
-   **[Add configurable products to a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-configurable-products-solution.md)**  
Add child configurations to a solution by triggering a configurable product action rule. When a rule's condition is met, a new child configuration is created automatically.
-   **[Navigate within a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/navigate-solution.md)**  
Move between configurations in an active solution by selecting them from the solution navigation sidebar. The sidebar displays the entire hierarchy of your solution.
-   **[Remove a configurable product from a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/remove-child-configuration.md)**  
Remove a child configuration from a solution by changing the condition of its configurable product action rule to false. This action is permanent within the current session.
-   **[View the solution bill of materials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/view-solution-bom.md)**  
View the complete bill of materials for a solution to see all products added across every configuration in the session, including products from nested child configurations.
-   **[Node cloning for solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/node-cloning-for-solution-configuration.md)**  
Node cloning lets you duplicate an existing solution configuration node, producing an independent copy that you can modify without affecting the source node.
-   **[Solution configuration limits for buyers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-limits.md)**  
Structural limits that apply to solution configurations, including hierarchy depth, total configuration count, and field mapping constraints.
-   **[Solution configuration terminology](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-solution-configuration-terminology.md)**  
Terms used in solution configurations and their definitions.

**Parent Topic:**[Using ServiceNow CPQ](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-using.md)

**Related topics**  


[Launch a solution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/launch-solution.md)

[Setting up Solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configuration-setup.md)

[Solution configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/solution-configurations.md)

