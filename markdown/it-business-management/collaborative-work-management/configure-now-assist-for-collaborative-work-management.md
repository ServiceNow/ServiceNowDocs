---
title: Configure ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)
description: If you have the admin role, you can configure the implementation for the ServiceNow Otto for CWM application. This lets your team members utilize generative AI skills in the CWM workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/configure-now-assist-for-collaborative-work-management.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)

If you have the admin role, you can configure the implementation for the ServiceNow Otto for CWM application. This lets your team members utilize generative AI skills in the CWM workspace.

## Before you begin

-   The minimum version of CWM application that is required to support ServiceNow Otto for CWM features is v11.0.1. If you're on earlier versions, upgrade your app through Application Manager. See [Update an application or plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/update-application-app-mgr.md).
-   Install the Collaborative Work Management - Advanced plugin \(sn\_ai\_cwm\_advanced\). ServiceNow Otto for Collaborative Work Management \(CWM\) skills require this plugin and aren't supported without it.
-   Install the ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\) plugin \(sn\_cwm\_ai\). See [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).
-   [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md).

Role required: admin

## About this task

Use the AI Admin Hub console to configure ServiceNow Otto for CWM. All ServiceNow Otto for CWM skills are deactivated by default. To activate a skill or update its configuration, follow the steps below.

Use the AI Admin Hub console to activate the following skills of ServiceNow Otto for CWM.

-   CWM Doc generation and insights
-   CWM text to formula generation
-   Acceptance criteria generation
-   Tasks generation
-   CWM scrum tasks generation
-   CWM subtask generation
-   CWM contextual task generation
-   CWM file import

    **Note:** The ServiceNow AI lens platform skill must be active along with the CWM file import skill for users to import tasks from files.


**Note:** Now LLM Service is the default provider for ServiceNow Otto for Collaborative Work Management \(CWM\) application's skills, and Gemma 4 is the default model.

## Procedure

1.  Navigate to **Admin** &gt; **AI Admin Hub** &gt; **AI Skills**.

    \[Omitted image "na-cwm-config-1.png"\] Alt text: The AI Admin Hub option under the Admin menu.

    The **AI Skills** tab of the AI Admin Hub console is displayed.

2.  From the **Technology** grouping, select **CWM**.

    The skills for CWM are displayed as tiles.

    \[Omitted image "na-cwm-config-2.png"\] Alt text: The CWM skills in the Technology menu.

    **Note:** From the **Platform** grouping, select **Others** to activate the ServiceNow AI lens skill.

3.  For the skill that you want to activate, select **Activate skill**.

4.  Review the skill configuration settings from the following sections.

    To edit the inputs, switch your application scope to **ServiceNow Otto for Collaborative Work Management \(CWM\)**. For more information on these inputs, see [Skill inputs for ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/skill-inputs-now-assist-for-cwm.md).

    **Note:** The configuration steps may vary for each skill. All steps are listed here but may not be applicable for every CWM skill. The display options are also available based on the skill.

    1.  Choose inputs: These are the skill settings for summarizing and refining selected content within a CWM Doc page.

        \[Omitted image "na-cwm-config-4.png"\] Alt text: The Choose inputs step of configuration.

    2.  Select **Save and continue**.
    3.  Page inputs: These are the skill settings for summarizing the whole content of a CWM Doc page.

        \[Omitted image "na-cwm-config-5.png"\] Alt text: The Page inputs step of configuration.

    4.  Select **Save and continue**.
    5.  Define access: Review who has access to skills.

        -   Configure ACLs or role-based permissions to ensure who can view or edit the skills.
        -   Review role restrictions to skill.
        \[Omitted image "na-cwm-config-6.png"\] Alt text: The Define access step of configuration.

    6.  Select **Save and continue**.
    7.  Select display:

        -   In-product desktop: Enabling this option shows the skill within the CWM workspace.
        -   ServiceNow Otto panel: Enabling this option shows the skill within the ServiceNow Otto panel.
        -   ServiceNow Otto context menu: Enabling this option shows the skill within a form field in the CWM workspace.
        \[Omitted image "na-cwm-config-7.png"\] Alt text: The Select display step of configuration.

    8.  Select **Save and continue**.
    9.  Review and activate: Review your selections for the skill.

        \[Omitted image "na-cwm-config-3.png"\] Alt text: Review and activate the skill.

5.  Select **Activate**.


## Result

The skill is successfully activated.

## What to do next

Return to the CWM skill grouping and repeat the process to activate any remaining skills.

If you have custom roles that require access to a skill, update the ACLs for those roles that require access. For more information, see [Implement access control in AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aia-security-implementation.md).

**Related topics**  


[Skill inputs for ServiceNow Otto for Collaborative Work Management \(CWM\) \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/skill-inputs-now-assist-for-cwm.md)

