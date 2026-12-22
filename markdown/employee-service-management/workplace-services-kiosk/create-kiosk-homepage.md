---
title: Create a kiosk homepage
description: Create a homepage configuration that is displayed when a user opens the kiosk device.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-services-kiosk/create-kiosk-homepage.html
release: brazil
product: Workplace Services Kiosk
classification: workplace-services-kiosk
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Workplace Services Kiosk, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a kiosk homepage

Create a homepage configuration that is displayed when a user opens the kiosk device.

## Before you begin

**Note:**

-   The kiosk device automatically maintains the session before it times out. The session timeout value can be configured in the **glide.ui.session\_timeout** property.
-   The kiosk header contains the session refresh API; ensure that you do not remove or replace the kiosk theme or the kiosk header.

    For information about customizing the kiosk header, see [Customize the kiosk header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-services-kiosk/customize-kiosk-header.md).


Role required: sn\_wsd\_kiosk.admin

## Procedure

1.  Navigate to **All** &gt; **Kiosk management** &gt; **Kiosk homepage**.

2.  On the Kiosk homepages list, select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the kiosk homepage.|
    |Title|Title that is displayed on the kiosk homepage.|
    |Subtitle|Subtitle that is displayed on the kiosk homepage.|
    |Description|Description of the kiosk homepage.|
    |Logo|Logo image that is displayed on the kiosk homepage.|
    |Background image|Background image that is displayed on the kiosk homepage.|

4.  Select **Submit**.


**Parent Topic:**[Configuring Workplace Services Kiosk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-services-kiosk/configure-workplace-services-kiosk.md)

