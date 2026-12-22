---
title: Customize context menu actions
description: Edit the script behind an action, such as Summarize actions taken or Follow up, to change its behavior in the ServiceNow Otto context menu.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/customize-context-menu-actions.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [context menu, Otto, wwna\_quick\_actions, customize]
breadcrumb: [Activity response generation, Activate ServiceNow Otto Skills, Configure, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Customize context menu actions

Edit the script behind an action, such as Summarize actions taken or Follow up, to change its behavior in the ServiceNow Otto context menu.

## Before you begin

Role required: admin

## About this task

The actions in the context menu are records in the WWNA Quick Actions \[wwna\_quick\_actions\] table. They are implemented as scripts, not as skills, so you don't need Skill Kit to change them. The available actions are:

-   Summarize actions taken
-   Follow up
-   Post response
-   Acknowledge task

## Procedure

1.  Navigate to **All** and enter `wwna_quick_actions.list` and select Enter.

    The WWNA Quick Actions list opens.

2.  Search for the action you want to customize, such as **Follow up**.

3.  Open the action record.

4.  In the **Script** field, edit the script to change the behavior of the action.

5.  Select **Save** or **Update**.


## Result

The context menu action uses your customized script.

## What to do next

See how to [Add fields to the ServiceNow Otto context menu for case tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/customize-fields-for-activity-response-generation.md)

