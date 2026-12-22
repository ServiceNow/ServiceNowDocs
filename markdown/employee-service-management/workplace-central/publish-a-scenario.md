---
title: Publish a scenario
description: Publish a scenario to make it available to other users in read-only mode and to enable sending it for approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-central/publish-a-scenario.html
release: australia
product: Workplace Central
classification: workplace-central
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 5
breadcrumb: [Working with Space Optimization, Use, Workplace Central, Workplace Service Delivery, Employee Service Management]
---

# Publish a scenario

Publish a scenario to make it available to other users in read-only mode and to enable sending it for approval.

## Before you begin

Before you publish, make sure that:

-   The scenario must be created. See [Create a scenario](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).
-   The scenario is in the Draft state and has finished processing. You can’t open a scenario that is still processing.
-   All changes to space allocations and assignments must be saved.
-   The Clipboard is empty.
-   The `ALLOCATION_TYPE` system property matches the **Group by** option of the scenario. For example, if the scenario is grouped by workplace entities, the property is set to Workplace entity. If they don’t match, you can’t modify the scenario.

**Important:** If allocation changes in your instance impact the scenario, the system displays a warning on the Space Details panel. You must review the changes, edit the scenario accordingly, then select **Move to valid** before continuing. For more information about allocation changes, see [Reviewing allocation changes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-space-management/reviewing-allocation-changes.md).

\[Omitted image "wsd-central-review-changes.png"\] Alt text: Space details panel displaying a warning about reviewing allocation changes.

Role required: sn\_wsd\_spcmgmt.space\_planner

## About this task

You must be the scenario owner to publish a scenario. Other users, including space admins who don’t own the scenario, can’t edit it, send it for approval, or deploy it. Access the published scenario from the Space optimization module.

When you publish a scenario, the state of the scenario changes from Draft state to Ready state. For more information about the states of a scenario, refer to [Scenario and Building - Views, states, settings, and key features](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/scenario-planning-views-actions-keyfeatures-.md).

## Procedure

1.  Navigate to any one of the following locations:

    -   **All** &gt; **Workplace Central** &gt; **Workplace Central**
    -   **All** &gt; **Scenario Planning** &gt; **My Scenario Plans**
2.  Select the **Space Optimization** icon \(\[Omitted image "space-optimization-icon.png"\] Alt text: Space optimization icon.\).

    The Space optimization dashboard opens.

3.  Open the scenario to publish.

    Follow any one of the following paths.

<table id="choicetable_vtv_5nj_3vb"><thead><tr><th align="left" id="d118739e186">

Path

</th><th align="left" id="d118739e189">

Action

</th></tr></thead><tbody><tr><td id="d118739e195">

**From the Scenarios list section**

</td><td>

1.  At the end of the scenarios list, select **View all**.

A list of all the scenarios created in the application is displayed.

2.  Select the scenario to publish.

You can use the search and filter options on the list.

</td></tr><tr><td id="d118739e220">

**From the Buildings list section**

</td><td>

1.  Select the building that contains the scenario.

The stack plan view of the building opens.

2.  Select **Related scenarios**.
3.  Select the scenario to publish.


</td></tr></tbody>
</table>    The stack plan of the selected scenario opens.

4.  Review the scenario in the Stack plan or Floor map as required.

    Refer to [Review a scenario](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/review-a-scenario.md).

5.  If you made any changes, select **Save**.

    The **Publish** button stays inactive until you save your changes.

6.  Select **Publish**.

    The **Publish** button is available on both the Stack plan and the Floor map for a selected scenario.

    A notification confirms that the scenario was published successfully.


## Result

The scenario is published and the **Send for approval** button is enabled.

You can view all the real estate and allocation changes in the scenario on the **Space Deployment plan** or the **User Deployment plan** tab. The details of all the changes that you performed in the scenario are displayed. The details include space, floor, building, type of change, current value, scenario value, and workplace cases.

If the scenario is grouped by workplace entities, each allocation change on the **Space Deployment plan** tab shows the source and the target. For example, spaces taken from the available spaces of the parent entity show the parent entity as the source and the child entity as the target. Spaces taken from unallocated spaces show Unallocated as the source.

If **Publish** is inactive, save your changes and make sure that the Clipboard is empty.

If you can’t open the scenario, wait until processing completes and refresh the page.

If the scenario shows an allocation warning or you can’t continue, select **Move to valid**. If a workplace entity used in the scenario became inactive, remove its allocations from the scenario, save, and then select **Move to valid**. A change in the parent of a workplace entity doesn’t require any data fix.

## What to do next

[Send a scenario for approval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/send-a-scenario-for-approval.md)

**Parent Topic:**[Working with Space Optimization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-central/working-with-space-optimization.md)

**Related topics**  


[Create a scenario]()

[Viewing or editing a scenario]()

[Review a scenario]()

[Send a scenario for approval]()

[Change owner of a scenario]()

[Deploy a scenario]()

[View scenario change details]()

[Create a copy of an existing scenario]()

[View or edit space allocations of a building]()

[Work on a space assist request]()

[Map based space administration]()

