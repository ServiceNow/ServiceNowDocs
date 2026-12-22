---
title: Configure auto test prompting and UI tests for Autonomous Engineer
description: Configure test settings to enable automatic test prompting and execution of UI tests in Autonomous Engineer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-config-testing.html
release: australia
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [Autonomous Engineer, testing, ATF, UI tests, test settings]
audience: programmer
breadcrumb: [Configure, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Configure auto test prompting and UI tests for Autonomous Engineer

Configure test settings to enable automatic test prompting and execution of UI tests in Autonomous Engineer.

## Before you begin

Role required: admin

## About this task

**Note:** As of Australia Patch 6, the Test Agent settings for Autonomous Engineer are enabled by default.

-   For details on running tests in Autonomous Engineer, see [Test what you built with Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-test-what-you-built.md).
-   For more information on UI tests, see [UI Test Script in Automated Test Framework \(ATF\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/test-agent-ui-test-script-atf.md).

## Procedure

1.  Navigate to **All** &gt; **App Development** &gt; **ServiceNow Studio**.

2.  Select the Chats icon \[Omitted image "ba-sns-otto-nav-icon.png"\] Alt text: in the Navigator panel to open Build Agent.

3.  Select the Settings icon \[Omitted image "ba-settings-icon.png"\] Alt text: in the Build Agent chat panel.

    \[Omitted image "ba-settings-panel-1.png"\] Alt text: Build Agent panel showing greeting message and the Settings button

4.  Enable the toggles for the following settings in the **General** tab as needed.

<table><thead><tr><th>

Setting

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Sync ATF tests with app

</td><td>

Generates ATF tests when Build Agent and Autonomous Engineer create an app, and keeps them synced when the app is edited.

</td></tr><tr><td>

Run UI ATF tests

</td><td>

Runs the client-side and server-side UI ATF tests. -   The **Sync ATF tests with app** setting must be enabled.
-   This setting is off by default since UI runs are slower.
-   This setting applies to both Build Agent and Autonomous Engineer.


</td></tr></tbody>
</table>    \[Omitted image "ba-settings-tests.png"\] Alt text: Settings panel General tab showing Enable web search toggled off, and Sync ATF tests with app and Run UI ATF tests toggled on.


## Result

Autonomous Engineer can run ATF tests in chats based on your settings.

**Parent Topic:**[Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)

