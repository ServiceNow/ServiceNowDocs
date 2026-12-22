---
title: Display Genius Result citation links as standard HTML anchors
description: Increase search flexibility by configuring AI Search to display Genius Result citation links as standard HTML anchors. You can open these Genius Result citation links in new browser tabs using your browser's right-click or long-press functionality.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/display-genius-result-links-standard-html-anchors.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
breadcrumb: [Configure, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Display Genius Result citation links as standard HTML anchors

Increase search flexibility by configuring AI Search to display Genius Result citation links as standard HTML anchors. You can open these Genius Result citation links in new browser tabs using your browser's right-click or long-press functionality.

## Before you begin

Role required: admin

## About this task

When AI Search displays Genius Result answers, it defaults to rendering citations as links that trigger navigation scripts when you select them. These links aren't standard HTML anchor elements, so you can't open Genius Result citations in new browser tabs by right-clicking or long-pressing them.

Administrators can override this default behavior and configure AI Search to display Genius Result citations as standard HTML `a` \(anchor\) elements with `href` \(hypertext reference\) attributes. After making this change, you can right-click or long-press Genius Result citation links to open results in new tabs in your web browser.

This configuration setting affects how Genius Result citation links are displayed in portal search and in global/workspace search.

## Procedure

1.  Navigate to the System Property \[sys\_properties\] table's list view.

    1.  Select **All**.

    2.  In the navigation filter, enter `sys_properties.list`.

    3.  Press Enter.

2.  Edit the record for the **glide.search.disable\_genius\_result\_href** system property.

3.  On the System Property form, change **Value** from **true** to **false**.

4.  Select **Update**.


## Result

Portal search and global/workspace search display Genius Result citation links as standard HTML anchor elements with `href` attributes. You can right-click or long-press a Genius Result citation link to open it in a new tab in your web browser.

**Parent Topic:**[Configuring AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/configuring-ais.md)

