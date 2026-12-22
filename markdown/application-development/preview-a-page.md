---
title: Preview a page
description: Preview a page from within Lux Lab to test that it appears and functions as intended. The preview updates automatically as you save source files, without a full page reload.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/preview-a-page.html
release: australia
topic_type: task
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [Preview a page]
breadcrumb: [Using Lux Lab, Lux Lab, Building pro-code applications, Developing your application, Building applications]
---

# Preview a page

Preview a page from within Lux Lab to test that it appears and functions as intended. The preview updates automatically as you save source files, without a full page reload.

## Before you begin

Role required: admin

Your machine meets the minimum system requirements in [Configuring Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configuring-lux-lab.md).

## About this task

Selecting **Preview** in the title bar starts the development server and opens the running application in the Preview panel.

## Procedure

1.  Open a Lux Lab project.

2.  In the title bar, select **Run**.

    Wait until the button changes to **Stop**, which means the development server is running.

3.  In the Explorer panel, navigate to the `/pages` folder.

4.  Next to the file of the page to preview, or next to its parent folder, find the **Preview** icon \(an eye\).

5.  Select the **Preview** icon.


## Result

A preview of your page opens as an embedded browser tab. The preview toolbar has the controls in the following table.

|Control|Description|
|-------|-----------|
|URL bar|Path or URL editor that navigates when you press Enter|
|Refresh|Preview page reload button|
|Open in browser|Button that opens the current URL in your default system browser|
|Device presets|Viewport size selector for Mobile, Tablet, Desktop, and Responsive presets|
|Screenshot|Screenshot tool that captures the current preview and sends it to the Agent Chat panel|
|Page selector|Drop-down list for choosing the page to preview|
|Viewport size|Readout of the current viewport size, such as 819×591, with a drop-down list|
|Zoom|Buttons that zoom the preview out and in, with the current zoom percentage|
|Fit to view|Button that fits the preview to the visible area|
|Drag to pan canvas|Tool for moving the preview canvas by dragging|

Saving a source file triggers Hot Module Replacement \(HMR\), which updates the preview automatically without a full page reload.

**Parent Topic:**[Using Lux Lab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/using-lux-lab.md)

