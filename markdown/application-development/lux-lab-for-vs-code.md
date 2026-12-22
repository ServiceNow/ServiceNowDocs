---
title: Lux Lab for VS Code
description: ServiceNow Lux Lab for VS Code brings project creation, instance browsing, local preview, build, and deployment into Visual Studio Code. It ships alongside the standalone Lux Lab desktop app as a separate product.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/lux-lab-for-vs-code.html
release: brazil
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 5
keywords: [Lux Lab for VS Code, Requirements, Instance connections, What it provides, Commands, Workflow]
breadcrumb: [Development tooling, Exploring Lux, Lux Development, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Lux Lab for VS Code

ServiceNow Lux Lab for VS Code brings project creation, instance browsing, local preview, build, and deployment into Visual Studio Code. It ships alongside the standalone Lux Lab desktop app as a separate product.

When you want the same build/preview/deploy workflow inside an editor you already have, use the Lux Lab VS Code extension, rather than the standalone Lux Lab app. The extension adds project creation, instance browsing, local preview, build, and deployment commands to VS Code.

For the desktop app, see [Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-lab-app.md).

## Requirements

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
</table>The **Lux: Show Environment Check** command displays the required and detected versions for Node.js, pnpm, and ServiceNow SDK. After fixing a failure, run **Lux: Re-check Environment**.

**Warning:** The Environment Check page offers **Skip checks and proceed anyway**. Skipping leaves the extension's features enabled while the checks are unmet, and commands may fail. The check must pass before you can create a project.

## Instance connections

You connect to an instance from **Instance Explorer** in the [Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-lab-app.md) activity bar view by selecting **Connect to ServiceNow**, or by running **Lux: Add ServiceNow Instance**. You enter the instance name or full URL, then select an authentication method.

-   **Basic**

    You enter your username, password, and a unique profile alias. The extension validates the credentials against the instance, then stores the profile in VS Code SecretStorage. The extension masks passwords and doesn't write them to the project.

    If your account has multifactor authentication \(MFA\) enabled, the extension also prompts for a 6-digit code from your authenticator app. The extension supports only authenticator app \(TOTP\) codes. After you enter a code, the extension keeps you logged in, so it doesn't ask for a code for each feature, and it doesn't ask for a new code for up to 12 hours after you reload VS Code.

-   **OAuth**

    You enter your username, password, and a profile alias, then open the authorization URL the extension displays, authorize in the browser, and paste the returned code into a masked input. The extension exchanges it using Authorization Code with PKCE and stores the token in VS Code SecretStorage.

    Remote instances must use HTTPS.


## What it provides

-   **Instance Explorer**

    Browses Experiences, Pages, and Widgets on a connected instance. Select an artifact to open its metadata, open its source, or launch a preview.

-   **Script Runner**

    Creates projects, installs dependencies, and runs dev, build, and deploy. Actions include **Dev**, **Build**, **Deploy**, **Stop**, **Show Command Output**, and **Show Dev Server Terminal**.

-   **Quick Preview**

    Opens local preview-able pages and widgets without leaving VS Code. Save the file first, then select it in Quick Preview. You can also select and hold \(or right-click\) a preview-able file and select **Lux: Open Preview**.

    An AI agent can drive page and widget creation through the project's bundled skills. The extension isn't tied to a specific agent vendor.


## Commands

Open the **Command Palette** \(`Cmd+Shift+P` on macOS, `Ctrl+Shift+P` on Windows and Linux\) and search for `Lux:`.

-   `Lux: Show Welcome Page`
-   `Lux: Show Environment Check`
-   `Lux: Re-check Environment`
-   `Lux: Add ServiceNow Instance`
-   `Lux: Sign in to Active Instance`
-   `Lux: Refresh Instance Explorer`
-   `Lux: Create LUX Project`
-   `Lux: Create Page`
-   `Lux: Create Page Variant`
-   `Lux: Clone from existing`
-   `Lux: Run Script...`
-   `Lux: Build`
-   `Lux: Deploy`
-   `Lux: Open Preview`
-   `Lux: Show Command Output`

Selecting and holding \(or right-clicking\) a project, page, widget, or preview-able file in the **Explorer** or [Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-lab-app.md) views gives the same actions in context. The context menu also opens a terminal and reveals a project in **Finder** or **File Explorer**.

## Workflow

The `Lux: Create Lux Project` command scaffolds a standalone application. You select the instance, the parent folder, the application name, the project folder name, the **Standalone App** template, and the scope suffix. When the extension retrieves the vendor prefix from the instance, the prefix is fixed and only the suffix is editable. The extension then scaffolds, installs dependencies, and opens the project. The `Lux: Create Page` command adds a route and creates `pages/<page-slug>/page.js`.

For extension applications rather than standalone ones, see [Create an extension application with Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-an-extension-application-with-lux-lab.md).

**Parent Topic:**[Development tooling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/development-tooling.md)

**Related topics**  


[Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/lux-lab-app.md)

[ServiceNow SDK](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/now-sdk.md)

