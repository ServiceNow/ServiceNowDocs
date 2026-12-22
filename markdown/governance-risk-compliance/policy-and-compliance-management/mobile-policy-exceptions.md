---
title: Process pending approvals for Policy exceptions with the GRC Mobile application
description: Approve or reject pending policy exceptions and policy exception extension requests that are assigned to you.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/policy-and-compliance-management/mobile-policy-exceptions.html
release: brazil
product: Policy and Compliance Management
classification: policy-and-compliance-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Managing mobile experience for GRC Policy and Compliance, Use, Policy and Compliance Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Process pending approvals for Policy exceptions with the GRC Mobile application

Approve or reject pending policy exceptions and policy exception extension requests that are assigned to you.

## Before you begin

Role required: Compliance manager \(sn\_compliance.manager\)

## About this task

With this applet, you can perform the following tasks on a list of policy exception records:

-   Edit
-   Request more information
-   Approve, or reject pending policy exceptions or extension requests
-   View the details of the record or add a work note prior to processing the request

Time to complete this task: 5-10 minutes.

## Procedure

1.  If you are not logged in to your ServiceNow AI Platform instance on your mobile device, for more information see [Log in to the GRC Mobile application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/policy-and-compliance-management/mobile-login-P-C-app.md).

2.  With the Policy and Compliance landing screen displayed, tap **Policy Exceptions**.

    If you navigate away from the GRC Mobile application after you have logged in, tap the Now Agent app at any time to return to the last screen you had displayed.

    \[Omitted image "mobile\_Policy\_and\_Compliance\_overview-app\_rd.png"\] Alt text: Policy Exceptions applet highlighted.

    The Policy Exceptions screen is displayed with a list of records.

    \[Omitted image "mobile-exception-list.jpg"\] Alt text: Policy Exceptions list.

3.  If you want to reduce the number of records that are displayed on the screen, see [Filter records with the GRC Mobile application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/policy-and-compliance-management/mobile-pc-set-filters.md) to search for records that match specific search criteria.

    Filtering records on screens in the mobile app works like filtering with a condition builder on the ServiceNow AI Platform. Setting filters can reduce the number of records that are displayed on screens.

4.  To edit, approve or reject, or request more information about a policy exception directly from the list of records displayed on the screen, swipe left on a record to open the menu.

    \[Omitted image "mobile-policy-exception-swip.png"\] Alt text: Policy Exception swipe action.

5.  On the menu that is displayed, choose one from the following table to continue.

<table id="choicetable_khx_51t_xhb"><thead><tr><th align="left" id="d170432e182">

Option

</th><th align="left" id="d170432e185">

Description

</th></tr></thead><tbody><tr><td id="d170432e191">

**Tap the menu icon \(\[Omitted image "mobile-top-menu-rotated.png"\] Alt text: Swipe menu icon.\)**

</td><td>

From the fields that are displayed, choose one to continue.-   Tap **Request more information**.

In the Additional comments field, enter a comment to the user who requested the policy exception request. Your request is sent to the originator of the exception request and the extension number is included with your comment. Tap the send icon \(\[Omitted image "mobile\_instances\_send\_droid.png"\] Alt text: Send icon.\) or **Submit** to submit your request.

After your request is sent, the option to request more information is no longer available from the menu until the requester provides the information and requests approval once again. If available, tap the **Activity Stream** tab on the policy exception record and refer to the work notes for the audit trail.

-   Tap **Edit** and tap a field to edit the Valid from, Valid to, and Approver fields.

**Note:** Only users from your approval group are available for the Approver field.

Tap the Send icon \(\[Omitted image "mobile\_instances\_send\_droid.png"\] Alt text: Send icon.\) or **Submit** to save and submit your changes.

-   Cancel the operation and return to the exception record list.


</td></tr><tr><td id="d170432e255">

**Approve**

</td><td>

In the Additional comments field, enter comments. Comments are optional for approvals. Tap the calendar icon to edit the Valid to date. Tap **OK** followed by the Send icon \(\[Omitted image "mobile\_instances\_send\_droid.png"\] Alt text: Send icon.\) or **Submit** to save and submit your changes.

</td></tr><tr><td id="d170432e276">

**Reject**

</td><td>

In the Additional comments field, enter comments. Comments are required for rejections. Tap the Send icon \(\[Omitted image "mobile\_instances\_send\_droid.png"\] Alt text: Send icon.\) or **Submit** to save and submit your changes.

</td></tr></tbody>
</table>6.  To approve or reject a policy exception extension request directly from the list of records displayed on the Policy Exceptions screen after you have requested more information, swipe left on a record to open the menu.

    \[Omitted image "mobile-policy-ext-except-menu.png"\] Alt text: Swipe menu on exception extension request.

7.  On the menu for policy extension that is displayed, choose one to continue.

<table id="choicetable_rt2_ldt_xhb"><thead><tr><th align="left" id="d170432e322">

Option

</th><th align="left" id="d170432e325">

Description

</th></tr></thead><tbody><tr><td id="d170432e331">

**Approve the extension**

</td><td>

In the Additional comments field, enter comments. Comments are optional for approvals.In the Requested extension field, tap the calendar icon to edit the date. Tap **OK** followed by the Send icon \(\[Omitted image "mobile\_instances\_send\_droid.png"\] Alt text: Send icon.\) or **Submit** to save and submit your changes.

</td></tr><tr><td id="d170432e355">

**Reject the extension**

</td><td>

In the Additional comments field, enter comments. Comments are required for rejections. Tap the Send icon \(\[Omitted image "mobile\_instances\_send\_droid.png"\] Alt text: Send icon.\) or **Submit** to save and submit your changes.

</td></tr></tbody>
</table>8.  Alternatively, with the Policy Exceptions screen displayed, tap a record on the list to open it and review more details.

    With the fields on the record displayed, choose one in the following table to continue.

    \[Omitted image "mobile-exception-record.png"\] Alt text: Policy Exception record details.

<table id="choicetable_zfb_gdt_xhb"><thead><tr><th align="left" id="d170432e397">

Option

</th><th align="left" id="d170432e400">

Description

</th></tr></thead><tbody><tr><td id="d170432e406">

**Details tab**

</td><td>

With details tab selected, choose one to continue.-   View the fields for details about the Policy Exception record.

If displayed, tap the **Policy** field to display a list of policies and tap an item to display the Policy record.

Tap the **Control Objective** field to display a list of control objectives. Tap an item on the list to open the record.

-   At the top right of the screen, tap the menu icon \(\[Omitted image "mobile-top-menu.png"\] Alt text: Top menu icon.\). Approve or reject the pending policy exception request, or edit it and request more information. Follow the steps described in the preceding table. If the extension request menu is displayed, follow the steps described in the preceding table to approve or reject the extension request.


</td></tr><tr><td id="d170432e441">

**Activity Stream tab**

</td><td>

With the Activity Stream tab selected, choose one to continue.-   View work notes and additional comments. Tap the plus icon \[Omitted image "mobile\_instances\_plus.png"\] Alt text: Plus icon. to add a work note or attach a file.
-   At the top right of the screen, tap the menu icon \(\[Omitted image "mobile-top-menu.png"\] Alt text: Top menu icon.\). Approve or reject the pending policy exception request, or edit and request more information. Follow the steps described in the preceding table. If the extension request menu is displayed, follow the steps described in the preceding table to approve or reject the extension request.


</td></tr><tr><td id="d170432e471">

**Related Lists**

</td><td>

With the Related lists tab selected, follow these steps.

 1.  Tap **Impacted Controls** to view the items on the Impacted Controls related list.
2.  On the list that is displayed, tap an item to open the record and view more details.
 At the top right of the screen, tap the menu icon \(\[Omitted image "mobile-top-menu.png"\] Alt text: Top menu icon.\). Approve or reject the pending policy exception request, or edit and request more information. Follow the steps described in the preceding table. If the extension request menu is displayed, follow the steps described in the preceding table to approve or reject the extension request.

</td></tr><tr><td id="d170432e504">

**Screen icons at the bottom of the screen.**

</td><td>

On the bottom of the screen, choose one to continue.-   Tap the Policy and Compliance icon to return the landing screen.
-   If displayed, tap an icon to open another ServiceNow® mobile app.
-   Tap **More**:
    -   Tap **Notification** to view notifications from the ServiceNow AI Platform and the GRC Mobile application.
    -   Tap **Settings** followed by **Logout** to log out of the current instance.


</td></tr></tbody>
</table>
**Parent Topic:**[Managing mobile experience for GRC Policy and Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/policy-and-compliance-management/mobile-policy_compliance-ovrvw.md)

