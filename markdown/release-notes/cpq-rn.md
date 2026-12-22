---
title: ServiceNow Quote Experience release notes
description: The ServiceNow Quote Experience is modular. You can use it within ServiceNow Sales CRM or another CRM, embed it in partner portals or custom sales applications, and integrate it with external pricing, order management, and document systems. See the following sections for release notes by version.ServiceNow Quote Experience lets you create quotes from accounts or quote list, and customize the loading label on the Done Configuring button. You can also automate document generation setup and choose whether line-level buttons appear at the start or the end of the line in quote transaction layouts.A system-provided blueprint defines the fields and rules for populating, representing, and validating quote data so ServiceNow Quote Experience can process subscription amendments and renewals accurately and consistently.This release adds subscription amendments and renewals for simple products, guardrails for amendment and renewal, and a pricing integration for calculating and adjusting transaction pricing from a quote.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/cpq-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Sales Customer Relationship Management release notes, Product release notes]
---

# ServiceNow Quote Experience release notes

The ServiceNow Quote Experience is modular. You can use it within ServiceNow Sales CRM or another CRM, embed it in partner portals or custom sales applications, and integrate it with external pricing, order management, and document systems. See the following sections for release notes by version.

## About ServiceNow Quote Experience

The ServiceNow Quote Experience provides a configurable workspace for managing quotes, including products, pricing, approvals, and the quote lifecycle. Using ServiceNow Quote Experience, you can:

-   Create and manage quotes directly from your CRM opportunity workflow.
-   Add products with the product configurator.
-   Apply flexible pricing, including discounts, markups, and overrides.
-   Integrates with Subscription Management and supports the complete lifecycle of Subscription Management workflows.

See [Configuring ServiceNow Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sales-crm-tm-quoting-configure.md).

## Activation and other requirements

-   **Activation information**

    Install the ServiceNow Quote Experience application \(`sn_quote_mgmt_adv`\) from the ServiceNow Store. For more information, see [Set up ServiceNow Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/setup-quote-experience.md).


## Accessibility and localization

-   **Accessibility information**

    Color contrast in ServiceNow Quote Experience was updated to display all interface elements clearly in dark-themed environments. This update helps users view and interact with all interface elements clearly in a dark-themed environment.

-   **Localization information**

    Enhanced localization in ServiceNow CPQ: Translation and localization support is enhanced to include product offering labels, definitions, and field text in ServiceNow CPQ. Content is translated at compile time, enabling multilingual configuration workflows and a more consistent localized experience.


**Parent Topic:**[Sales Customer Relationship Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/sales-order-management-rn-landing.md)

## December 2026

ServiceNow Quote Experience lets you create quotes from accounts or quote list, and customize the loading label on the **Done Configuring** button. You can also automate document generation setup and choose whether line-level buttons appear at the start or the end of the line in quote transaction layouts.

### What's new

-   **Choose line-level button location**

    Quote transaction layouts let you choose which side of the line a line-level button appears on. In the layout editor, open the Line Button Properties dialog and set Action Column Location to Left to show the button at the start of the line. Right, the default, shows the button at the end of the line. In the layout YAML, you can set the same thing with the optional location property on a line-level button. Valid values are start and end, and the default is end. Buttons that don't have location keep their current position.

-   **Create quotes from accounts or quote list**

    Create a quote directly from an account record or the quote list. These entry points give you more ways to start the quoting process.

-   **Configure label**

    Customize the loading label on the **Done Configuring** button in the Add Products flow as an administrator. The custom label gives users clearer feedback while configuration is in progress.

-   **Automate document generation setup**

    Automate the configuration steps for document generation in Quote Experience. This reduces the manual effort to set up document generation.


## October 2026

A system-provided blueprint defines the fields and rules for populating, representing, and validating quote data so ServiceNow Quote Experience can process subscription amendments and renewals accurately and consistently.

### What's new

-   **[Quote Experience configuration for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-configuring-subscription-quote-experience.md)**

    Import the system-provided blueprint to define the fields and rules for populating, representing, and validating quote data. The blueprint includes transaction header-level fields, transaction line-level fields, line type and line action fields, business rules, and guardrails that enable ServiceNow Quote Experience to process subscription amendments and renewals.

-   **[Transaction header-level system fields for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-quote-tm-system-fields.md)**

    Reference the transaction header-level fields that ServiceNow Quote Experience uses to process subscription amendments and renewals.

-   **[Transaction line-level system fields for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-quote-tm-system-line-fields.md)**

    Reference the transaction line-level fields that ServiceNow Quote Experience uses to process subscription amendments and renewals.

-   **[Line type and line action fields for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-quote-tm-line-type-action-fields.md)**

    Reference the line type and line action fields that ServiceNow Quote Experience uses to process subscription amendments and renewals. These values add context to transaction fields and identify the type of change and action required for upsells, downsells, end date changes, product swaps, and standard and early renewals.

-   **[Header-level and line-level business rules for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-quote-tm-header-level-business-rules.md)**

    Reference the business rules that ServiceNow Quote Experience uses to process data from subscription workflows. Business rules work with transaction fields, line type, and line action to support accurate quote processing and downstream workflows.

-   **[Guardrail rules for subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/sm-tm-subscription-guardrails-quote.md)**

    Reference the guardrails that ServiceNow Quote Experience uses to help prevent invalid changes during amendment and renewal processing. Guardrails work with transaction fields, line type, line action, and business rules to maintain quote validity.


## Brazil Early Availability \(September 2026\)

This release adds subscription amendments and renewals for simple products, guardrails for amendment and renewal, and a pricing integration for calculating and adjusting transaction pricing from a quote.

### What's new

-   **ServiceNow Quote Experience Experience integration with Contracts**

    Amend simple and configurable products that originate from a contract, directly within a quote. Amend the products from a contract to complete upsell, downsell, and end-date changes, including early termination and extension. You can also renew the products from a contract using standard renewal, early renewal, or automatic renewal operations.

-   **ServiceNow Quote Experience Integration with Subscription Management**

    Subscription Management integrates with ServiceNow Quote Experience, ServiceNow CPQ Configurator, and the Pricing Management to provide a unified experience throughout the Subscription Management lifecycle.

-   **[Pricing in the ServiceNow Quote Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/pricing-in-quote-experience.md)**

    Calculate and adjust transaction pricing directly from a quote.

    -   Enable Pricing setup without manual field mappings. Set the pricing integration type to **productized**, and the application loads context-variable mappings from blueprint metadata and connects to the pricing service automatically when the blueprint is deployed.
    -   Reprice on demand or automatically. Recalculate transaction pricing with the Reprice action, or let it recalculate when a configuration is added to a quote. Administrators can turn off the default triggers for each event.
    -   Set automatic pricing behavior by stage. For example, enable automatic reprice in **Draft** stage, but disable for **Order Submitted** stage.
    -   Adjust prices manually. Apply a fixed-amount or percentage discount or uplift to a line or the header total. Each adjustment is preserved as a distinct input and tracked for audit.
    -   Apply automatic price adjustments. Use rules such as volume tiers, promotions, and contracted discounts during a pricing call. A manual adjustment always takes precedence over an automatic one on the same line or header.
-   **[Set up ServiceNow CPQ Configurator and ServiceNow Quote Experience using guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/guided-setup.md)**

    Set up ServiceNow Quote Experience directly from the Guided Setup for ServiceNow CPQ Integration. Configure it alongside the rest of your ServiceNow CPQ integration in a single guided flow, instead of configuring components separately.


