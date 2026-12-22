---
title: Clone a page or widget from an instance
description: Copy an existing page or widget from your connected instance into your project instead of starting from a base template.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/clone-from-instance-servicenow-ai-experience-lab-for-vs-code.html
release: australia
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 3
keywords: [Clone from instance, Clone from existing, Clone page, Clone widget]
breadcrumb: [Use, ServiceNow Lux Lab for VS Code extension, Building pro-code applications, Developing your application, Building applications]
---

# Clone a page or widget from an instance

Copy an existing page or widget from your connected instance into your project instead of starting from a base template.

## About this task

Cloning copies a page or widget that exists on your connected instance into your project, where you can change it locally.

You can also clone a page as the starting point when you create a page. For more information, see [Create a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/create-page-servicenow-ai-experience-lab-for-vs-code.md).

## Before you begin

Role required: none

You must have an active instance selected.

Your project must have the updated `@servicenow/aiux` package to support cloning.

The ServiceNow Lux Lab for VS Code extension requires the following:

<table id="table_imf_rfb_dkc"><thead><tr><th>

Application

</th><th>

Version

</th><th>

Resources for more information

</th></tr></thead><tbody><tr><td>

Visual Studio Code

</td><td>

1.97 or later

</td><td>

[Visual Studio Code updates](https://code.visualstudio.com/updates/v1_132)

</td></tr><tr><td>

Node.js

</td><td>

24 or later

</td><td>

[Node.js](https://nodejs.org/en/download)

</td></tr><tr><td>

pnpm

</td><td>

10 or later

</td><td>

[pnpm](https://pnpm.io/installation)

</td></tr><tr><td>

ServiceNow SDK

</td><td>

4.14 or later

</td><td>

[ServiceNow SDK](https://www.npmjs.com/package/@servicenow/sdk)

</td></tr><tr><td>

ServiceNow instance

</td><td>

-   Australia Patch 5 or later
-   Zurich Patch 12 or later

</td><td>

Prepare your upgrade

</td></tr></tbody>
</table>## Procedure

1.  In the ServiceNow Lux Lab for VS Code extension, create an experience or open an existing experience.

    For information about creating an experience, see [Create a new experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/create-a-new-experience-servicenow-ai-experience-lab-for-vs-code.md).

2.  Start the clone.

    -   Using the command palette.
        1.  Access the command palette by pressing Ctrl+Shift+P on Windows or Command+Shift+P on macOS, or by navigating to **View** &gt; **Command Palette**.
        2.  Select **Lux: Clone from Existing**.
        3.  If your workspace has more than one project, select the project that you want to clone into.
        4.  Select **Page** or **Widget**.
    -   Using the file explorer.
        1.  In the explorer panel, select and hold \(or right-click\) the widgets folder to clone a widget, or a pages folder to clone a page.
        2.  Select **Lux: Clone from Existing**. The extension already knows whether you're cloning a page or a widget, so it skips that selection. If you right-click an extended app's pages folder, the extension also skips the extended app selection.
3.  Complete the prompts for what you're cloning.

    -   Clone a page.
        1.  If your project extends more than one app, select the extended app that you want to clone the page into.
        2.  Select the page that you want to clone.
            -   Search by route, title, or tag. Each page shows its experience, route, and tag.
        3.  Enter a URL route for the cloned page and select the Enter key.
            -   The extension suggests a route based on the page that you selected.
            -   The route is the folder that the page is cloned into, inside your pages folder, so it can't match a folder that already exists.
        4.  Enter a name for the page and select the Enter key.
            -   The extension adds your project's tag prefix to the name to create the page's unique tag.
            -   If the tag is already in use, the extension asks you to try another name.
    -   Clone a widget.
        1.  Select the widget that you want to clone. Search by tag or name.
        2.  Enter a name for the widget and select the Enter key.
            -   The extension adds your project's tag prefix to the name to create the widget's unique tag.
            -   The extension creates the widget in a folder named for its tag. If a tag or folder with that name already exists, the extension asks you to try another name.

## Result

The extension clones the page or widget into your project and opens the new `page.js` or `index.js` file.

## What to do next

-   [Preview a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/preview-page-servicenow-ai-experience-lab-for-vs-code.md)
-   [Add a page to the navigation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/add-page-to-navigation-servicenow-ai-experience-lab-for-vs-code.md)
-   [Deploy changes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/deploy-changes-servicenow-ai-experience-lab-for-vs-code.md)

