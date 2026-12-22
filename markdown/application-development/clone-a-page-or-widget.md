---
title: Clone a page or widget
description: Clone a page or widget from your connected instance into your project so that you can reuse it as a starting point and change it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/clone-a-page-or-widget.html
release: australia
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 3
keywords: [Clone a page, Clone a widget]
breadcrumb: [Using Lux Lab, Lux Lab, Building pro-code applications, Developing your application, Building applications]
---

# Clone a page or widget

Clone a page or widget from your connected instance into your project so that you can reuse it as a starting point and change it.

## Before you begin

-   Role required: admin
-   You have a project open in Lux Lab. For instructions, see [Open a project folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/open-a-project-folder.md).
-   Lux Lab is connected to the instance that has the page or widget. For instructions, see [Connect Lux Lab to an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/connecting-lux-lab-to-an-instance.md).
-   Your project uses an updated version of the `@servicenow/aiux` package that supports cloning.

## About this task

The clone runs in a terminal in your project. The terminal asks you to confirm before it writes any files.

## Procedure

1.  Open the clone dialog using one of the following methods.

    -   In the Explorer panel, select and hold \(or right-click\) a folder and select **Clone Page** or **Clone Widget**. If you select and hold \(or right-click\) a pages folder, the dialog selects that folder as the place to clone the page into.
    -   Open the command palette and select **Clone Page** or **Clone Widget**. On macOS, press Cmd+Shift+P to open the command palette. On Windows, press Ctrl+Shift+P.
    -   In the Instance panel, expand **Widgets** or **Pages**, select and hold \(or right-click\) a widget or page, and select **Clone Widget** or **Clone Page**. The dialog selects that widget or page for you.
    -   To clone a page while you add a page, select and hold \(or right-click\) a pages folder, select **Add Page**, enter a route name, and then select **Clone an existing page**. The dialog uses your route name as the new route.
2.  If the dialog hasn't selected the page or widget, in **Page to clone** or **Widget to clone**, search for the page or widget and select it.

    Search by name, tag, or app. The list shows the pages or widgets on your connected instance. The clone button is unavailable until you select one.

3.  In **New page tag** or **New widget tag**, enter a tag for the clone.

    Use lowercase words joined by dashes. Lux Lab adds your project's tag prefix and shows the tag it generates under the field. If you leave the field empty, the clone gets a tag generated from the original tag.

4.  For a page, in **New route**, enter a route for the cloned page.

    Use letters, numbers, and the characters \_ . \[ \] -, such as `/orders/[id]`. If you leave the field empty, the page keeps its own folder name.

5.  For a page, in **Clone into**, select the pages folder to clone the page into.

    The list includes the app's own pages folder, shown as `This app` followed by the path, and the pages folder of each extended app in your project. The dialog selects the folder you started from. A cloned widget goes in your project's widgets folder, so widgets have no folder option.

6.  Select **Clone Page** or **Clone Widget**.

7.  In the terminal, review the changes and confirm that you want to write them.

    A notification tracks the clone while it runs. When the clone finishes, check the terminal for the files it wrote.


## Result

Your project contains a copy of the page or widget that you can edit and preview.

## What to do next

-   [Preview a page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/preview-a-page.md)
-   [Create a page variant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/create-a-page-variant.md)

**Parent Topic:**[Using Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/using-lux-lab.md)

