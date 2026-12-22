---
title: Use the receptionist portal
description: Use the receptionist portal to manage visitor activity in your workplace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-visitor-management/use-receptionist-portal.html
release: brazil
product: Workplace Visitor Management
classification: workplace-visitor-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Manage, Workplace Visitor Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Use the receptionist portal

Use the receptionist portal to manage visitor activity in your workplace.

## Before you begin

Role required: sn\_wsd\_visitor.staff

## Procedure

1.  Navigate to **All** &gt; **Self-service** &gt; **Employee Center**.

2.  On the Employee Center portal, select **Help Center** &gt; **Workplace Services**.

3.  From the Workplace Services, select **Manage receptionist desk**.

    The receptionist portal page opens with a dashboard of visits for the current day.

4.  Change the location of the portal from the location list under the `Visitors` header label.

    The locations in the list are fetched from the workplace profile of the receptionist. The primary workplace location is selected by default.

5.  Perform any of the following actions based on your preference.

<table id="choicetable_x42_ksz_n3c"><thead><tr><th align="left" id="d583246e118">

Action

</th><th align="left" id="d583246e121">

Steps

</th></tr></thead><tbody><tr><td id="d583246e127">

**View visitor details**

</td><td>

Select a visitor to view their details in the details panel.You can also search for the visitor using the visitor name, email, or host.

The following details are displayed on the panel:

-   Visitor name
-   Visitor email
-   Pre-check tasks status
-   Host info like the host's name and email
-   Visit details like the date, time, location, and purpose
**Note:** You can set the visibility of the details panel as persistent by selecting the expand details panel icon \(\[Omitted image "image.visitor-expand-details-icon"\] Alt text: Expand details panel icon.\).

</td></tr><tr><td id="d583246e165">

**View other visitor states**

</td><td>

1.  On the receptionist portal, expand the **Others** column.
2.  Select the filters icon, then select the states you want to include in the column.
    -   Cancelled
    -   Completed
    -   Disappeared
    -   No Show


</td></tr><tr><td id="d583246e200">

**Select multiple visitors**

</td><td>

Use the `Command` or `Ctrl` key to select multiple visitors.You can perform actions like check-in, check-out, or print badges for all the selected visitors.

</td></tr><tr><td id="d583246e217">

**Complete pre-check tasks**

</td><td>

1.  Select a visitor from the Expected column.

The visitor must have the `Pre-check pending` status.

2.  On the details panel, select **Open tasks**.
3.  Ensure that the visitor completes the following tasks.
    -   Visitor Details: Fill in the details of the visitor.

The First name and Last name are required.

    -   Visitor Documents: Upload or take a picture of the visitor and their ID.
    -   Sign Policies: Ensure that the visitor reads and acknowledges the policies.

The visitor might have to provide a signature based on the configuration set by the admin.

</td></tr><tr><td id="d583246e262">

**Check-in a visitor**

</td><td>

1.  Select visitors from the Expected column.
2.  Verify that the visitor has completed their pre check-in tasks.

If the pre-check is not complete, the visitor can complete their tasks on the portal.

3.  On the visitor card or the details panel, select **Check in**.

Alternatively, you can drag the visitor card into the checked in visitors column.

 You can undo a check-in by selecting **Undo Check-In** from the context menu in the details panel.

</td></tr><tr><td id="d583246e296">

**Start a break**

</td><td>

1.  Select visitors from the Checked-In column.
2.  On the details panel, from the context menu, select **Start break**.
 Visitors who are on break are displayed in the checked-out column.

</td></tr><tr><td id="d583246e320">

**End a break**

</td><td>

1.  Select visitors who are on break from the Checked-Out column.
2.  On the details panel, from the context menu, select **End break**.
 Visitors who end their break are moved to the checked-in column.

</td></tr><tr><td id="d583246e344">

**Print visitor badges**

</td><td>

1.  Select visitors from the Checked-In column.
2.  On the details panel, select **Print Badge**.

A badge with the visitor details is displayed in a new browser tab.

3.  Print the badge by using your web browser's print options.


</td></tr><tr><td id="d583246e370">

**Check-out a visitor**

</td><td>

1.  Select the visitor from the Checked-In column.
2.  On the visitor card or the details panel, select **Check out**.

Alternatively, you can drag the visitor card into the checked out visitors column.

 You can undo a check-out by selecting **Undo Check-Out** from the context menu in the details panel.

</td></tr><tr><td id="d583246e399">

**Create a visit**

</td><td>

1.  Select **Create new visit**.
2.  On the New visit form, fill in the fields.

For a description of the field values, see [New visit form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/new-visit-form.md).

3.  Select **Create Visit**.
4.  Add internal or external visitors.

For more information about adding visitors, see [Adding visitors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/adding-visitors.md).

5.  Select **Confirm**.


</td></tr></tbody>
</table>
**Parent Topic:**[Managing visitor registrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/manage-visitor-registrations.md)

**Related topics**  


[Update a visitor registration]()

[View visitor registrations]()

[View visitor policy confirmations]()

[Visitor registration states]()

[Anonymize a visitor]()

[Apply visitor management archive policy]()

