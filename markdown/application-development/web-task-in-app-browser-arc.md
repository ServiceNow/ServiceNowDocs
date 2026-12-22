---
title: Perform tasks in Arc with Web Automation
description: Use Web Automation to have ServiceNow Arc work on a website while you watch, and step in when it requires your input.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/web-task-in-app-browser-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [web task, browser card, open a website, take control, handoff, CAPTCHA, Continue]
breadcrumb: [Web Automation in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Perform tasks in Arc with Web Automation

Use Web Automation to have ServiceNow Arc work on a website while you watch, and step in when it requires your input.

## Before you begin

-   Your administrator allows the sites you need. For more information, see [Control Web Automation access for Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/browser-network-access-arc.md).

Role required: sn\_app\_arc.user

## Procedure

1.  In a chat, describe the task and what you want Arc to do, and name the website.

    Say what to open, what to do there, and what you want back. You can ask for several steps in one request, such as reading a page and filling in a form on another tab.

    **Note:** Links that are set to open in a new tab don't work when Arc selects them. Links that open in the same tab work as usual.

    When Arc opens the site, a browser card appears in the chat and shows each step.

2.  To watch the browser, select the browser card.

    The browser opens next to the chat. To see more of the page, select **Full screen** in the browser panel.

3.  If Arc asks for a missing detail, reply in the chat.

4.  Complete any step that Arc hands you, or take over yourself.

    1.  If Arc hands the browser to you, select **Go to the browser** on the card that says it's your turn, and complete the step in the page.

        Arc hands the browser to you when a page requires a password, a one time code, or a CAPTCHA, or when it can't finish a step on its own. The browser stays open for up to 60 minutes while it waits for your response.

    2.  To do a step yourself while Arc is working, select **Take control**, and complete the step in the page.

        **Important:** Don't enter text in the page until you select **Take control**. While Arc is working, your input can be overwritten.

        When you take control, Arc pauses until you hand control back.

5.  When you're done, select **Continue**, or reply in the chat.

    Arc reads the page again and continues the task. If you continue without completing a required sign in, it asks you again.


## Result

Arc finishes the task and summarizes the result in the chat.

**Parent Topic:**[Web Automation in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/in-app-browser-arc.md)

