---
title: Configure default map location for safety incidents and observations
description: Configure the property that enables users to add default coordinates when the map location isn’t enabled on their device.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-incident-management/configure-hs-property-default-map-location.html
release: brazil
product: Health and Safety Incident Management
classification: health-and-safety-incident-management
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 1
breadcrumb: [Configure, Health and Safety Incident Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure default map location for safety incidents and observations

Configure the property that enables users to add default coordinates when the map location isn’t enabled on their device.

## Before you begin

Role required: sn\_ohs\_im.admin

## About this task

This property is required to set a default coordinate for the map when using the map location feature to report an incident or an observation.

The map component is enabled and the **Use map location** option appears on the safety incident and observation forms only when all these conditions are met:

-   The Geo Map component \[sn\_geo\_map\] application is installed on your instance. For more information, see [Additional features in Health and Safety](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/install-hs-incident-mgmt.md).
-   A Google Maps API key is configured on your instance. For a known issue related to the map API key, see the [KB article KB3156282](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3156282) in the Now Support Knowledge Base.
-   The safety incident playbook is enabled for it to be available on incidents.

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety administration** &gt; **Properties**.

2.  In the **Default map location fields**, enter the latitude and longitude.

3.  Select **Save**.


## Result

The latitude and longitude are saved as the default coordinates that loads while completing the Health and Safety incidents or observation form.

**Parent Topic:**[Setting up Health and Safety Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-incident-management/setting-up-hs-incident-mgmt.md)

