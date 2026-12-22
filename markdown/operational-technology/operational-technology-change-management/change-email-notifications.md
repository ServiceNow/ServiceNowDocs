---
title: OT Change email notifications
description: Use email notifications to alert users when an Operational Technology \(OT\) change request or a change task is updated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-change-management/change-email-notifications.html
release: brazil
product: Operational Technology Change Management
classification: operational-technology-change-management
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 3
breadcrumb: [Use, Operational Technology Change Management, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# OT Change email notifications

Use email notifications to alert users when an Operational Technology \(OT\) change request or a change task is updated.

The notifications for OT change requests and change tasks are listed in the following tables. These notifications are automatically sent by email when the conditions described in the tables are met. For example, when a work note is added to the OT change request record, the users in the **Work note list**, **Assigned to**, and **Assignment group** fields are automatically notified.

<table id="table_n1f_vgd_mzb"><thead><tr><th>

Name

</th><th>

When to send

</th><th>

Who receives it

</th><th>

What it contains

</th></tr></thead><tbody><tr><td>

Change assigned to me

</td><td>

When the **Assigned to** field changes and is not empty

</td><td>

User who's assigned the change

</td><td>

Subject: &lt;Change request number&gt; notification Body:

Short Description: &lt;Short description&gt;

Click here to view Change Request: &lt;URL to the change request&gt;

Site: &lt;Site name&gt;

OT Device: &lt;OT device&gt;

Equipment Model Entity: &lt;Equipment model entity&gt;

Description: &lt;Description&gt;

</td></tr><tr><td>

Change assigned to my group

</td><td>

When the **Assignment group** field changes and is not empty

</td><td>

Assignment group

</td><td>

Subject: Change &lt;number&gt; has been assigned to group &lt;assignment group&gt;Body:

Short Description: &lt;Short description&gt;

Click here to view Change Request: &lt;URL to the change request&gt;

Site: &lt;Site name&gt;

OT Device: &lt;OT device&gt;

Equipment Model Entity: &lt;Equipment model entity&gt;

Description: &lt;description&gt;

</td></tr><tr><td>

Change commented

</td><td>

When the change request is commented

</td><td>

-   Requested By
-   Watch list

</td><td>

Subject: &lt;Change request number&gt; comments addedBody:

Short description: &lt;Short description&gt;

Click here to view Change Request: &lt;URL to the change request&gt;

Comments: &lt;Comments added to the change request&gt;

</td></tr><tr><td>

Change worknoted

</td><td>

When a work note is added to the change request.

</td><td>

-   Work note list
-   Assigned to
-   Assignment group

</td><td>

Subject: &lt;Change request number&gt; work notes added Body:

Short description: &lt;Short description&gt;

Click here to view Change Request: &lt;URL to change request&gt;

Work notes: &lt;Work notes added to change request&gt;

</td></tr><tr><td>

Change approved

</td><td>

When the change request is approved

</td><td>

-   Assigned to
-   Assignment group

</td><td>

Subject: &lt;Record class name&gt; &lt;number&gt; has been &lt;approval display value&gt;Body:

Short Description: &lt;Short description&gt;

Click here to view &lt;record class name&gt;: &lt;URL to record&gt;

Description: &lt;Description&gt;

</td></tr><tr><td>

Change rejected

</td><td>

When the change request is rejected

</td><td>

-   Assigned to
-   Assignment group

</td><td>

Subject: &lt;Record class name&gt; &lt;number&gt; has been &lt;approval display value&gt;Body:

Short Description: &lt;Short description&gt;

Click here to view &lt;record class name&gt;: &lt;URL to record&gt;

Description: &lt;Description&gt;

</td></tr><tr><td>

Change on hold

</td><td>

When the change request is put on hold

</td><td>

Requested By

</td><td>

Subject: &lt;Change request number&gt; has been put on holdBody:

Hello &lt;user who created change request&gt;,

The &lt;Change request number&gt; you requested has been put on hold. The reason for the request being put on hold is: &lt;Reason for change request being put on hold&gt;

Click here to view your change request: &lt;URL to change request&gt;

</td></tr><tr><td>

Change off hold

</td><td>

When the change request is taken off hold

</td><td>

Requested By

</td><td>

Subject: &lt;Change request number&gt; has been taken off holdBody:

Hello &lt;user who created change request&gt;,

The &lt;Change request number&gt; you requested has been taken off hold and is in the &lt;Updated state field&gt; state.

Click here to view your change request: &lt;URL to change request&gt;

</td></tr></tbody>
</table><table id="table_cdj_cpg_szb"><thead><tr><th>

Name

</th><th>

When to send

</th><th>

Who receives it

</th><th>

What it contains

</th></tr></thead><tbody><tr><td>

Change task assigned to me

</td><td>

When the **Assigned to** field changes and is not empty

</td><td>

Person who is assigned the change task

</td><td>

Subject: &lt;Change task number&gt; notification -- &lt;Short description&gt;Body:

Short Description: &lt;Short description&gt;

Click here to view Change Task: &lt;URL to change task&gt;

Site: &lt;Site name&gt;

OT Device: &lt;OT device&gt;

Equipment Model Entity: &lt;Equipment model entity&gt;

Description: &lt;Description&gt;

</td></tr><tr><td>

Change task assigned to my group

</td><td>

When the **Assignment group** field changes and is not empty

</td><td>

Assignment group

</td><td>

Subject: &lt;Change task number&gt; notification -- &lt;Short description&gt;Body:

Short Description: &lt;Short description&gt;

Click here to view Change Task: &lt;URL to change task&gt;

Site: &lt;Site name&gt;

OT Device: &lt;OT device&gt;

Equipment Model Entity: &lt;Equipment model entity&gt;

Description: &lt;Description&gt;

</td></tr><tr><td>

Change task worknoted

</td><td>

When a work note is added to the change task

</td><td>

-   Work note list
-   Assigned to
-   Assignment group

</td><td>

Subject: &lt;Change task number&gt; work notes added -- &lt;Short description&gt;Body:

Click here to view Change Task: &lt;URL to change task&gt;

Work Notes: &lt;Work notes added to change task&gt;

</td></tr></tbody>
</table>**Parent Topic:**[Using Operational Technology Change Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-change-management/using-operational-technology-change-management.md)

