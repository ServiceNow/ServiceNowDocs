---
title: Activity response generation
description: Activity response generation drafts case comments and work notes from case details so agents can write updates faster. Agents review and edit each draft before posting it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/configure-activity-response-generation.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 3
keywords: [Generative AI, Generative AI for Customer Service Management, generative AI for customer service agents]
breadcrumb: [Activate ServiceNow Otto Skills, Configure, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activity response generation

Activity response generation drafts case comments and work notes from case details so agents can write updates faster. Agents review and edit each draft before posting it.

## Overview of Activity response generation

Writing case updates manually takes time, and updates can read differently from agent to agent. Activity response generation drafts the update based on what has been said on the case, the current state, and what still needs to happen. Agents pick a quick action from a menu in the **Additional comments** or **Work notes** field, review the draft, edit it if needed, and post it. The result is less time typing and more consistent tone and structure across the team.

## Use case

A customer reports that a dashboard won't load. The agent has logged the troubleshooting steps in work notes and now needs to update the customer. Instead of writing from scratch, the agent opens the **Additional comments** field and selects **Post response**. The skill reads the issue, the steps the agent took, and the case state, then drafts a reply. The agent adds one next step and posts it.

## Key features

-   **Quick actions**

    Agents choose from predefined actions: **Acknowledge task**, **Post response**, **Summarize actions taken**, and **Follow up**. Work notes show every action except **Acknowledge task**, because acknowledgments are intended for the customer.

-   **Grounded in the case**

    The skill reads the short description, description, state, priority, recent comments and work notes, and emails in the activity stream, excluding system emails.

-   **Agents stay in control**

    The skill only drafts. Agents read every draft and can shorten, expand, change the tone, or rewrite it before posting.

-   **Customizable**

    Admins choose which quick actions and refine options appear in each field. To change how the skill writes — such as its tone, style, or required content- admins can duplicate and edit the skill in AI Skill Kit.


## Getting started

Setting up activity response generation takes four steps.

1.  **Find the skill.** In AI Admin Hub, open **AI Skills** and find Activity response generation under the Customer workflow.
2.  **Activate the skill.** Use the guided setup to review the inputs, choose which roles can use it and where it appears, and turn it on.
3.  **Fine-tune \(optional\).** Adjust the quick actions, refine options, and placement in AI Experiences. Duplicate the skill in AI Skill Kit to change its prompts or add conditions.
4.  **Test and roll out.** Try it on sample cases with a small team, gather feedback, and then expand to more agents.

For step-by-step instructions, see [Activate activity response generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/activate-customize-activity-response-generation.md).

## Track your progress

After you roll out the skill, track a few signals to see what's working and where to adjust. Start with one or two during your pilot.

|Area|What to track|
|----|-------------|
|Time and speed|How long an update takes to write, before and after the skill. How many updates each agent posts per shift.|
|Consistency|Whether tone and format stay consistent across agents. Whether updates cover the essentials: what's wrong, what was done, and what's next.|
|Collaboration and handoffs|How quickly agents reply to new activity. Whether handoff notes make it clear what has been done and what's next.|
|Adoption|Who uses the skill and how often. Whether updates match how agents write, based on their feedback. The Activity response generation dashboard shows acceptance rate, usage trend, daily active users, and feedback.|

**Related topics**  


[Generate activity stream responses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/generate-a-recommendation-to-respond-to-an-activity.md)

