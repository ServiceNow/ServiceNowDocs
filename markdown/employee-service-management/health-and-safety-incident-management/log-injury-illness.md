---
title: Log an injury and illness
description: Log an injury and illness that resulted from a health and safety incident.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-incident-management/log-injury-illness.html
release: brazil
product: Health and Safety Incident Management
classification: health-and-safety-incident-management
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 4
breadcrumb: [Work on a safety incident, Manage incidents and observations, Manage, Health and Safety Incident Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Log an injury and illness

Log an injury and illness that resulted from a health and safety incident.

## Before you begin

Role required: sn\_ohs\_im.manager, sn\_ohs\_im.agent, or sn\_ohs\_im.operations\_manager

Users with sn\_ohs\_im.agent or sn\_ohs\_im.operations\_manager role have restricted write access. To add or edit injuries, the incident must be opened by you or assigned to you.

## About this task

Add an injury and illness record for each affected person during the incident.

**Note:** If your admin has turned off the playbook and you're using a tab-based experience for safety incidents, you can associate multiple injuries and illnesses to a single incident. For more information, see [Disable the safety incident playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/disable-safety-incident-playbook.md).

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety Workspace**.

2.  Select the incident management icon \(\[Omitted image "list-icon-hs.png"\] Alt text: Incident Management icon.\) and navigate to the **Lists** tab.

3.  Open a safety incident assigned to you to add the injury to.

4.  Select the **Report an incident** tab.

    The incident playbook opens.

5.  In the **Add injury and illness** activity, add the injury and illness.

    This activity is available only after the **Add event details** and **Add people involved** activities are completed or skipped.

    1.  Select **New**.

    2.  On the form, fill in the fields in the **Person**, **Healthcare**, and **Injury and illness details** sections.

        For field descriptions, see [Injury and illness fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/hs-injury-illness-form.md).

6.  Select **Save**.

    The injury picker section is enabled where you can add injuries on a human body.

7.  In the **What was the injury?** section, add the injury.

    1.  In the visual human body part picker, select the injured body part.

        For regions with sub-parts, such as the head, arms, legs, and hands, select the region and then the specific part.

    2.  In the **Add injury details** dialog box, fill in the fields and select **Save**.

<table id="table_ckg_ylq_dvb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Affected body part

</td><td>

Body part that was injured.Body parts that exist on both sides, such as arm or hand, are labeled Left or Right. The picker highlights only the injured side.

</td></tr><tr><td>

Description

</td><td>

Details of the injury.

</td></tr><tr><td>

Severity

</td><td>

Seriousness of the injury.

</td></tr><tr><td>

Add new injury

</td><td>

Option to add multiple injury types to the same body part.

</td></tr></tbody>
</table>    -   The selected body parts are highlighted on the injury picker based on the severity of the injury. For example, a red region on the body represents a serious injury.
    -   A separate card is created for each injury, even when you add more than one injury to the same body part.
    -   The color on an injury detail card matches with the highlighted color of the related body part.
8.  Manage the injury record as needed.

<table id="choicetable_injury_actions"><thead><tr><th align="left" id="d719406e318">

Action

</th><th align="left" id="d719406e321">

Steps

</th></tr></thead><tbody><tr><td id="d719406e327">

**Add more than one injury**

</td><td>

Select the other injured body parts and add their details.

</td></tr><tr><td id="d719406e336">

**Edit an injury**

</td><td>

Select the injury card or the injured body part. Selecting an injured body part opens its existing injury rather than adding a new one.

</td></tr><tr><td id="d719406e345">

**Delete an injury**

</td><td>

Select the delete icon on the injury card and then select **Delete**.

 You can only delete an injury that you created, or any injury on an incident that you can edit.

</td></tr></tbody>
</table>9.  Select **Save**.

10. Create an HR case for the injury or illness using the **Create HR Case** button, if needed.

    **Note:** This button appears only when the following conditions are met:

    -   Health and Safety Case Management \(sn\_hs\_cm\) application and the Human Resources Scoped App: Core \(com.sn\_hr\_core\) plugin are installed on your ServiceNow instance.
    -   Safety case manager \[sn\_hs\_cm.case\_manager\] role assigned to you.
    -   **Employee** is selected in the **Person type** field.
    For more information, see [Create an HR case from an injury or illness](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/create-hr-case-injury-illness.md).

11. Create a return to work case for the person involved in this injury or illness using the **Create RTW Case** button, if needed.

    **Note:** This button appears only when the following conditions are met:

    -   Health and Safety Case Management \(sn\_hs\_cm\) application is installed on your ServiceNow instance.
    -   Safety case manager \[sn\_hs\_cm.case\_manager\] role assigned to you.
    -   **Employee** is selected in the **Person type** field.
    However, the button doesn't appear when the Human Resources Scoped App: Core \(com.sn\_hr\_core\) plugin is also installed on the instance.

    For more information, see [Create a return to work case from an injury or illness](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/create-rtw-case-injury-illness.md).

12. Research content related to the injury by selecting the Agent assist icon \(\[Omitted image "Form\_AgentAssistIcon.png"\] Alt text: agent assist icon\).

    Agent assist searches the knowledge base using the text from the injury's **Injury description** field and shows relevant articles.


## Result

-   The injury is listed in the Injury and Illness section of the activity. The injury card also appears in the Injuries and Illnesses section in the **Incident Overview** tab.
-   The **Generate OSHA 301 form** button appears based on the following conditions:
    -   The Health and Safety Incident Management OSHA Content Pack \(com.snc.sn\_hs\_im\_osha\) application is installed on your ServiceNow instance.
    -   The **Recordable** option is selected on the injury and illness report.
    -   The safety compliance manager \[sn\_ohs\_im.compliance\_manager\] role is assigned to you.

## What to do next

Select **Mark complete** to complete the playbook activity and move to the next one. If an asset was involved in this injury, add it in the next activity.

**Parent Topic:**[Work on a safety incident](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/work-hs-incident-observation.md)

