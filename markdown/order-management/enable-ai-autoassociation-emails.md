---
title: Enable AI auto-association for staged emails
description: Enable the Invoke the Intent to Action promotion rule to associate incoming emails with CRM records automatically. Complete this task before processing staged emails through AI agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/enable-ai-autoassociation-emails.html
release: brazil
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 1
breadcrumb: [Activity Management, Sales automation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable AI auto-association for staged emails

Enable the Invoke the Intent to Action promotion rule to associate incoming emails with CRM records automatically. Complete this task before processing staged emails through AI agents.

## Before you begin

Role required: admin

## About this task

AI skills, agents, and workflows are off by default, and no AI feature runs until you enable it.

**Note:** The AI skill must be activated before enabling the promotion rule to allow the flow to complete.

-   In the AI admin Hub, activate the Email generator skill to generate the email text for the agent. For more information about activating an AI skill, see [Activate a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-skill.md).
-   In the AI Agent Studio, activate the Intent to action agentic workflow to orchestrate the flow from intent to outcome. For more information about activating an agentic workflow, see [Create an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-aw-new.md).
-   In the AI Agent Studio, activate the following agents:

    -   Intent Identification Agent to evaluate the intent of the email.
    -   Intent Executor Agent to carry out the action for the identified intent of the email.
    -   Email Generator Agent to draft the email response.
    For more information about activating an AI agent, see [Create an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-aia-new.md).

-   In the AI Agent Studio, activate the Trigger "Trigger/inbound action" to start the flow when an email arrives.

## Procedure

1.  Navigate to **All** &gt; **User Mailboxes** &gt; **Promotion Rules**.

2.  Select the **Invoke the Intent to Action** rule.

3.  Select the **Active** check box.

4.  Select **Update**.


## Result

The AI agents identify the intent of each staged email, and the email is associated with the matching record.

## What to do next

Verify the setup by sending a test email to a mailbox that does not have an existing CRM association.

Confirm that the email appears on the matched record.

