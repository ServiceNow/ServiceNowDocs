---
title: Enable the CMN location property
description: To synchronize CMN Location types with Indoor Mapping, enable the system property sn\_map\_core.cmn\_location\_sync\_enabled.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/indoor-mapping/enable-cmn-sys-property.html
release: brazil
product: Indoor Mapping
classification: indoor-mapping
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Synchronize Indoor Mapping with CMN Locations, Manage map objects and data, Indoor Mapping, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable the CMN location property

To synchronize CMN Location types with Indoor Mapping, enable the system property **sn\_map\_core.cmn\_location\_sync\_enabled**.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **sys\_properties.list**.

2.  In the System Properties page, search for **cmn** in the **Name** column.

3.  Select to open the **sn\_map\_core.cmn\_location\_sync\_enabled** property.

    \[Omitted image "wsd-cmn-location-system-properties.png"\] Alt text: CMN location synchronization enabled property

    Default value of this property is **true**.

    **Note:** If Workplace Service Delivery is installed in your system, this property should be set to **false**. You can enable this property \(if it is set to false and if Workplace Service Delivery is not installed \) to synchronize CMN locations and location types with Indoor Mapping map data.


**Parent Topic:**[Synchronize Indoor Mapping with CMN Locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/indoor-mapping/sync-cmn-location.md)

**Previous topic:**[Synchronize Indoor Mapping with CMN Locations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/indoor-mapping/sync-cmn-location.md)

**Next topic:**[Add CMN locations and map it to Indoor Mapping Place types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/indoor-mapping/enable-cmn-location-types.md)

