---
title: Change the application scope for Assistant Designer Asset library topics
description: Set the application scope before you create or update a topic. For example, if you're creating ITSM topics, verify that you're in the ITSM Virtual Agent Conversations scope \(and not the scope for the ITSM NLU \(Natural Language Understanding\) Model for Virtual Agent Conversations\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/change-application-scope-vad.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 2
keywords: [Virtual Agent Designer, Application scope, Unified navigation, Globe icon, Virtual Agent topic]
breadcrumb: [Create a Virtual Agent asset, Getting started with Assistant Designer Asset library, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Change the application scope for Assistant Designer Asset library topics

Set the application scope before you create or update a topic. For example, if you're creating ITSM topics, verify that you're in the **ITSM Virtual Agent Conversations** scope \(and not the scope for the ITSM NLU \(Natural Language Understanding\) Model for Virtual Agent Conversations\).

## Before you begin

Role required: virtual\_agent\_admin or admin

## About this task

When you open or create a topic, your current application scope is displayed in a status bar on the topic page. The status bar is visible in all tabs in your topic. If you open a topic not in your current scope, a warning banner appears on the canvas, and you can’t edit the topic. You can still activate or deactivate, publish, or duplicate the topic. If you duplicate the topic, the duplicate sets to your current scope.

If you have multiple topics open at once, every topic shows its individual scope, and all topics not set to the current scope are locked.

\[Omitted image "app-scope-canvas-views-2.png"\] Alt text: Topic opened to canvas view in Assistant Designer Asset library, with Application scope highlighted. The topic unlocks for editing when you change the application scope to match the topic.

## Procedure

1.  In the unified navigation bar, select the globe icon \(\[Omitted image "icon-scope.png"\] Alt text: Globe icon.\).

2.  Select **Application Scope**, then choose the appropriate scope for your conversations.

    For example, select **Workflow Studio**.

    **Note:** If you're using domain separation, you can change the domain that you're working in. Select **Domain scope: global** to change the domain. Any topics created within a domain are restricted to users of that domain. For more information, see [Domain separation and Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/domain-separation-virtual-agent.md).


## Result

The application scope updates, and the new scope is displayed in the topic page when you refresh or open the topic. When the scope isn’t global, a ring appears around the globe icon \(\[Omitted image "globe-icon-red-ring.png"\] Alt text: Globe icon.\).

If the new scope matches a topic that was locked before, the warning banner disappears and you can edit the topic.

## What to do next

Return to creating or updating your topic. If you have multiple topics open, you can sort them by activating the **Organize tab groupings by scope** toggle switch in **Preferences**. For more information, see [Assistant Designer Asset library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/vad-topics-page.md).

**Parent Topic:**[Create a Virtual Agent asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/create-virtual-agent-topic.md)

