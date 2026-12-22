---
title: Configure chat recommendation
description: Use the guided setup in the AI Admin Hub console to configure chat recommendation by specifying inputs, setting the display location, and activating the feature.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/configure-chat-reply-recommendation-in-now-assist\_0.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Activate ServiceNow Otto Skills, Configure, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure chat recommendation

Use the guided setup in the AI Admin Hub console to configure chat recommendation by specifying inputs, setting the display location, and activating the feature.

\[Omitted video\] Description: Configure chat recommendation skill

## Before you begin

Role required: admin

Using the chat recommendation skill, you have the options to:

-   Generate a recommended reply based on the context of the conversation.
-   Refine the recommendation by elaborating or shortening the response.

## Procedure

1.  Navigate to **All &gt; AI Admin Hub&gt; AI Skills**.

    If you're already in the AI Admin Hub, select the AI Skills tab.

2.  On the navigation panel, select **Customer**.

    Each workflow contains feature sets.

3.  Select **CSM** as the product.

4.  Select **Activate Skill** for the Chat Recommendation skill.

    Each skill has a guided setup with multiple steps. A check symbol next to each step indicates whether its setup is complete, partially complete, or incomplete. After configuring a step, select **Save and continue** to move forward, or **Back** to return to a previous step.

5.  Select **Choose Input** and review the portal and channel selections that determine where data is pulled from.

    **Note:** You can't modify or deselect default skill input data sources.

6.  Select any additional data sources that you want the Large language model \(LLM\) to take into account when generating a recommendation.

7.  Select a portal for the data source for chat recommendation to be generated for the conversation occurring on that portal.

    This is a mandatory step. Specify a portal and enable a specific channel on the Choose Input page. This enables the skill for chats sent in the selected portal or channel.

8.  Select **Define Availability** to customize how and when the skill capability will exist and be available.

    -   Select **Skill is always available** so no restrictions are placed on when a skill is available.
    -   Select **Customize skill availability** to define conditions and use the condition builder to configure fields and values.
9.  Select **Define access** to determine who can access this skill.

    By selecting specific roles, you're controlling who can use it. The roles you choose will also be available in the next step **Select display**.

    Default and Custom Roles:

    -   If no changes are made, the default role sn\_customerservice\_agent or sn\_customerservice.consumer\_agent will automatically appear in **Define Access** and **Select Display**.
    -   If custom roles were added before the upgrade, they are updated automatically by a script.
    -   If new roles are created after the upgrade, you must manually add them in both the **Define Access** and **Select Display**.

        **Note:** In the **Select Display** step, you can only choose roles that were added in the **Define Access** step. If you add a role in **Define Access**, you still must manually select it in **Select Display** to make it active.

10. Go to **Select display**, the last step, and select where you would like to display the skill.

    **Note:** Chat recommendation is not available in the panel.

    -   **In-product desktop**: When selected, AI skills are displayed on forms and workspaces.
    -   **ServiceNow Otto panel**: When selected, AI skills are available in the panel. Select the down arrow to identify the roles that can use the skill. You can add roles by entering the name of the role in the **User roles** field. You can remove existing roles by selecting the X icon in the role bubble. You must have at least one role specified, but you can add as many roles as you like.
11. Review your choices and complete the configuration by selecting **Activate**.


## Result

Chat recommendation for the workflow is active on the instance.

