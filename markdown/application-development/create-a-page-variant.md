---
title: Create a page variant
description: Create a variant of a page so that the same route can show an alternative version of the page, optionally limited to users with certain roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/create-a-page-variant.html
release: australia
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 3
keywords: [Create a page variant, Add Page Variant]
breadcrumb: [Using Lux Lab, Lux Lab, Building pro-code applications, Developing your application, Building applications]
---

# Create a page variant

Create a variant of a page so that the same route can show an alternative version of the page, optionally limited to users with certain roles.

## Before you begin

-   Role required: admin
-   Your project has a page with a base `page.js` or `page.ts` file, in the app's own pages folder or in an extended app.
-   To search for roles or security attributes, or to start from a cloned page, Lux Lab is connected to an instance. For instructions, see [Connect Lux Lab to an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/connecting-lux-lab-to-an-instance.md).

## About this task

A variant is a `page.js` file in a variants folder next to the base page. It renders at the same route as the base page. The platform serves the variant or base page with the lowest order.

## Procedure

1.  Start the page variant wizard using one of the following methods.

    -   In the Explorer panel, select and hold \(or right-click\) a base `page.js` or `page.ts` file and select **Add Page Variant**.
    -   In the Explorer panel, select and hold \(or right-click\) a route folder and select **Add Page Variant**.
    -   Open the command palette and select **Add Page Variant**.
2.  On the **Details** step, in **Route**, select the page to add the variant to.

    If you started from a page file, the wizard selects that page for you.

3.  In **Variant name**, enter a name for the variant.

    The wizard shows the folder it creates under the field, for example `_variants/manager-overview/page.js`. The folder name uses lowercase letters, numbers, and dashes. If the route already has a variant with that name, the wizard shows an error and you enter a different name.

4.  In **Start from**, select **Base template** or **Clone an existing page**.

5.  Complete the steps for the option that you selected.

    -   Base template:
        1.  In **Order**, enter a number for the variant. The wizard suggests the highest order that another variant of the route uses plus 10, or 10 if the route has no variants.
        2.  Use a number lower than the order of the base page, which defaults to 100. A variant with an order at or above the base page's order never takes precedence, and the wizard shows a warning. If another variant already uses the number, the wizard shows a warning and doesn't add the variant until you change it.
        3.  Select **Next**.
        4.  On the **Access** step, select **No additional restriction** or **Restrict by role**. You must choose one.
        5.  If you selected **Restrict by role**, define one or more rules:

            -   For each rule, select **Allow if** or **Deny unless**.
            -   Select **+ Add role** to choose one or more roles, **+ Security attribute** to choose a security attribute, or both. A rule needs at least one role or a security attribute. Searching roles and security attributes requires a connected instance.
            -   Select **+ Add rule** to add another rule. At least one rule must be **Allow if**.
            Rules that use **Allow if** combine so that any one of them grants access. Rules that use **Deny unless** must all be met, and they take precedence over allow rules.

        6.  Select **Add Variant**.
    -   Clone an existing page:

        1.  Select the page to clone from the list of pages on your connected instance.
        2.  Select **Clone Variant**.
        3.  In the terminal, review the changes and confirm that you want to write them.
        Only the page that you select is cloned, not its own variants. The variant keeps the order, access, and title of the page that you cloned. To change them, edit the cloned `page.js` file.


## Result

If you started from the base template, a notification shows `Adding page variant` and the name while Lux Lab creates the variant, and the new folder expands in the Explorer panel. If you cloned a page, a notification tracks the clone while it runs in the terminal.

## What to do next

-   [Clone a page or widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/clone-a-page-or-widget.md)
-   [Preview a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/preview-a-page.md)

**Parent Topic:**[Using Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/using-lux-lab.md)

