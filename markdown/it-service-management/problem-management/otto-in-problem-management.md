---
title: AI skills in Problem Management
description: The Problem Summarization skill helps users get the context of a problem record quickly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/problem-management/otto-in-problem-management.html
release: australia
product: Problem Management
classification: problem-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 2
keywords: [Now Assist, Problem management, Agentic AI, generative AI, Gen AI]
breadcrumb: [Problem Management, IT Service Management]
---

# AI skills in Problem Management

The Problem Summarization skill helps users get the context of a problem record quickly.

Problem management teams often need to catch up on a problem record quickly, especially when it has passed through several states, has related incidents or changes, or has been picked up by someone new. ServiceNow Otto uses the problem summarization skill to generate a concise summary of a problem record so that user can see the current situation at a glance.

## What the problem summarization skill does

The problem summarization skill reads the information on a problem record and generates a summary that reflects the problem's current state. The summary covers the problem statement, the work done so far, and the cause, fix, or workaround information that exists at that point. Each problem state uses its own input fields and its own prompt. A problem in the Assess state gets a summary focused on assessment. A resolved problem also includes the workaround and resolution details.

The skill is turned off by default for appropriate role users. For more information about skill activation, see [Activate the problem summarization skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/cust-problem-summarization-skill.md).

## Where you see the summary and who can use it

You can summarize a problem in Core UI and Service Operations Workspace for ITSM. Users with the **itil** or **sn\_problem\_read** role can access the skill by default. The skill can be displayed in the in-product desktop across all ITSM products and in the ServiceNow Otto panel.

## Customizing the skill

The skill is delivered as a template that you can copy and adjust for your process as an admin. When you customize it, you can change the base input fields and related table fields that the summary reads, edit the prompt for each problem state in the AI Skill Kit, and change who can use the skill and where it is displayed. Test each state against a sample problem record before you activate the skill for your users.

## Activate the ServiceNow Otto for IT Service Management \(ITSM\) plugin

Before you can use the problem summarization skill, activate the ServiceNow Otto for IT Service Management \(ITSM\) \[sn\_itsm\_gen\_ai\] plugin on your instance.

For more information about activating a plugin, see [Activate a plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/t_ActivateAPlugin.md).

## Next steps

To activate the skill for your organization as an admin, see [Activate the problem summarization skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/cust-problem-summarization-skill.md). To summarize a problem record as a user, see [Summarize a problem by using ServiceNow Otto for IT Service Management \(ITSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/problem-management/summarize-problem-now-assist.md).

