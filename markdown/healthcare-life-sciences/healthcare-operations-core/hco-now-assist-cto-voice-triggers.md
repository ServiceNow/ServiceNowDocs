---
title: Configure Care Team Operations Case Creation AI voice agent triggers
description: Change the trigger phrases used to call on the Care Team Operations Case Creation AI voice agent via phone.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-cto-voice-triggers.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Configure agentic workflows, Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Care Team Operations Case Creation AI voice agent triggers

Change the trigger phrases used to call on the Care Team Operations Case Creation AI voice agent via phone.

## Before you begin

Role required: sn\_aia.admin

## About this task

By default, this agent is triggered when a user mentions Care Team Operations, CTO, or asks to submit a care team request. For example:

-   "I need help with CTO"
-   "I want to submit a Care Team Operations request"
-   "Care Team"

These phrases can be adjusted for your use case as needed.

**Important:** When updating these trigger phrases, use a unique value that is not used by any other installed agents to avoid those agents from erroneously being triggered.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  Select the **AI agents** tab.

3.  Select **Care Team Operations Case Creation Voice AI Agent**.

    The node map opens.

4.  On the agent node, select **View**.

5.  In **Definitions**, go to **Description for LLM discovery**.

6.  Replace the existing instructions and examples with desired context.

7.  Select **Save**.


## Result

The Care Team Operations Case Creation AI voice agent is now triggered on phone conversations based on the updated phrases and context you provided.

