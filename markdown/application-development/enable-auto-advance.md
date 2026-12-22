---
title: Enable auto-advance for work item execution
description: Configure Autonomous Engineer to advance dependent work items to the pending review state without waiting for a parent work item to reach the completed state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/enable-auto-advance.html
release: australia
topic_type: task
last_updated: "2026-11-06"
reading_time_minutes: 1
keywords: [Autonomous Engineer, auto-advance, work items, pending review, dependencies, plan execution]
audience: programmer
breadcrumb: [Configure, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Enable auto-advance for work item execution

Configure Autonomous Engineer to advance dependent work items to the pending review state without waiting for a parent work item to reach the completed state.

## Before you begin

Role required: admin

## About this task

By default, when a parent work item enters the pending review state, all dependent work items wait in the queue until the parent reaches the completed state. This behavior helps confirm that dependent work items don't execute before a human reviewer confirms the parent work item is correct.

When you enable auto-advance, dependent work items don't wait for the parent to reach the completed state. Instead, they continue into the pending review state alongside the parent. You can then review all work items at one time rather than approving each dependency level individually. Autonomous Engineer can then process an entire plan without halting at each dependency level.

## Procedure

1.  Navigate to **All** &gt; **App Development** &gt; **ServiceNow Studio**.

2.  Select the Conversations icon \[Omitted image "ba-sns-otto-nav-icon.png"\] Alt text: in the Navigator panel.

3.  Select the Settings icon in the Build Agent panel.

    \[Omitted image "ba-settings-panel-1.png"\] Alt text: Build Agent panel showing greeting message and the Settings button

4.  Select the **General** tab.

5.  Select the **Auto-advance** option.

6.  Save your changes.


## Result

Autonomous Engineer processes dependent work items without waiting for parent work items to reach the completed state. When the plan finishes executing, all work items are in the pending review state and available for review at one time.

## What to do next

For information on work item states, see [Autonomous Engineer plan and work item states](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).

**Parent Topic:**[Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)

