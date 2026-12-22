---
title: Create a custom widget
description: Report on data specific to your organization by building your own card and adding it to a Super Intelligence Control Tower page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-custom-widget.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configuring pages, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Create a custom widget

Report on data specific to your organization by building your own card and adding it to a Super Intelligence Control Tower page.

## Before you begin

The AI Experience Framework Builder application must be installed.

Role required: sn\_ai\_governance.workspace\_admin

## About this task

Widget Builder opens in a separate browser tab, so the page editor and any layout changes that you haven't saved stay open while you build the widget.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to a page that supports page layouts, such as the Monitor page.

    For the pages that support layouts, see [Configure a page layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-page-layout.md).

3.  Select the edit icon \(\[Omitted image "aict-edit-widget.png"\] Alt text:\) to enter editor mode.

4.  Select the add icon \(+\) where you want the new widget to appear.

5.  Select **Create new widget +**.

    If the new tab doesn't open, allow pop-ups for the instance in your browser.

    Widget Builder opens in a new browser tab.

6.  Create and publish the widget.

    Describe the widget that you want, review the preview, and publish the widget. For more detailed instructions, see the Widget Builder documentation.

7.  Close the Widget Builder tab.

    If the Add widget to page dialog is still open and you haven't selected a different card, the new widget is added where you selected the add icon. Otherwise, search for the widget in the **Add widget to page** dialog, as described in [Configure a page layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-page-layout.md). A widget appears in the dialog only after you publish it. If the widget reports on a single asset and you add it outside an asset record, select the asset in the widget's settings.

8.  Select **Save**.


## Result

Control Tower users see the new widget the next time the page loads.

**Parent Topic:**[Configuring pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-page-widgets.md)

