---
title: Web Automation in Arc
description: Web Automation lets ServiceNow Arc open websites and work in them for you, in a browser inside the chat, while you watch and step in when needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/in-app-browser-arc.html
release: australia
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 4
keywords: [in-app browser, Web Automation, browser automation, web tasks, websites]
breadcrumb: [Use, ServiceNow Arc, Enable AI experiences]
---

# Web Automation in Arc

Web Automation lets ServiceNow Arc open websites and work in them for you, in a browser inside the chat, while you watch and step in when needed.

When a request involves a website, such as reading a page, filling in a form, or copying information from one site to another, Arc opens it in the in-app browser. The browser is a real browser panel in the chat, with tabs and an address bar.

Web Automation lets Arc complete tasks on any website by browsing it like a person: reading the page, clicking, typing, and submitting, even when no API or MCP server exists. It extends Arc's reach to legacy portals, partner sites, and internal tools, turning any web interface into a tool Arc can use.

## How it works

When Arc determines that a task requires a website, a browser card appears in the chat and shows the progress. Select the card to watch, or keep working in the chat. Arc reads each page, determines the next step, and clicks, types, or scrolls. If it requires a detail you didn't provide, it asks you. You can also open a site yourself by entering its address in the browser panel.

You complete some steps yourself. Arc doesn't enter passwords, card numbers, or one time codes, and those values aren't sent to the AI model. For a sign in, a code, or a CAPTCHA \(a check that confirms you're a person\), Arc hands the browser to you. For more information, see [Perform tasks in Arc with Web Automation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/web-task-in-app-browser-arc.md). When the browser closes, its card shows **Closed**.

Browser actions follow the same approvals as any other action, and your administrator can require approval before Arc opens a site. For more information, see [Respond to approval requests in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/respond-approval-requests.md). Arc treats page content as untrusted, which helps keep it from following instructions on the page.

If your organization blocks a site, its tab shows `This site is blocked for Arc`. Your administrator chooses which sites Arc can open, and can turn Web Automation off. For more information, see [Control Web Automation access for Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/browser-network-access-arc.md). Select **Copy details** to copy the block details so you can share them with your administrator.

## Sign ins, sessions, and files

-   The in-app browser is separate from other browsers on your computer, so your existing sign ins don't carry over.
-   Each chat has its own browser, with its own cookies.
-   **Close browser** deletes the chat's cookies and site data.
-   Downloads go to your Downloads folder. The browser refuses programs, scripts, and installers. Arc can't choose a file to upload. To upload one, do it yourself during a handoff or after you take control.
-   The browser opens only public web addresses. It refuses addresses on your computer or your private network. This includes internal sites, such as intranet addresses and names without a dot or ending in .local, .corp, or .internal.
-   Scheduled tasks can use the browser while the Arc desktop app is open and your organization allows it. A scheduled run in a new chat starts signed out, while a run that continues a chat can keep its sign ins. When a page needs you, the run pauses and Arc notifies you.

## Limits

|Limit|Value|
|-----|-----|
|Tabs in one chat|4. Close a tab to open another.|
|Chats with a browser open|Up to 6 in the app at once. Close the browser in another chat to start one.|
|Idle browser|Closes 10 minutes after the chat's task ends. Sending a new message in the chat keeps it open.|
|Waiting for you|Stays open for up to 60 minutes while Arc waits for you to sign in or finish a check.|

## Work with Web Automation

-   [Perform tasks in Arc with Web Automation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/web-task-in-app-browser-arc.md)
-   [Control Web Automation access for Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/browser-network-access-arc.md)

-   **[Perform tasks in Arc with Web Automation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/web-task-in-app-browser-arc.md)**  
Use Web Automation to have ServiceNow Arc work on a website while you watch, and step in when it requires your input.
-   **[Take control in the in-app browser](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/take-control-in-app-browser-arc.md)**  
When ServiceNow Arc hands you the browser, sign in or complete a check, or take over to do a step yourself, and then let Arc continue.

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/servicenow-cowork-using.md)

