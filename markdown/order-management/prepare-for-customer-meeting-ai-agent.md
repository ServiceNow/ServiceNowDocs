---
title: Prepare for a meeting using AI agent
description: Get a briefing for an upcoming customer meeting, with recent activity, attendees, risks, and talking points.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/prepare-for-customer-meeting-ai-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 2
breadcrumb: [Opportunity Management, Sales automation apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Prepare for a meeting using AI agent

Get a briefing for an upcoming customer meeting, with recent activity, attendees, risks, and talking points.

## Before you begin

The Meeting preparation agent must be active before you can use it. All agents are off by default. For more information about activating the agent, see AI Agent Studio.

Role required: sn\_sales\_common.sales\_agent or sn\_sales\_common.sales\_restricted\_agent

## About this task

The Meeting preparation agent prepares you for your own upcoming customer meetings and calls. It reads the opportunity and related data, such as tasks, contacts, line items, competitors, and open customer cases. It returns a brief for a single opportunity. Use the brief to:

-   Review what changed since your last engagement with the customer.
-   See who is invited and which key contacts are missing.
-   Identify risks and open customer issues.
-   Get talking points for the meeting.

The agent is read-only. It doesn't create or update records. For more information on the AI agent, see [Meeting preparation AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/sfa-meeting-preparation-ai-agent.md)

## Procedure

1.  Select the ServiceNow Otto Panel icon \[Omitted image "icon-otto-outline-24.svg"\] Alt text: otto panel icon.

2.  Ask for the briefing.

    For example, enter "Prep me for the Boxeo call", "Prep for OPTY0001234", or "Prep me for my next meeting". You can name a meeting, an account, or an opportunity number. If you don't name one, the agent uses your next upcoming meeting.

3.  If the agent asks you to choose, select the meeting, account, or opportunity to prepare for.

    The agent asks when more than one meeting, account, or open opportunity fits your request.

4.  Review the brief.

    The brief includes these sections:

    |Section|Description|
    |-------|-----------|
    |Meeting in a Sentence|The meeting name, time, status, and organizer, with a short summary of the opportunity and primary contact. When no meeting is found, this section is titled Account and Opportunity.|
    |Since Last Engagement|The last meeting or touchpoint, overdue tasks, open customer cases, and close date status.|
    |Who's in the Room|Invited customers, team members, new contacts, and contacts who aren't invited, with a note about any missing key roles.|
    |What They Care About|Top line items, open cases, and the opportunity summary.|
    |Watch Out|Risks such as a passed or near close date, high-priority touchpoints, coverage gaps, and competitors.|
    |Talking Points|Three to five points, ordered by urgency.|

5.  If the brief lists a new contact, respond to "Add to CRM as a contact on this opportunity?"

    If you agree, the Opportunity AI agent previews and applies the change.


## Result

The agent returns a brief of at most 750 words. Sections without data are left out.

**Note:** AI generated briefs must be reviewed before using in a customer meeting to prevent inaccuracies.

