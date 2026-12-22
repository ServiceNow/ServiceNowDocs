---
title: Enable intent creation from automation opportunities
description: Enable omnichannel intent discovery and creation from automation opportunities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/enable-intent-creation-from-automation-opportunities.html
release: brazil
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 1
keywords: [intent, AI automation opportunities, AI Agent Advisor]
breadcrumb: [Configure email agentic workflows, Use agentic workflows in emails, Notification agent and agentic workflows in Notifications, Notifications, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Enable intent creation from automation opportunities

Enable omnichannel intent discovery and creation from automation opportunities.

## Before you begin

AI Agent Advisor must be installed and configured to generate automation opportunities. For more information, see [Configuring AI Agent Advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-ai-agent-advisor.md).

The Convert Automation Opportunity to Intent and Deduplicate Candidate Intent skills must be turned on. For more information, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md).

Role required: sn\_notif\_agents.notification\_ai\_admin

## About this task

Follow these steps to enable the Process Automation Opportunities flow.

The Process Automation Opportunities flow automatically creates intents from automation opportunities generated with AI Agent Advisor. An intent is created in an inactive state and is set to active when an agent is created from the automation opportunity.

The Process Automation Opportunities flow is turned off by default and requires manual activation.

## Procedure

1.  Navigate to **All** &gt; **System Policy** &gt; **Events** &gt; **Script Actions**.

2.  Search for `Process Automation Opportunities`.

3.  Select the name to open the record.

    The **Event name** field displays `sn_agent_miner.cold_start_complete`.

4.  Select the **Active** check box.

5.  Select **Update**.


## Result

After an AI Agent Advisor analysis completes, each automation opportunity becomes a draft intent set to inactive in the intent library. A opportunity that matches an existing intent is linked to that intent instead.

## What to do next

View intents in the intent library. For more information, see [View your AI assets in the asset inventory \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-view-ai-assets.md).

