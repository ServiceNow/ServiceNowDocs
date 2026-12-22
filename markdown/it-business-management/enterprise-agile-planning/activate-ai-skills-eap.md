---
title: Activate ServiceNow Otto skills for EAP
description: Activate the ServiceNow Otto skills that you want to use in Enterprise Agile Planning \(EAP\), and configure their triggers, user access, and display settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/enterprise-agile-planning/activate-ai-skills-eap.html
release: australia
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
keywords: [Activate ServiceNow Otto skills for EAP, AI Admin Hub, Default OFF AI skills]
breadcrumb: [Configure, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
---

# Activate ServiceNow Otto skills for EAP

Activate the ServiceNow Otto skills that you want to use in Enterprise Agile Planning \(EAP\), and configure their triggers, user access, and display settings.

## Before you begin

**Important:** Beginning with the December 2026 release, these generative AI skills are turned OFF by default.

Ensure that ServiceNow Otto for Strategic Portfolio Management is installed on your instance.

Role required: sn\_nowassist\_admin.nsa\_admin or admin

## About this task

Activate only the skills that are relevant to your use cases and business needs. After you activate a skill, it's available to users based on the user access and display settings that you choose.

The Create stories agentic workflow isn't a skill. Activate and configure it in AI Agent Studio. For more information, see [Configure Create stories agentic workflow with ServiceNow Otto for SPM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/enterprise-agile-planning/configure-create-stories-agentic-workflow-now-assist-for-spm.md).

The guided setup steps vary by skill, so some of the following steps might not appear.

## Procedure

1.  Navigate to **Admin** &gt; **AI Admin Hub**.

2.  Select **AI Skills**.

3.  In the navigation panel, select **Technology** &gt; **SPM**.

4.  Select **Activate** from a skill card.

5.  Review the input fields for the skill.

    A check mark next to each step indicates whether the step is completed, partially completed, or not completed. After configuring a step, select **Save and continue** to go to the next step. Return to a previous step by selecting **Back**.

    **Note:** Some configuration options are read-only.

6.  Define the trigger for the skill.

    -   Automatic: The skill is initiated without user interaction.
    -   User trigger: The skill is initiated when by an user action.
7.  Define and review the user accesses.

8.  Choose where to display the skill.

    The display options may vary from skill to skill.

    **In-product desktop**: When selected, the skill is displayed on forms and workspaces.

9.  Open the role selection list next to the Display toggle, and select the roles that can use the skill.

    The user roles added in the **Define access** page for each ACL can be selected in this step.

10. Review the configuration and select **Activate**.


## What to do next

To change the settings of an active skill, select **Edit Configuration** for the skill. The same guided setup opens. After you review the steps, select **Done**.

**Related topics**  


[ServiceNow Otto skills for EAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/enterprise-agile-planning/ai-skills-eap.md)

[Configure Create stories agentic workflow with ServiceNow Otto for SPM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/enterprise-agile-planning/configure-create-stories-agentic-workflow-now-assist-for-spm.md)

