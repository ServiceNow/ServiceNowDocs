---
title: Retail Mobile configuration
description: See what ships preconfigured in Retail Mobile, what you can configure, and the limits to plan for.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/retail-industry/rahi-retail-configure-retail-mobile.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Retail mobile application, Explore, Retail]
category: translation-type:source
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Retail Mobile configuration

See what ships preconfigured in Retail Mobile, what you can configure, and the limits to plan for.

Retail Mobile ships with a set of tabs and sections. Use this table to see where you can make changes.

|Area|What it does|Configuration|
|----|------------|-------------|
|Access|Controls who sees the app.|Users need the `sn_retail.associate_fulfiller` or `sn_retail.associate_contributor` role. Store manager roles include these roles.|
|Navigation|Bottom tabs: My store, My work, Notifications, Saved, and Settings.|Ships preconfigured. You can change it in Mobile App Builder.|
|My store|The landing screen, with a Cases summary, such as open critical and all cases, and a Requested by me section with a Browse catalog card.|Ships preconfigured. You can change it in Mobile App Builder.|
|Notifications|Lists notifications in the Retail category.|The events that raise notifications and push delivery come from the parent applications and the platform.|
|Search|Searches across knowledge and cases.|Uses the configured AI Search profile.|
|Project tasks|Shows SPM project tasks inside My store.|When the SPM Retail app is installed, users also need the `sn_bus_loc.location_project_stakeholder` or `sn_bus_loc.location_manager_project_stakeholder` role for their store, in addition to the associate fulfiller or contributor role.|

**Note:** To change the navigation, My store sections, list screens, or buttons, navigate to **All** &gt; **Mobile App Builder**. Changes to the out-of-box records are customizations, so those records are skipped on upgrade. Copy a screen or section and change the copy instead of editing the shipped one.

## Limits to plan for

-   Retail Mobile does not support offline use. It retrieves data each time that a list or tab is opened.
-   Retail Mobile does not use device location.

**Parent Topic:**[Retail mobile application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/rahi-retail-retail-mobile.md)

