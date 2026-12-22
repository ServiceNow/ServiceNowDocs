---
title: Activate ServiceNow Otto for Legal Service Delivery \(LSD\) skills
description: Activate generative AI skills in ServiceNow Otto for Legal Service Delivery \(LSD\) to make them available to legal users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/legal-request-management/activate-lsd-ai-skills.html
release: brazil
product: Legal Request Management
classification: legal-request-management
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [Now Assist, Legal Service Delivery, activate AI skill, AI Admin Hub]
breadcrumb: [Configure AI capabilities, Configure, Legal Request Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Activate ServiceNow Otto for Legal Service Delivery \(LSD\) skills

Activate generative AI skills in ServiceNow Otto for Legal Service Delivery \(LSD\) to make them available to legal users.

## Before you begin

Verify you have installed Legal Counsel Center \(sn\_lg\_cf\_workspace\) - Version 1.5.1 or a later version.

Role required: admin

## About this task

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

The legal request summarization and legal matter summarization skills are available in the base system. To customize a skill, create a copy before modifying the configuration. Activating a customized skill with the same base input table as the original skill automatically deactivates the original skill. For more information, see [Customize a summarization skill in ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/legal-request-management/now-assist-lsd-customize-skill.md).

## Procedure

1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Hub**.

2.  Select the **AI Skills** tab.

3.  Navigate to **Employee** &gt; **LSD**.

4.  On the tile for your skill, select **Activate skill** if it is inactive.

5.  Select the **Define access** section.

    1.  Expand the **User access - Access Control List \(ACL\)** section.

    2.  Select the Edit icon \(\[Omitted image "edit-icon.png"\] Alt text: Edit icon.\).

    3.  Configure the roles that can access the skill.

        -   Select **Any authenticated user** to grant access to any user authenticated on the instance, regardless of role.
        -   Select **Select roles** and add the roles that can access the skill.
        The roles you select are also available in the **Select display** step.

    4.  Expand the **Role restrictions to skill** section and grant data access to additional roles.

        For more information, see [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aia-role-masking.md).

    **Warning:** If new roles are created after an upgrade, add them manually in both **Define access** and **Select display**. Roles added in **Define access** are not automatically selected in **Select display**.

6.  Select **Save and continue**.

7.  Complete the remaining configurations and select **Activate**.


-   **[Customize a summarization skill in ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/legal-request-management/now-assist-lsd-customize-skill.md)**  
If you have the admin role, you can customize a ServiceNow Otto for Legal Service Delivery \(LSD\) skill so that you can use the generative AI skills in Legal Counsel Center and in Core UI.

**Parent Topic:**[AI capabilities for ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/legal-request-management/now-assist-lsd-configuring.md)

