---
title: Submit an asset reclamation request
description: Use Reclaim Asset catalog item to efficiently reclaim hardware assets when an employee leaves an organization or moves to a different role.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/submit-asset-reclamation-request.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reclaim hardware assets, Asset lifecycle and disposal, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Submit an asset reclamation request

Use Reclaim Asset catalog item to efficiently reclaim hardware assets when an employee leaves an organization or moves to a different role.

## Before you begin

**Important:** Asset reclamation supports hardware and consumable assets. Asset bundles and pallets aren't supported by default and require customization of the reclamation flow and request to handle these asset classes.

Role required: Any employee can submit an asset reclamation request.

## About this task

**Note:** To exclude a lost or stolen asset from the Reclamation form, open the asset record, clear the **Assigned to** field, and select **Save**. The asset no longer appears in the Reclamation form.

## Procedure

1.  Navigate to **All** &gt; **Service Catalog**.

2.  Select Asset Lifecycle.

3.  Select Reclaim Asset from the Items list.

4.  On the Catalog Item to kick off Reclaim Asset workflow form, fill in the fields.

<table id="table_fyt_f2h_3rb"><thead><tr><th>

Fields

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Requested by

</td><td>

The role of the person, such as an HR professional, Manager, or Employee, who submits the asset reclamation.-   If Manager is selected, all the employees reporting to the Manager appear in the **Requested for** field.
-   If Employee is selected, the **Requested for** is set to read-only.


</td></tr><tr><td>

Requested for

</td><td>

Person for who you're submitting the asset reclamation.

</td></tr><tr><td>

Employee separation

</td><td>

Whether the person for who you're submitting the asset reclamation is leaving the organization or moving to a different role.

</td></tr><tr><td>

Asset

</td><td>

Hardware assets assigned to the person for who you're submitting the asset reclamation.

</td></tr><tr><td>

Reclaim method

</td><td>

The method how you want to collect the hardware assets from the departing employee. You can pick up the assets or the employee can either drop off or ship them to the organization.

</td></tr><tr><td>

Legal hold method

</td><td>

If the hardware assets need to be kept on hold because of any legal reasons.

</td></tr><tr><td>

Notes/Special instructions

</td><td>

Any instructions if you want to mention.

</td></tr></tbody>
</table>5.  Select **Submit**.

    An Asset Reclamation Request is created.


**Parent Topic:**[Reclaim hardware assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/manage-asset-reclaim.md)

