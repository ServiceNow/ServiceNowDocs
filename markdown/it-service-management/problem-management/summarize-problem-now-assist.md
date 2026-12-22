---
title: Summarize a problem by using ServiceNow Otto for IT Service Management \(ITSM\)
description: Quickly understand what is happening on a problem record by using the problem summarization skill in the ServiceNow Otto for IT Service Management \(ITSM\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/summarize-problem-now-assist.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-05"
reading_time_minutes: 1
keywords: [Now Assist, Problem management, Agentic AI, generative AI, Gen AI]
breadcrumb: [AI skills in Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Summarize a problem by using ServiceNow Otto for IT Service Management \(ITSM\)

Quickly understand what is happening on a problem record by using the problem summarization skill in the ServiceNow Otto for IT Service Management \(ITSM\) application.

## Before you begin

Role required: itil or sn\_problem\_read

## About this task

The problem summarization skill is turned off by default. For information about skill activation, see .

A problem summary gives you a concise overview of a problem record. The summary is generated from the information on the record, such as:

-   Problem statement
-   Description
-   Urgency
-   Impact
-   State
-   Work notes
-   Origin task, and the description and state of the origin task
-   Related incidents
-   Cause notes
-   Fix notes
-   Workaround and resolution code, for problems that are resolved
-   Close notes, for problems that are closed

The summary is generated from the state of the problem. For example, a problem in the Assess state summarizes the information relevant to assessment, and a problem in the Resolved state also includes the workaround and resolution details.

You can summarize a problem in Core UI and Service Operations Workspace \(SOW\) for ITSM.

## Procedure

1.  In Core UI or Service Operations Workspace for ITSM, open a problem record that is assigned to you.\[Omitted image "prob-summ-sow-record.png"\] Alt text: Problem record in SOW showing the Summarize button

2.  Select **Summarize**.

    The summary appears on the problem record. If the summary can't be generated, the message **There was a problem generating content. Try again later.** is displayed.\[Omitted image "prob-summ-sow-summarize.png"\] Alt text: Summary of a problem record

3.  When you're finished reviewing the problem summary, you can share it by using the **Share** button.


