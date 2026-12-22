---
title: Create LEAP problem records
description: Create problem records for LEAP from available incident clusters, also known as automation opportunities, for further analysis.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/aiops-leap-learning-enhanced-automation-playbooks/create-problem-records.html
release: brazil
product: AIOps LEAP \(Learning-Enhanced Automation Playbooks\)
classification: aiops-leap-learning-enhanced-automation-playbooks
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use, Learning Enhanced Automation Platform \(LEAP\), ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create LEAP problem records

Create problem records for LEAP from available incident clusters, also known as automation opportunities, for further analysis.

## Before you begin

-   Plugin required: Problem Management for Service Operations Workspace
-   Role required: LEAP admin

## About this task

The problem record creation process automatically transfers critical information from incidents to problem records. When a problem record is created, LEAP includes all relevant information. This information includes:

-   incident group description
-   incident group link
-   resolution steps

The automated data transfer is characterized with:

-   **Root cause documentation**

    LEAP populates the cause notes section of the problem record with the same details as available in existing incident records.

-   **Incident attachment**

    All incidents associated with the group are automatically linked to the problem record for comprehensive tracking.

-   **Async processing**

    Problem records are generated efficiently without manual intervention even during high-volume scenarios.


## Procedure

1.  Select **Workspaces** &gt; **LEAP**.

2.  On the LEAP landing page, select an automation opportunity.

3.  If resolution steps don't appear in the Overview section, select **Generate resolution steps**.

4.  Select **Actions** &gt; ******Create problem record** button to create a record for further in-depth analysis.

    \[Omitted image "create-leap-problem-record-updated.png"\] Alt text: Create problem record using Actions button

    Another option is to invoke the LEAP AI agent by selecting the \[Omitted image "ask-Otto-button.png"\] Ask Otto button and creating problem record.


