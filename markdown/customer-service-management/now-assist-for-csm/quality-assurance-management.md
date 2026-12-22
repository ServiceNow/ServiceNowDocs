---
title: Activate the automated quality assurance skill
description: Installing the ServiceNow Otto for Customer Service Management \(CSM\) plugin automatically installs the dependent ServiceNow Otto for Service Quality plugin. No additional installations are required.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/quality-assurance-management.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [Generative AI, generative AI for Customer Service Management, generative AI for customer service agents]
breadcrumb: [Use Automated Quality Assurance for CSM, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate the automated quality assurance skill

Installing the ServiceNow Otto for Customer Service Management \(CSM\) plugin automatically installs the dependent ServiceNow Otto for Service Quality plugin. No additional installations are required.

## Before you begin

Role required: admin, now assist admin

## About this task

Configure and activate the Automated quality assurance skill, including scoring categories and parameters, their weights \(which must total 100%\), dashboard access, and availability and trigger conditions.

**Note:** In the base system, administrators can modify the display settings, role assignments, and add the custom parameters in the skill.

To activate the skill, perform the following actions.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Skills**.

2.  From the list, select **CSM** as the product from the **Customer** list.

3.  From the **Skills** tab, find the automated quality assurance skill and select **Activate**.

    You can also select **View Details** to get an overview of the skill along with its usage metrics, security, and governance guard rails.

    Each skill has a guided setup with multiple steps. A check symbol next to each step indicates whether its setup is complete, partially complete, or incomplete. After configuring a step, select **Save and continue** to move forward, or **Back** to return to a previous step.

4.  Select **General details** to add the skill name and a brief description.

    **Note:** The fields are read only and can't be edited.

5.  Select **Choose inputs** to add the base input tables and fields.

    The base skill pre-fills the short description, description, work notes, and comments fields.The case table is selected as the base input table by default. All fields in the case table are used to provide context to an LLM to evaluate cases. To change the base input table, you can copy the skill and update your input table.

6.  Select **Define scoring parameters** to add the categories and parameters to calculate the quality assurance score.

    **Note:** You can add parameters, categories, edit weights, and activate or deactivate parameters in this step. You can activate up to 10 parameters at a given time, and the total weight of the active parameters must be up to 100. An error is thrown when the parameter weight does not reach 100 or active parameters aren’t between 1-10. Admins can add custom parameters directly to the skill. To learn how to add a parameter, see [Add a parameter to the skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/add-a-parameter-to-the-skill.md). To learn how to add a category, see [Add a category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/add-new-category.md).

7.  Select **Define triggers** to choose when the skill is triggered.

    After the skill is triggered, it generates the quality assurance review for the record. Trigger friends depend on the case table selected as the base input table in the **Choose inputs** step. The availability of the QA review on the record page is defined in the **Show QA review** step.

8.  Select **Show QA review** to customize when the QA review and the QA icon is visible on the side panel of the case record page.

    Select **Always show QA review** to show the review and the icon on the record pages. Select **Customize when QA review is shown** to show the review and the icon only when certain conditions are met.

    You must manage user role level permissions and visibility of skill content in the **Define access** and the **Select display** steps respectively.

    To add the quality assurance component to a custom record page, see [Now Support article](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241426).

9.  In the **Show dashboard** step, choose whether to enable and show the quality assurance dashboard on the workspace landing page and define who can access it.

    Enable the **Quality assurance dashboard** to display comprehensive QA scores and trends at the team and agent level. Select the toggle in the **Quality assurance dashboard** to enable users to view the entire Auto QA dashboard.

    To limit access to a group of users, you can set conditions in the **Restrict access to the dashboard** fields. The fields are taken from the sys\_user\_group member table. Manage user role level permissions and visibility of skill content in the **Define access** and the **Select display** steps respectively.

10. Select **Define access** to determine who has access to this skill.

11. In the **Select Display** step, toggle the display on to make the skill visible in the in-product desktop for specific roles.

    By default, the skill is available to customer service managers and customer service agents.

12. Select **Review and Activate** to review your skill configurations.

13. Select **Activate skill** to turn on the skill.

    A green **Active** tag is displayed on the skill card to define that the skill is now active.


**Related topics**  


[Use Automated Quality Assurance for CSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

[Use automated quality assurance dashboard as a live agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/use-quality-assurance-dashboard-as-an-agent.md)

[Use automated quality assurance dashboard as a manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/use-quality-assurance-dashboard-as-a-manager.md)

