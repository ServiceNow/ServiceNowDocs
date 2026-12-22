---
title: Homepage deprecation
description: Support for homepage functionality has been phased out. It is not possible to create or edit homepages at all when Next Experience is enabled.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/performance-analytics/homepage-deprecation-help-tool.html
release: brazil
product: Performance Analytics
classification: performance-analytics
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Administering Core UI dashboards, Responsive dashboards in the Core UI, Reporting, dashboards, and Performance Analytics in the Core UI, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Homepage deprecation

Support for homepage functionality has been phased out. It is not possible to create or edit homepages at all when Next Experience is enabled.

**Note:** This topic refers to Core UI dashboards. If you are looking for information about the newer Platform Analytics dashboards, see [Dashboards in Platform Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/analytics-center-dashboards.md).

On upgrade to Zurich, active homepages are converted to Core UI responsive dashboards, with these exceptions:

-   Homepages that do not have an **Active** field are not converted.
-   Personal homepages that are owned by inactive users are automatically deprecated.
-   Homepages that do not have a Read role are automatically deprecated.

Use the Homepage deprecation help tool to find all of your unconverted homepages in one place and convert them to dashboards, retire them, and restore retired homepages as dashboards.

The Homepage deprecation help tool enables system and dashboard administrators to retire homepages or convert homepages to responsive dashboards using workflows. You can track migration status and assign tasks to users and groups. Retiring personal homepages includes a request sent to the owner for approval. The Homepage deprecation help tool is a store app for users with the admin and dashboard\_admin roles. To use this application, see [Install the Homepage deprecation help tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/performance-analytics/install-hp-dep-app.md).

To find the dashboard versions of converted homepages, navigate to **All** &gt; **Platform Analytics** &gt; **Library** &gt; **Dashboards**.

To access the Homepage deprecation dashboard, navigate to **All** &gt; **Homepage deprecation help tool** &gt; **Overview**.

