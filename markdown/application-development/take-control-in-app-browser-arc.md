---
title: Take control in the in-app browser
description: When ServiceNow Arc hands you the browser, sign in or complete a check, or take over to do a step yourself, and then let Arc continue.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/take-control-in-app-browser-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [take control, handoff, sign in, CAPTCHA, Continue]
breadcrumb: [Web Automation in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Take control in the in-app browser

When ServiceNow Arc hands you the browser, sign in or complete a check, or take over to do a step yourself, and then let Arc continue.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

-   Arc hands the browser to you when a page needs a password, a one time code, or a CAPTCHA, or when it can't finish a step on its own. It stops, says what it needs in the browser, and alerts you with `Arc needs you in the browser`. The browser stays open for up to 60 minutes while it waits.
-   You can also take control at any time to do a step yourself.

## Procedure

1.  Choose how to start.

    -   If Arc handed the browser to you, select **Go to the browser** on the card that says it's your turn. Arc doesn't read or store what you enter in the browser.
    -   To take over while Arc is working, select **Take control**. Arc pauses.
    **Important:** Don't enter text in the page while Arc is in control. Arc can overwrite what you enter.

2.  Complete the step in the page, such as entering your password or answering the CAPTCHA.

    If you continue without completing a required sign in, Arc asks you again.

3.  Select **Continue**, or reply in the chat.

    Arc reads the page again and continues the task.


**Parent Topic:**[Web Automation in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/in-app-browser-arc.md)

