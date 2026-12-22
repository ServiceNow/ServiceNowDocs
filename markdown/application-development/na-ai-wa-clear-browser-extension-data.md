---
title: Clear Chrome extension data for adaptive desktop actions
description: Remove the saved instance URL and other data from the ServiceNow Web Automation Chrome extension, or remove the extension from Chrome. Clear the data before you connect the extension to a different instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/na-ai-wa-clear-browser-extension-data.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [Chrome extension, clear data, remove extension, adaptive desktop actions]
breadcrumb: [Adaptive desktop actions for web, Configure, AI Desktop Actions, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Clear Chrome extension data for adaptive desktop actions

Remove the saved instance URL and other data from the ServiceNow Web Automation Chrome extension, or remove the extension from Chrome. Clear the data before you connect the extension to a different instance.

## Before you begin

-   The ServiceNow Web Automation Chrome extension is installed.

Role required: none

## About this task

Clear the extension data when you want to start with a clean extension, for example before you connect to a different instance. After you clear the data, you repeat the connection procedure.

## Procedure

1.  In the Chrome toolbar, select the ServiceNow Web Automation extension icon.

2.  Clear the data by using one of the following methods:

    -   To remove the instance URL, the cache, and other saved data, select the three dots in the extension panel, and then select **Clean up extension data**.
    -   To remove only the instance URL, select the URL in the instance URL field, and then delete manually.
    -   To remove the extension from Chrome, go to `chrome://extensions/`, find the ServiceNow Web Automation card, and select **Remove**.

        To connect the extension to an instance again, see [Install the Google Chrome extension for adaptive desktop actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/na-ai-wa-install-browser-extension.md).


## Result

When you select **Clean up extension data**, a banner briefly appears and then disappears. The next time you open the extension panel, it shows no instance URL and no cached data.

**Parent Topic:**[Configuration for adaptive path desktop actions for web](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ad-adaptive-path-da.md)

