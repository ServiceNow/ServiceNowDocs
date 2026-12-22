---
title: Activate the smart documents skill
description: Activate the smart documents skill and agent to get document insights through conversational interactions by using ServiceNow Otto in the Document Management application.Activate the smart documents skill and agent to get document insights through conversational interactions by using ServiceNow Otto in the Document Management application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/activate-smart-documents.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [Smart Documents skill, activate skill, Now Assist]
breadcrumb: [Configure, ServiceNow Otto in Document Management, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Activate the smart documents skill

Activate the smart documents skill and agent to get document insights through conversational interactions by using ServiceNow Otto in the Document Management application.

## Before you begin

Role required: sn\_nowassist\_admin.nsa\_admin

**Note:** The smart documents skill and smart documents agent are off by default.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Skills**.

2.  In the workflow list, select **Platform**.

3.  In the AI skills for Platform, locate the **Smart Documents** skill.

4.  Select **Activate skill**.

5.  In the Define availability section, select the tables for which to activate smart documents.

    Smart Documents is available on the tables that you select, or on all tables if you leave this section blank \(shown as "—" or empty\).

6.  Select **Save and continue** to go to the next step in the guided setup.

    The guided setup walks you through the configuration of general details, input, prompt, availability, display, review, and activation of the customized skill.

7.  In the Define access section, select the roles that have access to this skill in the **User access - Access Control List \(ACL\)** section.

8.  Select **Save and continue**.

9.  In the Select display section, use the toggle for in product display.

10. Select **Save and continue**.

11. Review your selections and select **Activate**.

    The guided setup is complete and the skill is activated.


## What to do next

To configure system properties for the Smart Documents skill, see [System property for Smart Documents skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/system-property-smart-documents.md).

## Activate the smart documents agent

Activate the smart documents skill and agent to get document insights through conversational interactions by using ServiceNow Otto in the Document Management application.

### Before you begin

Role required: sn\_nowassist\_admin.nsa\_admin

### Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Home**.

2.  In the workflow list, select **Agentic Solutions**.

3.  In Agentic solutions, select the **Smart Documents** skill.

4.  Select **Activate** to activate the smart documents agent.


