---
title: Lux Lab release notes
description: Lux Lab is a desktop application for building Lux applications that run on a ServiceNow instance. You create projects, edit code, preview your work, and deploy to your instance from one tool. Release notes are organized by version.Clone pages and widgets from your instance, and manage settings in a Settings panel that opens in the editor area.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/lux-lab-rn.html
release: australia
topic_type: topic
last_updated: "2026-10-05"
reading_time_minutes: 2
keywords: [Lux Lab, Lux Lab release notes, Lux applications, desktop application, Lux Lab release notes, Clone a page, Clone a widget, Settings panel]
breadcrumb: [App development and low-code release notes, Product release notes]
---

# Lux Lab release notes

Lux Lab is a desktop application for building Lux applications that run on a ServiceNow instance. You create projects, edit code, preview your work, and deploy to your instance from one tool. Release notes are organized by version.

## About Lux Lab

-   Start a project from a base experience, an extension of an existing application, or a collection, and let Lux Lab scaffold it for you.
-   Extend existing applications by adding extension targets from the file explorer's right-click menu.
-   Create page variants and control which page each user sees by adding access rules in a guided, two-step flow.
-   Preview your application locally and deploy it to your instance without leaving the app.
-   Edit code with the built-in editor and source control, including inline Git blame that shows who last changed each line.
-   Get started quickly with a first-launch setup that checks your environment and signs you in to your instance.
-   Create store applications with a custom scope that doesn't require your instance's company code.

For more information, see [Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/lux-lab-landing.md).

## Activation and other requirements

-   **Activation information**

    No activation is required. Lux is installed automatically on instances running Australia Patch 5 or later or Zurich Patch 12 or later.

-   **Additional requirements**

    Lux Lab requires the following:

<table id="table_lux_lab_reqs"><thead><tr><th>

Application

</th><th>

Version

</th><th>

Resources for more information

</th></tr></thead><tbody><tr><td>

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

Prepare your upgrade.

</td></tr></tbody>
</table>
**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/build-automate-rn-landing.md)

## December 2026

Clone pages and widgets from your instance, and manage settings in a Settings panel that opens in the editor area.

### What's new

-   **[Clone a page or widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/clone-a-page-or-widget.md)**

    Clone a page or widget from your connected instance into your project and build on it instead of starting from scratch. The clone includes the files and packages that the page or widget depends on.

-   **[Create a page variant from a cloned page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/create-a-page-variant.md)**

    Start a page variant from a clone of a page on your connected instance instead of from the base template. The variant keeps the page's order, access, and title, and you can change them afterward.


### What's changed

-   **[Settings panel opens in the editor area](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/app-settings.md)**

    The Settings panel opens as a tab in the editor area instead of a dialog, so you can switch between Settings and your open files without closing it. The **Agents and ACP** and **MCP** categories replace the Manage models &amp; agents dialog and the MCP Servers tab. Your profile name and email come from the account that the active agent is signed in with and are read-only.

-   **[Notification icon in the top bar](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/lux-lab-interface.md)**

    The notification icon moved to the top bar, after **Deploy**.


