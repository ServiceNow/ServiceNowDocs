---
title: Extend an existing route
description: Modify an existing route by extending it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/application-development/extend-existing-page-servicenow-ai-experience-lab-for-vs-code.html
release: zurich
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
breadcrumb: [Extend an existing experience, Use, ServiceNow AI Experience Lab for VS Code extension, Building pro-code applications, Developing your application, Building applications]
---

# Extend an existing route

Modify an existing route by extending it.

## About this task

The following procedure describes how to complete this task manually. You can also complete the task using agentic development tools, such as Claude Code.

## Before you begin

Role required: none

The ServiceNow® AI Experience Lab for VS Code extension requires the following:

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

1.  In the ServiceNow® AI Experience Lab for VS Code extension, open an extension project.

    For more information about extending experiences, see [Extend an existing experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-development/extending-existing-experience-servicenow-ai-experience-lab-for-vs-code.md).

2.  Access the command palette by pressing Ctrl+Shift+P on Windows or Command+Shift+P on macOS, or by navigating to **View** &gt; **Command Palette**.

3.  Select **Lux: Create Page**.

4.  Select **Extend existing route**.

5.  Select the route that you want to extend from the list.

    The list of routes that appear is based on the experience that you're extending. Routes that appear with the circle slash icon \[Omitted image "circle-slash-icon.png"\] Alt text:have already been extended.

6.  Select how you want to start the page.

    -   Select **Start from base template** to start from the standard page boilerplate.
    -   Select **Clone from existing** to start from a page that already exists on your connected instance.
7.  If you selected **Clone from existing**, select the page that you want to clone.

    Search by route, title, or tag. Pages at the route that you're extending appear first, then other pages in the experience, then all other pages. For more information about cloning, see [Clone a page or widget from an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-development/clone-from-instance-servicenow-ai-experience-lab-for-vs-code.md).

8.  If you selected **Clone from existing**, review the confirmation and select **Clone**.


## Result

Your page extension is created. You can now add elements to the page and preview as needed. Certain pages aren't previewable in the ServiceNow® AI Experience Lab for VS Code extension and must be previewed by deploying to your instance.

## What to do next

-   [Add a page to the navigation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-development/add-page-to-navigation-servicenow-ai-experience-lab-for-vs-code.md)
-   [Deploy changes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-development/deploy-changes-servicenow-ai-experience-lab-for-vs-code.md)

