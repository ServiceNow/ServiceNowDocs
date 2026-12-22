---
title: Data visualization tables
description: The following tables relate to Platform Analytics data visualizations and can be accessed through scripts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/par-dv-tables.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [data visualization tables, scripts, tables]
breadcrumb: [Reference, Data visualizations, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Data visualization tables

The following tables relate to Platform Analytics data visualizations and can be accessed through scripts.

|Table|Description|
|-----|-----------|
|analytics\_visualization|Parent table for all sys\_report\* and par\_visualization\* tables. This table holds all fields common to both Platform Analytics data visualizations and Core UI reports.|
|par\_component|Contains all data visualizations in the visualization library and all filters in the filter library. Extends sys\_metadata.|
|par\_component\_permission|Contains the role, group, and user permissions for all data visualizations and filters in their respective libraries.|
|par\_export|Lists all scheduled dashboard and data visualization exports. Extends sys\_metadata.|
|par\_export\_job|Stores details of every attempt to export a dashboard or data visualization.|
|par\_export\_visualization|Stores the export details of all scheduled data visualization exports. Extends par\_export.|
|par\_metadata|Stores the metadata for each data visualization type.|
|par\_notification|Lists email notification definitions of scheduled dashboard and data visualization exports. Extends sys\_metadata.|
|par\_notification\_email|Stores metadata of scheduled dashboard and data visualization export emails, including subject and message. Extends par\_notification.|
|par\_notification\_email\_recipients|Stores groups and users who receive a notification email with a scheduled dashboard and data visualization export. Contains the non-metadata information for the emails.|
|par\_visualization|Contains all data visualizations in the visualization library. Extends par\_component.|
|par\_visualization\_permission|Contains the role, group, and user permissions for all data visualizations in the visualization library. Extends par\_component\_permission.|
|report\_stats|Contains usage information for migrated reports and data visualizations including run times, most recent view time, and the number of recent executions.|

**Parent Topic:**[Data visualization reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/data-visualization-reference.md)

