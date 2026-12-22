---
title: Install ITSM Success Dashboard indicators
description: You can install the ITSM Success Dashboard indicators application \(sn\_sd\_itsm\) if you have the admin role. The application installs related ServiceNow Store applications and plugins if they are not already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/itsm-success-dashboard-indicators/install-success-dashboard.html
release: brazil
product: ITSM Success Dashboard Indicators
classification: itsm-success-dashboard-indicators
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, ITSM Success Dashboard indicators, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Install ITSM Success Dashboard indicators

You can install the ITSM Success Dashboard indicators application \(sn\_sd\_itsm\) if you have the admin role. The application installs related ServiceNow® Store applications and plugins if they are not already installed.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).
-   Install the following plugins before installing the ITSM Success Dashboard application from the store
    -   Performance Analytics
    -   Performance Analytics Premium
    -   Self-service analytics

If you can't find sn\_sd\_itsm in the ServiceNow Store, confirm that your instance is entitled to the application. For entitlement requests, contact your ServiceNow account representative.

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the ITSM Success Dashboard indicators application \(sn\_sd\_itsm\) using the filter criteria and search bar.

    You can search for the application by its name or ID. If you cannot find the application, you might have to request it from the ServiceNow Store.

    **Note:** The ITSM Success Dashboard indicators \(sn\_sd\_itsm\) depends on the Success Dashboard application \(sn\_sd\). If sn\_sd is not already installed, the installation of sn\_sd\_itsm installs it for you. You don't need to download sn\_sd separately.

    In the list next to the **Install** button, the versions that are available to you are displayed.

3.  Select a version from the list and select **Install**.

    In the Review Installation Details dialog box, any dependencies installed with your application are listed.

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  Select **Install**.


**Parent Topic:**[Configuring ITSM Success Dashboard indicators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/itsm-success-dashboard-indicators/configure-success-dashboards.md)

