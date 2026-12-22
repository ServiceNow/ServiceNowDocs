---
title: Customize the summarize and generate plan in NACM configuration
description: Enhance the efficiency of the summarize and generate plan in NACM configuration by customizing it with different inputs and prompts using the skill configuration guided setup.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/cus-now-assist-itsm-summ-gen-plan-nacm.html
release: brazil
product: Now Assist for IT Service Management \(ITSM\)
classification: now-assist-for-it-service-management-itsm
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Customize the incident summarization skill, Configure, ServiceNow Otto for IT Service Management \(ITSM\), IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Customize the summarize and generate plan in NACM configuration

Enhance the efficiency of the summarize and generate plan in NACM configuration by customizing it with different inputs and prompts using the skill configuration guided setup.

## Before you begin

Role required: sn\_nowassist\_admin.nsa\_admin

You need the sn\_skill\_builder.admin role to customize the prompt in the AI Skill Kit.

## About this task

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

Along with the Incident Summarization skill, the summarize and generate plan in NACM configuration enables you to summarize the incident information, generate resolution plan and suggested steps in Service Operations Workspace \(SOW\) for ITSM. For more information on customizing the incident summarization skill, see [Customize a ServiceNow Otto for IT Service Management \(ITSM\) Incident Summarization skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/now-assist-for-it-service-management-itsm/cust-now-assist-itsm-record-summ-skill.md).

## Procedure

1.  Navigate to **Admin Center** &gt; **AI Admin Hub**.

2.  Select the **AI Experiences** tab.

3.  Select ServiceNow Otto® Context menu.

4.  Select **Configuration** tab.

5.  Search Summarize and generate plan in NACM configuration.

    \[Omitted image "now-assist-itsm-summarize-generate-nacm-config.png"\] Alt text: Screen shot displays the summarize and generate plan in NACM config for SOW summarize and generate feature

6.  Select the More action icon \[Omitted image "dpr-icon-more-actions-v.png"\] in the Action column and then select **Activate** or **Edit configuration**.

    The Summarize and Generate plan in NACM configuration guided setup leads you through the following configuration screens to customize the skill.

7.  In the General details step, enter the following details:

    -   Name - Name of the skill.
    -   Description - Brief description of the skill.
    -   Order - Order sequence of the skill configuration.
    -   Table name - Table on which the skill configuration is applicable.
    -   Where do you want to trigger the context menu? - Select whether you want to display the trigger as action in the **Record form fields** or a **Custom location**.
        -   Record form fields- Display the trigger as a button next to the field or beside the text cursor for the input fields. Selecting this option enables you to select the form fields.
        -   Custom location - Display the trigger as an action button placed somewhere on the page. For workspaces, this requires setup with UI Builder.
    -   How do you want the context menu to display output? - Select one of the following options:
        -   Modeless window - Output is displayed in a window when the **Generate** option is selected. You can move or resize the window.
        -   Embedded card - Output is displayed in a card that is a fixed part of the page layout.
8.  In the Define access step, add the roles who can access and use the skill.

    -   User access - Access Control List \(ACL\) - Select the role to determine who has access to this skill. Roles selected here is available in the ‘Select display’ step.
    -   Role restrictions to skill - Role restrictions applicable to the skill whenever the skill is invoked, defining which data and resources \(e.g., tables, APIs\) it can access. This confirms both the role and the skill has access to the same data and resources and avoids a mismatch.
9.  In the Select a display step, select where to display the skill such as In-product desktop.

10. In the Review and activate step, select a record to test the customized skill.

11. Review the test results and then select **Done** to activate the skill.


## Result

You can now summarize and generate resolution plan for incident records in SOW.

