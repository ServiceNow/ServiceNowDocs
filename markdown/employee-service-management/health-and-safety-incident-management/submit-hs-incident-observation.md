---
title: Submit a safety incident as an employee
description: Submit a safety incident through the Employee Center to report it to the safety department for an investigation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-incident-management/submit-hs-incident-observation.html
release: brazil
product: Health and Safety Incident Management
classification: health-and-safety-incident-management
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 4
breadcrumb: [Submit, Health and Safety Incident Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Submit a safety incident as an employee

Submit a safety incident through the Employee Center to report it to the safety department for an investigation.

## Before you begin

Role required: sn\_ohs\_im.reporter

## About this task

If there's an emergency, you can use the Health and Safety contacts knowledge article to access the emergency contact list. This knowledge article includes local health and safety team contact numbers and emergency response numbers. Employees can use these contacts to report a health and safety incident or emergency.

To open the emergency contacts knowledge article from the Employee Center, navigate to **Help center** &gt; **Health and Safety** &gt; **Policies and procedures** &gt; **Health and Safety Contacts**.

## Procedure

1.  Navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.

2.  In the Employee Center, navigate to **Help center** &gt; **Health and Safety** &gt; **Health and Safety Incidents**.

    -   Select **Report Health and Safety Incident - Basic** to report an incident with basic information.
    -   Select **Report Health and Safety Incident - Advanced** to report an incident that includes its detailed information such as injured people, injury details, hazards, and assets involved in the incident.
3.  On the form, fill in the fields.

    **Note:**

    -   The map loads when the **Use map location** check box is selected. On the map, the Google search box can be used to find the exact location of the incident or observation.

        For more information on configuring the visibility of the Google search box on the map, see [Configure the location search bar visibility on the map](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/hs-configure-property-hide-map-location.md).

    -   The **Contractor** option appears only when the Health and Safety Contractor Management \(sn\_hs\_crm\) application is installed on your instance. For more information, see [Additional features in Health and Safety](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/install-hs-incident-mgmt.md). The field only lists users who have the \[snc\_external\] role assigned to them and have their Health and Safety profile created. For more information, see [Assign Health and Safety profile to a user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-core/assign-hs-profile-user.md).
4.  If you have selected the **Report Health and Safety Incident - Advanced** form, use the **Describe the event** section to add more details about the incident.

<table id="table_bjs_5xp_2bc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Is there an injured person?

</td><td>

Option to indicate if there's an injured person resulting from the incident.The **Injured people** section appears when **Yes** is selected in this field.

</td></tr><tr><td>

Injured people

</td><td>

Name and injury details of the person injured during the incident.1.  Select **Select injured people**.
2.  In the **Add injured person** section, add the person who got injured and the type of the injury.
3.  In the **Add injured body parts** section, add injury details for each body part injured during the incident.

Select a body part in the visual injury picker, then select **Severity** and **Affected body part**, and add **Description** about the injury.

To add multiple injury types to the same body part, select **Add New Injury** and fill in the fields.

4.  Select **Save**.
If there are more than one affected persons in this incident, add each. You can add each person only once per incident.

When you submit the form, one injury and illness record is created for each injured person, and one injury record is created for each injured body part.

</td></tr><tr><td>

Other people involved

</td><td>

People who are directly or indirectly connected to the incident, such as an injured person, collaborators, witnesses, and other relevant individuals. These individuals can be from within or outside your organization.If there are other people involved in the incident, add their names. Select **Add people involved** to add them. For more information, see [People Involved form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/hs-people-involved-form.md).

If the incident involves more than one person, add each.

</td></tr><tr><td>

Select hazards

</td><td>

If there's a hazard identified during this incident, add it using the **Select hazards** button. Select all the hazards identified for this incident.

Only active hazards that have an active risk category appear in the Select hazards window. For more information, see [Define Health and Safety hazards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-risk-management/hs-define-hazards.md).

If there are other hazards that are identified and not available in the **Select hazards** window, enter them manually in the **Other hazards** field.

</td></tr><tr><td>

Add Assets

</td><td>

If an asset was involved in this incident, add it using the **Select assets** button. Add all the assets that are involved in this incident.

**Note:** The assets field appears only when Expanded Model and Asset Classes \[sn\_ent\] application is installed.

For more information, see [Additional features in Health and Safety](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/install-hs-incident-mgmt.md)

</td></tr></tbody>
</table>5.  If necessary, attach an image about the incident using the add attachments icon \(\[Omitted image "icon-add-attachment.png"\] Alt text: Add attachment icon.\).

6.  Select **Submit**.

7.  To track the status and updates to your safety incident, navigate to the **My Requests** list and open the record.


## Result

-   The safety incident is submitted in the New state and is available in the **My Requests** list in the Employee Center.

-   The affected employee receives a pre-configured email notification about the incident submission.

## What to do next

As a safety manager or agent, if the incident isn’t assigned to you, you can assign it to yourself and start working on it. You can also assign it to another safety agent. For more information, see [Assign a safety incident or observation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/assign-hs-incident-observation.md).

**Parent Topic:**[Submitting safety incidents and observations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/submitting-safety-incidents-obvs.md)

