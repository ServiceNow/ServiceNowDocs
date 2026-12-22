---
title: Create a page
description: Create a new page in an extension project.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/create-page-existing-servicenow-ai-experience-lab-for-vs-code.html
release: australia
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
breadcrumb: [Extend an existing experience, Use, ServiceNow Lux Lab for VS Code extension, Building pro-code applications, Developing your application, Building applications]
---

# Create a page

Create a new page in an extension project.

## About this task

The following procedure describes how to complete this task manually. You can also complete the task using agentic development tools, such as Claude Code.

When you create a new page with **Lux: Create Page**, you can start the page from a base template or clone an existing page from your connected instance. For more information, see [Clone a page or widget from an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/clone-from-instance-servicenow-ai-experience-lab-for-vs-code.md).

## Before you begin

Role required: none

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

1.  In the ServiceNow Lux Lab for VS Code extension, open an extension project.

    For more information about extending experiences, see [Extend an existing experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/extending-existing-experience-servicenow-ai-experience-lab-for-vs-code.md).

2.  Access the command palette by pressing Ctrl+Shift+P on Windows or Command+Shift+P on macOS, or by navigating to **View** &gt; **Command Palette**.

3.  Select **Lux: Create Page**.

4.  From the list, select **Create new route**.

5.  Enter a display name for the page and select the Enter key.

    **Important:** The display name you enter must be unique. If the display name matches the name of another page in your extension experience, the new page will override the existing page with the same name. To replace an existing route, see [Extend an existing route](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/extend-existing-page-servicenow-ai-experience-lab-for-vs-code.md).

6.  Enter a URL route for the new page and select the Enter key.

7.  Select how you want to start the page.

    -   Select **Start from base template** to start from the standard page boilerplate.
    -   Select **Clone from existing** to start from a page that already exists on your connected instance.
8.  If you selected **Clone from existing**, select the page that you want to clone.

    Search by route, title, or tag. Pages in the app that you're extending appear first. For more information about cloning, see [Clone a page or widget from an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/clone-from-instance-servicenow-ai-experience-lab-for-vs-code.md).


## Result

Your new page is created. You can now add elements to the page and preview as needed. Certain pages aren't previewable in the ServiceNow Lux Lab for VS Code extension and must be previewed by deploying to your instance.

\[Omitted image "servicenow-lux-lab-vs-code-ext-page-folder.png"\] Alt text: The extension project's folder structure showing a new hello-world page folder containing page.js under the extended app's pages folder.

## What to do next

-   [Preview a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/preview-page-servicenow-ai-experience-lab-for-vs-code.md)
-   [Add a page to the navigation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/add-page-to-navigation-servicenow-ai-experience-lab-for-vs-code.md)
-   [Deploy changes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/deploy-changes-servicenow-ai-experience-lab-for-vs-code.md)

