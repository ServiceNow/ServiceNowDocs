---
title: Setting ad-hoc locations in work orders and work order tasks
description: The Field Service with Service Locations feature adds options to provide an ad-hoc location when creating a work order or work order task on ServiceNow AI Platform, Agent Workspace, or Customer Service Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/work-order-management/service-locations-work-orders.html
release: australia
product: Work Order Management
classification: work-order-management
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Assign ad-hoc Service Locations, Prepare work orders, Use, Field Service Management]
---

# Setting ad-hoc locations in work orders and work order tasks

The Field Service with Service Locations feature adds options to provide an ad-hoc location when creating a work order or work order task on ServiceNow AI Platform, Agent Workspace, or Customer Service Portal.

If you don’t want to use the auto-populated location in the **Location** field when creating a work order or work order task, you can add an ad-hoc location. The default validation option for service locations determines whether you can use the Google map \(Using map\) or enter the address manually \(Without map or No validation\). For more information, see [Set the default validation option for service locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/set-default-validation-option-for-service-locations.md).

<table id="table_hnd_rbq_gqb"><thead><tr><th>

Method

</th><th>

Action

</th></tr></thead><tbody><tr><td>

Google map

</td><td>

The address information is entered in the text field or by dragging and dropping the marker. The fields auto-populate based on the address entered in the search field on a map.

 The Google Maps API key or client ID must be set to use the Google Maps API for Business. For more information, see [Set up Google Maps API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-user-interface/set-up-google-maps-api.md).

</td></tr><tr><td>

Without Google map

</td><td>

The address information is entered in the required fields. The **Latitude** and **Longitude** fields are grayed out and can’t be edited when the default validation option has been set to Without map.

 **Note:** If the default service location validation option has been set to Without map, the address is validated using the global.ServiceLocationAddressValidationExtPoint . If the option has been set to No validation, the address won’t be validated.

</td></tr></tbody>
</table>**Related topics**  


[Assign ad-hoc Service Locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/field-service-with-service-locations.md)

[Configuring Field Service with Service Locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/workforce-optimization-for-field-service/Configuring-service-location.md)

[Field Service with Service Locations Support components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/service-locations-components.md)

[Configuring work orders](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-work-orders.md)

[Configuring work order tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-work-order-task.md)

