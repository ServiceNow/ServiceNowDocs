---
title: Install the Chief Financial Officer \(CFO\) Dashboard
description: The Chief Financial Officer \(CFO\) Dashboard provides a real-time view of enterprise financial performance across portfolio health, software investments, procurement efficiency, and risk management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/install-dashboard-cfo.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Chief Financial Officer \(CFO\) Dashboard, Executive dashboard overview, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Install the Chief Financial Officer \(CFO\) Dashboard

The Chief Financial Officer \(CFO\) Dashboard provides a real-time view of enterprise financial performance across portfolio health, software investments, procurement efficiency, and risk management.

## Before you begin

Roles required: sn\_cfo\_dashboard.admin, sn\_cfo\_dashboard.user

Consider duplicating this executive dashboard before customizing it. For more information, see [Duplicate a Platform Analytics dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/duplicate-db.md).

**Note:** The CFO Dashboard application is free from the ServiceNow Store. However, the contents of the dashboard require professional entitlements to the following applications:

-   Performance Analytics - Content Pack - PPM Standard
-   Performance Analytics – Software Asset Management Professional
-   Performance Analytics for Sourcing and Procurement Operations
-   GRC: Advanced Risk

These professional entitlements include a license for Platform Analytics.

These solutions consist of Platform Analytics indicators and associated data collection jobs, used by the metrics on the Chief Financial Officer Dashboard. If you don’t have the prerequisite licenses, the installation proceeds. However, without the required plugins \(found in the application manager\) and applications \(found in the ServiceNow store\) and the underlying data, the dashboard won’t show any relevant metrics. If you have any questions about your licensing and entitlements, consult your account executive.

Plugins:

-   com.snc.pa.pmo\_dashboards
-   sn\_pa\_samp
-   sn\_spend\_pa
-   sn\_risk\_advanced

## Procedure

1.  Log in to `https://store.servicenow.com`.

2.  Search for the CFO Dashboard application.

3.  Select the **Request Install** button to create the app installation request.

    Select **Request** to request the CFO Dashboard application plugin for the specified instance and provide the instance details with your reason for request and validate the instance.

    \[Omitted image "cxo-request-install.png"\] Alt text:

4.  Navigate to **System applications** &gt; **All available applications**.

5.  Search for and install the CFO Dashboard plugin \(sn\_cfodashboard\).

6.  Assign roles to configure and view the CFO Dashboard.

    -   **CFO Dashboard admin**

        Assign the role sn\_cfo\_dashboard.admin to users or groups who require configuration privileges on the dashboard.

        **Note:** Only users with this role can configure the CFO dashboard.

    -   **CFO Dashboard end users**

        Assign the user role sn\_cfo\_dashboard.user to users or groups who must view the dashboard.

    Users must log out and log back in to enable their new roles after the admin assigns them. For more information on user roles, see [Exploring user administration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/exploring-user-administration.md).


## What to do next

-   Navigate to **CFO Dashboard** &gt; **Dashboard** to view the installed dashboard.
-   Use the information in the Tabs, Data Visualizations, and Indicators topics to configure the dashboard.

