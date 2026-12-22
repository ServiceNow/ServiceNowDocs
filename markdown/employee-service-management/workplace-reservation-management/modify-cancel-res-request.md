---
title: Share, modify, or cancel a reservation
description: You can view, modify \(update\), or cancel a reservation. Update the reserved workplace item or the date and time for a reservation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-reservation-management/modify-cancel-res-request.html
release: brazil
product: Workplace Reservation Management
classification: workplace-reservation-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 6
breadcrumb: [Reserve workplace items, Workplace Reservation Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Share, modify, or cancel a reservation

You can view, modify \(update\), or cancel a reservation. Update the reserved workplace item or the date and time for a reservation.

## Before you begin

Role required: sn\_wsd\_core.workplace\_user

## About this task

When you submit a reservation, you receive an email notification with the details of your reservation and its status. However, you can also view the details of your reservations, modify or cancel your reservation, and track the progress of your reservation using the **My Reservations** page.

**Note:** As an admin or reservation manager, you cannot edit a reservation opened manually using a URL.

You can also view, edit, or cancel a reservation using the Virtual agent chat support. Navigate to **Workplace Core** &gt; **Workplace service portal**, then select the chat icon \(\[Omitted image "chat-icon.png"\] Alt text: Chat icon.\). Enter your question or select **Show Me Everything** to select from a list of available options to make your reservation changes.

You can also update the reserved workplace item in your reservation and change the date and time of the reservation.

**Note:** You can’t edit a reservation made using Microsoft Exchange Online.

## Procedure

1.  Navigate to **My Reservations** page from any of the following starting points.

<table id="choicetable_prt_yr3_smb"><thead><tr><th align="left" id="d258577e95">

Location

</th><th align="left" id="d258577e98">

Steps

</th></tr></thead><tbody><tr><td id="d258577e104">

**From application navigator**

</td><td>

Navigate to **Workplace Reservation Management** &gt; **Portal** &gt; **My Reservations**.

</td></tr><tr><td id="d258577e125">

**From Workplace Service Portal**

</td><td>

1.  Navigate to **Workplace Core** &gt; **Workplace service portal** &gt; **Workplace Service Portal Home**.

**Note:** You can also raise or submit a request from the Employee Center. On the home page, navigate to **Workplace** &gt; **Browse all Workplace** and select the workplace service.

2.  Open My reservations, then follow these steps:
    1.  Select **Reservations** &gt; **My reservations**
    2.  Select **Open my reservation list** from the Workplace services catalog.
        1.  Select **Catalog** &gt; **Browse by categories** &gt; **Workplace Services Catalog**

**Note:** If there are multiple catalogs configured on the portal, go to the Catalogs list and select **Workplace Services Catalog**.

        2.  Select **Reservation Management** &gt; **Open my reservation list**.


</td></tr></tbody>
</table>    The **My Reservations** page opens in a new tab. All the reservations are listed according to the reservation date. The time is displayed based on the selected building's time zone.

2.  To view the reservations that you have made on behalf of others, select **Requested for** &gt; **Reserved for others** &gt; **.**

3.  Select **View** to view reservations based on their status such as **Upcoming**, **Pending**, **Past**, **Cancelled**, or **All**.

4.  To search for a reservation, enter the details in **Search my reservation**.

5.  Select a reservation to view its details.

    Review the details of your reservation such as reservation number, status, item details, and services available.

6.  Perform the following actions on your reservation:

<table id="table_zrk_gnw_smb"><thead><tr><th>

Action

</th><th>

Steps

</th></tr></thead><tbody><tr><td>

Update a reservation

</td><td>

1.  Select **Change reservation details** from the Actions list.
2.  On the form, update the information that you want to change.
3.  Select **Update reservation details**.
 **Note:**

-   If you’re changing the location of a reservation, ensure that you change the location name in the subject in case it’s mentioned.
-   If you have additional services in the reservation, the workplace service case is closed and a new one is created.

Based on the software version installed by the admin, the case can remain open and only the child cases are created again.

-   If you have additional services in the reservation, the workplace service case remains open until all the service item requests are fulfilled. Based on the configuration set by the admin, unfulfilled service item requests are either updated, or canceled and recreated.


</td></tr><tr><td>

Update additional services of a reservation

</td><td>

1.  Select **Change reservation details** from the Actions list.
2.  Select **Edit** for the service that you want to update.
3.  On the pop-up, perform either of the following steps based on your requirements:
    -   Add another service item
    -   Change the quantity of an existing item
    -   Remove an existing item
4.  Select **Update reservation details**.
 Service items that are within their lead time can't be modified.

 If a back-end error occurs and you're not able to edit the services, contact your admin or case manager to modify the service items.

 **Note:** Based on the configuration set by the admin, one of the following scenarios might occur when you edit a service:

-   The unfulfilled requests that have changes are moved to **Closed Skipped**, and only those requests are created again with the updated information.
-   All the unfulfilled service item requests are moved to **Closed Skipped**, and new requests are created with updated information.


</td></tr><tr><td>

Share reservation details

</td><td>

1.  Select **Share reservation** from the Actions list.
2.  In the **Send reservation details to** field, select the users with whom you want to share the reservation.
3.  In the **Include a note**, enter a note if necessary.
4.  Select **Send**.

The reservation details are shared via an email notification after the reservation is confirmed.

**Note:** You can’t share the details of a group reservation from the parent reservation directly. Instead, you can share the individual reservations that are created from the group reservation.

</td></tr><tr><td>

Cancel a reservation

</td><td>

1.  Select **Cancel reservation** from the Actions list.
2.  Specify a reason for canceling the request in the **Cancel notes** field.
3.  Select **Yes**.


</td></tr></tbody>
</table>
## Result

The reservation is updated with your changes and an email notification is sent with the details of your reservation.

**Parent Topic:**[Reserve workplace items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-reservation-management/reserve-workplace-items.md)

**Related topics**  


[Create a reservation]()

[Auto-resolve recurring reservations]()

[Add invitees as collaborators and create a reservation]()

[Set a location as favorite using the Space details page]()

[Reserve a space near your colleague]()

[Create a multi-day reservation]()

[Create multi-building reservations]()

[Create neighborhood reservations]()

[Create reservation for multiple workplace items]()

[Enable shift-based reservation]()

[Create a reservation along with a shared reservation]()

[Create a reservation including a virtual meeting link]()

[Create a shift reservation]()

[Create a group reservation]()

[Reserve a workplace using the Quick Reservation widget]()

[Download an iCalendar for a reservation]()

[Manage and configure reservation waitlist]()

