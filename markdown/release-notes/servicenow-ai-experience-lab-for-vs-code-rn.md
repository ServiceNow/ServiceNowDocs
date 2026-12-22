---
title: ServiceNow Lux Lab for VS Code release notes
description: The ServiceNow Lux Lab for VS Code extension transforms how you build on the ServiceNow AI Platform. Scaffold experiences, pages, and widgets with framework intelligence built in, cutting development time and ensuring consistency across your projects. See the following sections for release notes by version.The ServiceNow Lux Lab for VS Code extension enables you to clone pages and widgets from your instance as a starting point and connect to instances that use multifactor authentication.Page collections are now page variants, including a new \_variants folder for new projects.Create a page collection for an existing route using the command palette or the file explorer, without leaving the editor.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/servicenow-ai-experience-lab-for-vs-code-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [ServiceNow AI Experience Lab for VS Code, ServiceNow AI Experience Lab for VS Code release notes, AI Experience Framework, Extend ServiceNow experiences, Lux Lab for VS Code release notes, Clone from Existing, Multifactor authentication]
breadcrumb: [App development and low-code release notes, Product release notes]
---

# ServiceNow Lux Lab for VS Code release notes

The ServiceNow Lux Lab for VS Code extension transforms how you build on the ServiceNow AI Platform. Scaffold experiences, pages, and widgets with framework intelligence built in, cutting development time and ensuring consistency across your projects. See the following sections for release notes by version.

## About ServiceNow Lux Lab for VS Code

-   Scaffold experiences, pages, and widgets with framework intelligence.
-   Extend base system applications with experiences and pages tailored to your organization's needs.
-   Run commands via the ServiceNow Lux Lab for VS Code extension interface rather than using the terminal.
-   Preview your application in real time without leaving Visual Studio Code.
-   Access relevant experiences, pages, and widgets from your instance.
-   Develop tailored experiences with AI tools.

See [ServiceNow Lux Lab for VS Code extension](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-ai-experience-lab-for-vs-code-landing.md) for more information.

## Activation and other requirements

**Note:** ServiceNow Lux Lab for VS Code is available in the Visual Studio Code Marketplace.

-   **Activation information**

    Install ServiceNow Lux Lab for VS Code directly from the Visual Studio Code Marketplace.

-   **Additional requirements**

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

1.97 later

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
</table>
**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/build-automate-rn-landing.md)

## December 2026

The ServiceNow Lux Lab for VS Code extension enables you to clone pages and widgets from your instance as a starting point and connect to instances that use multifactor authentication.

### What's new

-   **[Clone a page or widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/clone-from-instance-servicenow-ai-experience-lab-for-vs-code.md)**

    Copy an existing page or widget from your connected instance into your project as a starting point. Build on what's already there instead of starting from a base template.

-   **[Multifactor authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/connect-servicenow-ai-experience-lab-for-vs-code-to-instance.md)**

    Connect to an instance with an account that has multifactor authentication enabled. The extension prompts you for the 6-digit code from your authenticator app.


### What's changed

-   **[Create a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-page-servicenow-ai-experience-lab-for-vs-code.md)**

    The prompts for creating a page, creating a page in an extension project, and extending a route now include a starting point choice: **Start from base template** or **Clone from existing**. Cloning enables you to build on a page that's already on your connected instance.

-   **[Create a page variant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-page-variant-servicenow-ai-experience-lab-for-vs-code.md)**

    The prompts for creating a page variant now include a starting point choice: **Start from base template** or **Clone from existing**. Cloning enables you to build on a page that's already on your connected instance.


## November 2026

Page collections are now page variants, including a new `_variants` folder for new projects.

### What's changed

-   **[Page collections renamed page variants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-page-variant-servicenow-ai-experience-lab-for-vs-code.md)**

    Page collections are now called page variants. The **Lux: Create page variant** command and its prompts and messages use the new name. When you create a page variant in a new project, the extension saves it in the `_variants` folder. In projects that already have a `_collections` folder, the extension continues to create page variants in `_collections`.


## October 2026

Create a page collection for an existing route using the command palette or the file explorer, without leaving the editor.

### What's new

-   **[Create a page variant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-page-variant-servicenow-ai-experience-lab-for-vs-code.md)**

    Support multiple page variations on the same route by creating collection pages directly from the command palette or the file explorer. Show different content to different users based on role without maintaining a separate page and URL for each audience.


