---
title: Create a page with Lux Lab
description: Create a page in a new experience so that you can add elements to it, preview it, and deploy it to an instance. You can create the page from a context menu, by hand, or with an AI agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/create-a-page-with-lux-lab.html
release: australia
topic_type: task
last_updated: "2026-09-30"
reading_time_minutes: 2
keywords: [Create a page]
breadcrumb: [Using Lux Lab, Lux Lab, Building pro-code applications, Developing your application, Building applications]
---

# Create a page with Lux Lab

Create a page in a new experience so that you can add elements to it, preview it, and deploy it to an instance. You can create the page from a context menu, by hand, or with an AI agent.

## Before you begin

-   Role required: admin
-   Your machine meets the minimum system requirements in [Configuring Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configuring-lux-lab.md).
-   You have an experience to add the page to. For instructions, see [Create an experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/create-a-new-experience.md).

## About this task

## Procedure

-   In your experience, create a page using one of the following methods.
-   Create a page from the Explorer panel context menu

    1.  Select and hold \(or right-click\) the `/pages` folder, or a file or folder within your project.

    2.  Select **Add Page**.

    This Lux-specific action scaffolds a new Lux page directly into your project.

-   Create a page by cloning an existing page

    Your project must use an updated version of the `@servicenow/aiux` package that supports cloning.

    1.  Right-click the `/pages` folder, or a file or folder within your project.

    2.  Select **Add Page…**.

    3.  Enter a route name.

    4.  Select **Clone an existing page…**.

    The Clone Page dialog opens with your route name filled in as the new route. For the remaining steps, see [Clone a page or widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/clone-a-page-or-widget.md).

-   Create a page manually

    1.  Select the `/pages` folder.

    2.  With the `/pages` folder highlighted, select the create folder icon.

        Alternatively, select and hold \(or right-click\) and select **New Folder**.

    3.  Enter a name for the new folder and press Enter.

    4.  In the new folder, select the create file icon.

        Alternatively, select and hold \(or right-click\) in the folder and select **New File**.

-   Create a page with an AI agent

    1.  Open the Agent Chat panel.

    2.  Use the **Create a page** quick-start action, or enter a prompt describing the page to create.


## Result

Your new page is created. You can add elements to the page and preview it as needed.

## What to do next

-   [Preview a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/preview-a-page.md)
-   [Deploy changes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/deploy-changes.md)
-   [Create a page variant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/create-a-page-variant.md)

**Parent Topic:**[Using Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/using-lux-lab.md)

