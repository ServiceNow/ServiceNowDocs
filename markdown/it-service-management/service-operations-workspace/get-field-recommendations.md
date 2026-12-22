---
title: Get field recommendations
description: Get incident field recommendations in Service Operations Workspace while creating or updating incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/get-field-recommendations.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Recommended Actions for ITSM in Service Operations Workspace, Managing IT services in your organization, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Get field recommendations

Get incident field recommendations in Service Operations Workspace while creating or updating incidents.

## Before you begin

Role required: admin

## About this task

-   Field recommendations are only available in the Advanced Recommended actions for ITSM application, which requires the ITSM Pro package subscription.
-   The recommendations associated with field recommendations must be active.
-   The field recommendations must be configured in the Recommended Actions. For more information, see [Create a field recommendation in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-field-recs-create.md).

## Procedure

1.  Navigate to **All** &gt; **Workspace Experience** &gt; **Workspaces** &gt; **Service Operations Workspace**.

2.  Perform one of the following actions to start creating an incident.

<table id="choicetable_vrd_rrt_tsb"><thead><tr><th align="left" id="d243263e109">

Option

</th><th align="left" id="d243263e112">

Description

</th></tr></thead><tbody><tr><td id="d243263e118">

**From the List menu**

</td><td>

1.  From the primary navigation, select the list icon \(\[Omitted image "lists\_icon.png"\] Alt text: List icon\).
2.  Select the add icon \(\[Omitted image "add-icon.png"\] Alt text: add icon\) next to the **List** tab.
3.  Select **New Incident**.


</td></tr><tr><td id="d243263e157">

**From an incident list**

</td><td>

1.  Navigate to a list of incidents.

**Note:** The following lists are available for incidents:

    -   Assigned to me
    -   Unassigned
    -   Open
    -   Resolved
    -   All
2.  Select **New**.


</td></tr><tr><td id="d243263e197">

**From an interaction**

</td><td>

1.  Open an interaction.
2.  From the record page, select **Create incident**.


</td></tr></tbody>
</table>3.  In the **Description** field and the **Short description** field, enter a description and a short description for the incident.

4.  Perform one of the following actions to get the field recommendations:

    -   If you're on a version prior to 4.2, then press the Tab key to get the field recommendations.

        The fields are auto-filled or recommended based on the output defined in the recommendation.

        \[Omitted image "ra-field-recommendation.png"\] Alt text: UI of the field recommendations on a new incident form when using a version prior to 4.2.

    -   If you're using a version later than 4.2, select the required fields to see the field recommendations in the drop-down list.

        \[Omitted image "ra\_get\_field\_recommendations\_drop-down.png"\] Alt text: UI of the field recommendations on a new incident form when using a version later than 4.2.


**Parent Topic:**[Recommended Actions for ITSM in Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/recommended-actions-for-itsm-in-service-operations-workspace.md)

