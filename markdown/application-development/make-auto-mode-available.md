---
title: Make auto mode available to Arc users
description: Turn on auto mode for a policy and choose which tools use it, so that an AI model reviewer can approve lower risk actions instead of prompting users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/make-auto-mode-available.html
release: brazil
topic_type: task
last_updated: "2026-10-22"
reading_time_minutes: 1
keywords: [auto mode, auto approval, capability overrides, tool gates]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Make auto mode available to Arc users

Turn on auto mode for a policy and choose which tools use it, so that an AI model reviewer can approve lower risk actions instead of prompting users.

## Before you begin

Role required: sn\_app\_arc.admin

## About this task

Auto mode requires two things: the auto approval capability turned on, and at least one tool gate set to auto approval. The capability is off by default. Until both are in place, the **Auto** option is unavailable in the chat, and a tool gate set to auto approval behaves like a tool gate that requires approval.

In auto mode, deny gates, hard gates, connector scopes set to ask first, and sandbox rules still apply.

## Procedure

1.  Navigate to **All** &gt; **ServiceNow Arc** &gt; **Policies** &gt; **Arc Agent Policies** &gt; **Arc Agent Policies**.

2.  Open the policy assigned to the users who need auto mode.

3.  Turn on the auto approval capability.

    1.  Select the **Capability Overrides** tab, and then select **New**.

    2.  In the **Capability** field, select **feature:auto\_approval**.

    3.  In the **Override Value** field, enter `true`.

    4.  Confirm that **Active** is selected, and then select **Submit**.

4.  For each tool that can use auto mode, set its tool gate to **Auto Approval**.

    Use auto approval for frequently used tools where repeated prompts slow users down. Keep tools that make sensitive changes under hard gates.

5.  Select **Update**.


## Result

Users covered by the policy can select **Auto** for a chat, and a notice above the chat tells them `Your organization turned on auto mode`. If you later turn off the capability or remove every auto approval tool gate, users' saved choices return to **Standard**.

## What to do next

Usage Insights records when users switch modes, which tool calls auto mode approves, and which it sends to the user for approval.

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

