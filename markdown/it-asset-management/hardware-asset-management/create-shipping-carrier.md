---
title: Create a shipping carrier record
description: Create a shipping carrier record used to associate the carrier with an integration profile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/create-shipping-carrier.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure shipment tracking, Integrations and advanced configuration, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a shipping carrier record

Create a shipping carrier record used to associate the carrier with an integration profile.

## Before you begin

Role required: inventory\_admin

## Procedure

1.  Navigate to **All** &gt; **Hardware Asset Workspace** &gt; **Asset operations**.

2.  From the **Shipment** list, select **Shipping carriers**.

3.  Select **New**.

4.  Provide the contact details of the carrier.

5.  On the form, fill in the remaining fields.

<table id="table_y5c_5d5_kxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the shipping carrier. This field is required.

</td></tr><tr><td>

Company

</td><td>

Core company of the shipping carrier.

</td></tr><tr><td>

Integration profile

</td><td>

Profile for integrating with the third-party carrier's application.For more details, see [View the carrier integration profile details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/view-integration-profiles.md).

</td></tr><tr><td>

Status

</td><td>

Status of the carrier. This field is set to **Active** by default.

</td></tr><tr><td>

Max wait days

</td><td>

Maximum days that the carrier takes to deliver a shipment.By default, this field is set to 90. You can change this value.

**Note:** This field isn’t shown on the form by default. You can choose to display this field on the form.

A shipment record that is not updated by the carrier after the integration profile job has run for the specified maximum wait days is marked as stale shipment by The ITAM: Process integration profiles and stale shipment job.

</td></tr><tr><td>

Notes

</td><td>

Additional information about the carrier.

</td></tr></tbody>
</table>6.  Select **Save**.


## Result

The shipping carrier record is created and added to the Shipping carriers list.

**Parent Topic:**[Integration framework configuration for shipment tracking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/configure-int-frame-shipment.md)

