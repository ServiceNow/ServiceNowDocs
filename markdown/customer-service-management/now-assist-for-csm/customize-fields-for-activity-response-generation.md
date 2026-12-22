---
title: Add fields to the ServiceNow Otto context menu for case tables
description: Add fields on case or case-extended tables to the Case context menu configuration to show the sparkle icon. Choose which actions appear in each field's menu.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/customize-fields-for-activity-response-generation.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
keywords: [generative AI, generative AI for Customer Service Management, activity response generation, ServiceNow Otto, context menu configuration]
breadcrumb: [Activity response generation, Activate ServiceNow Otto Skills, Configure, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add fields to the ServiceNow Otto context menu for case tables

Add fields on case or case-extended tables to the Case context menu configuration to show the sparkle icon. Choose which actions appear in each field's menu.

## Before you begin

Role required: admin

## About this task

The Case NACM Config ships as active, and **Enable support for extended tables** is on by default.You don't need to create a new configuration for tables that extend case. Edit the existing one to add fields.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Experiences**.

2.  Select ServiceNow Otto context menu.

3.  Select the **Configurations** tab.

4.  Next to **Case NACM Config**, select the \[Omitted image "csm-ws-dashboards-more-actions-icon.png"\] Alt text: icon, then select **Edit configuration**.

5.  In the guided setup, go to **General details** and, if needed, customize the table name.

6.  Select **Record form fields** for table form use cases, then add the field where you want the sparkle icon to appear.

    For example, add **Short description**.

    **Note:** The form fields are active for close notes, additional comments, and work notes by default.

7.  Select **Save and continue**.

8.  On the **Configure Experience** screen, find the new section for the field you added.

9.  Select the default actions that appear in the menu when a user selects the sparkle icon.

    The default trigger actions are:

    -   Work notes: **Summarize actions taken**, **Follow up**, and **Post response**
    -   Additional comments: **Follow up**, **Post response**, **Summarize actions taken**, and **Acknowledge task**
    **Note:** The **Insert** action is selected by default.

10. Select **Save and continue**.

11. On the **Define access** screen, review the roles that can use the skill and add any custom roles.

    Roles you add here carry over to **Select display**.

12. Select **Save and continue**.

13. On the **Select display** screen, select the roles for whom the configuration is displayed, then manually select any roles you added in **Define access**.

14. Select **Save and continue**.

15. On the **Review and activate** screen, select a case number in **Select a record to test configurations**, then select **Preview** to check the generated content in the context menu.

16. Select **Done**.


## Result

Agents with the required role see the sparkle icon in the new field on case records, along with the actions you selected.

## What to do next

To change what an action does, see [Customize context menu actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/customize-context-menu-actions.md).

