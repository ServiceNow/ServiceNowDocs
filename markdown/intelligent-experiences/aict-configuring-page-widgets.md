---
title: Configuring pages
description: View and govern your AI portfolio in Super Intelligence Control Tower with pages that are arranged, labeled, and filtered for the way your organization works.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-configuring-page-widgets.html
release: australia
topic_type: concept
last_updated: "2026-09-21"
reading_time_minutes: 9
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Configuring pages

View and govern your AI portfolio in Super Intelligence Control Tower with pages that are arranged, labeled, and filtered for the way your organization works.

## Key benefits

-   Present Control Tower charts and details in your organization's own terms instead of the default labels.
-   Provide data for a specific business unit or reporting period by building a condition into a card.
-   Direct users from a card to a different list, report, or page instead of the default destination.
-   Arrange the cards on each page around the information that your readers review most.
-   Show the asset fields and sections that your governance process uses, in the order your teams work through them.
-   Report on data specific to your organization with cards that you build yourself.

Control Tower pages ship with a default set of cards, layouts, and visualizations that you can configure as needed.

\[Omitted image "aict-edit-home-page.png"\] Alt text: Home page with editable cards.

## Page cards

Change the cards on Control Tower pages to display information that's relevant to your organization.

Every configurable card exposes a set of presentation settings, which let you match a page to the vocabulary and reporting style your organization already uses. For example, you can update a card title and subtitle, the chart type, its data labels and legends, and the number of rows and sort direction in a ranked list. The exact settings available depend on the card.

Cards that read directly from tables on your instance also provide a condition builder, so you can narrow a card to the subset of records a page is meant to report on. Cards that retrieve their data from an API provide presentation settings only.

For details, see [Configure a page card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-widget.md).

## Page layouts

On pages that support layouts, you can arrange the cards on a page around the information that its readers review most. You can move cards, change their width, remove cards, and add cards from the library of cards that ship with Control Tower.

A card that you add to a page other than its original one retrieves its own data. A card that reports on a single asset shows the current asset on asset record tabs. On other pages, the card shows the asset that you select in its settings, and stays empty until you select one.

Each area of a page that you can arrange has its own layout. Some pages provide more than one layout, depending on the type of asset or the configuration of the instance, and each layout is saved separately. For example, the Security tab of an AI model asset has a different layout from the Security tab of an agentic AI asset.

Elements that apply to the whole page, such as date pickers, alerts, and asset headers, stay in place in every layout. A card that doesn't apply to the current asset, domain, or user stays hidden, even when a saved layout includes it.

For details, see [Configure a page layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-page-layout.md).

## Asset form layouts

In the inventory, you can choose which fields and sections an asset form shows, and the order they appear in, by using the Form Editor on the page or the Configure form layout dialog. Forms that you can arrange include the key details, asset details, and use and purpose forms. A form keeps its editing, validation, and access control behavior when you change its layout.

A form layout belongs to the platform form view that the form uses, so changing one form can change forms on other pages and for other asset types, including forms that are used outside Control Tower. Card settings, such as whether section headers appear, are saved separately from the form layout.

For details, see [Configure an asset form layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-asset-form-layout.md).

## Custom widgets

For views specific to your organization, you can build your own card with Widget Builder. Widget Builder generates a widget from a natural-language description of the card, which you can preview and refine before you publish it. A published widget is available in the card library alongside the cards that ship with Control Tower.

To get started with building custom widgets, see [Create a custom widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-custom-widget.md).

## Required roles

The sn\_ai\_governance.workspace\_admin role is required to edit cards on Control Tower pages. It contains the aix\_config\_admin role, which grants this access.

The sn\_ai\_governance.workspace\_admin role is also required to create custom widgets. It contains the aix\_widget\_admin role, which grants this access.

Users with the admin role can also edit pages.

## How configurations are saved and applied

Card configurations apply to all Control Tower users. Every user sees a saved configuration the next time the page loads.

Configurations are stored as metadata that layers over the default card, rather than as a copy of the card. When editing a card, an unset or cleared value uses the original behavior.

Page layouts are saved separately from card settings, and asset form layouts are saved as platform form layouts. Restoring the default layout of a page area leaves its card settings unchanged, and restoring a card's default settings leaves the layout unchanged. Saved page layouts and form layouts apply to all users. Card settings are stored in the sys\_aix\_configuration table, and page layouts are stored in the sys\_aix\_page\_region table. Moving or resizing a card keeps its settings.

**Note:** Hiding information in a card changes only what the page presents. It doesn't restrict access to the underlying records, which remain governed by the access controls on your instance.

To control which users can see a card, a user who elevates to the security\_admin role can add a read access control to the card. The card is hidden on every page for users who don't meet the access control.

## Configurations and application upgrades

Configurations remain in place through an application upgrade. When Control Tower is upgraded, saved configurations for cards that still exist are reapplied automatically, and the pages continue to show the configured titles, conditions, and display options.

Cards introduced by a new version appear with their shipped settings, which an administrator can then configure.

Saved page layouts also remain in place through an upgrade. A page area with a saved layout keeps that layout, and changes that a new version makes to the area's default layout, such as new cards, appear only after you restore the default layout for that area. If a saved layout can't be read, the page shows the default layout. If a new version removes a card that a saved layout includes, the page stops showing that card, and the rest of the layout stays in place. Review the layout after the upgrade, and add a replacement card if needed.

Customized forms are protected on upgrade. When a new version changes a section that you customized, the update is skipped. Upgrade Monitor lists the skipped update, and you choose whether to keep your layout, accept the new version, or merge the two.

## Important considerations

-   Card settings aren't scoped to a domain. Separate domains on a domain-separated instance can't have different versions of the same card.
-   Card titles and labels that an administrator enters are stored as typed and aren't translated.
-   Configuration is available on all pages and tabs except Activity Center, the Inventory list views, the Policies tab, and Settings.
-   If the available settings don't cover a change your organization needs, you can extend pages with pro-code tools. For more information, see [Creating or extending pages with pro-code tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-create-extend-pages-pro-code-tools.md).
-   Page layouts are available on the Monitor, Risk and compliance, Strategize, Prioritize, and Execute pages and on most asset record tabs. For the full list, see [Configure a page layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-page-layout.md).

## Use cases

-   **Matching card titles to internal terminology**

    An organization refers to its onboarded AI systems as registered assets rather than inventory. A Control Tower admin changes the title of the inventory card on the Home page to Registered AI assets, so the page uses the same term that appears in the organization's internal governance process. Every user who opens the Home page sees the new title.

-   **Preparing a page for a leadership review**

    A governance team presents AI system scores in a monthly leadership review, where a list of five systems is more detail than the meeting needs. A Control Tower admin reduces the ranked list on the Monitor page to the two lowest-scoring systems and sets the sort direction to show the largest score declines first, so the page opens on the systems that need attention.

-   **Narrowing a card to a reporting period**

    An organization reports on the AI systems it onboarded during the current fiscal year, but the inventory card counts every system on the instance. Because the card reads directly from a table, a Control Tower admin adds a condition that limits it to systems created in the last year. The card count and the page it navigates to both reflect the condition.

-   **Building an executive Monitor layout**

    A Control Tower admin moves the ranked score table on the Monitor page up beside the inventory charts and widens the recommendations card. After the administrator saves and reloads the page, every user sees the new layout.

-   **Making an asset record governance-ready**

    On the Details tab of an agentic AI asset, a Control Tower admin uses the Form Editor to remove the base model and creation type fields, which don't apply to agents. The administrator then adds a governance review section with the evaluation status, inherent risk rating, and playbook status fields. Reviewers see governance status on the asset record.

-   **Adding a card that lists your managed AI assets**

    A Control Tower admin uses Widget Builder to describe a card that lists all managed AI assets, reviews the preview, and publishes the card. The administrator then searches for the card in the card library and adds it to a page.


-   **[Configure a page card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-widget.md)**  
Change how a card on a Super Intelligence Control Tower page presents its data so that the page matches the terminology, level of detail, and reporting focus your organization works with.
-   **[Configure a page layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-page-layout.md)**  
Change the presentation and layout of cards in Super Intelligence Control Tower pages by moving, resizing, removing, and adding cards.
-   **[Configure an asset form layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-asset-form-layout.md)**  
Show the asset fields and sections that your governance process uses, in the order your teams work through them, by arranging the asset forms in the Super Intelligence Control Tower inventory.
-   **[Create a custom widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configure-custom-widget.md)**  
Report on data specific to your organization by building your own card and adding it to a Super Intelligence Control Tower page.

**Parent Topic:**[Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring.md)

