---
title: Activate the Service Mapping Candidate skill
description: The Service Mapping Candidate skill provides ServiceNow Otto the ability to classify app service candidates and generate a description for them. The skill is inactive by default. Administrators can activate or deactivate the skill.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/activate-sm-candidate-skill.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [Generate description, Find processes, Classify application service candidates, Now Assist skill, Now Assist, Gen AI, generative AI, ITOM, IT Operations management]
breadcrumb: [Configuring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Activate the Service Mapping Candidate skill

The Service Mapping Candidate skill provides ServiceNow Otto the ability to classify app service candidates and generate a description for them. The skill is inactive by default. Administrators can activate or deactivate the skill.

## About this task

The Service Mapping agentic workflow, Analyze potential impact, uses two ServiceNow Otto skills:

-   Service Mapping Candidate
-   Service Mapping Candidates Impact

The Service Mapping Candidate skill provides names for processes and application service candidates. The skill gets details about the processes within the application service candidate, such as publisher, product, and description. Then, it gets details about the application service candidate, such as name, and description.

## Before you begin

Before activating the ServiceNow Otto skills, you must install the ServiceNow Otto for IT Operations Management \(ITOM\) plugin. For more information, see [Install the ServiceNow Otto for IT Operations Management \(ITOM\) application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/install-now-assist-itom.md).

You must configure the following settings:

-   ITOM pro plus SKU
-   ServiceNow Otto for ITOM
-   Service Mapping Plus \(minimum version 1.16.3\)
-   ServiceNow Otto for ITSM
-   ServiceNow Otto®

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Skills**.

2.  On the navigation panel, select **ITOM**.

3.  On the Service Mapping Candidate tile, select **Activate**.


