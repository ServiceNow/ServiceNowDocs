---
title: Edit a data visualization in an inline dashboard
description: You can create and edit a data visualization from within the inline dashboard editor. Not all the options are the same as in the Visualization Designer. You can move between the inline editor and the Visualization Designer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/editing-dv-in-line-db.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [inline dashboard visualization editing, visualization editing, inline editor]
breadcrumb: [Share, edit, or delete, Data visualizations, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Edit a data visualization in an inline dashboard

You can create and edit a data visualization from within the inline dashboard editor. Not all the options are the same as in the Visualization Designer. You can move between the inline editor and the Visualization Designer.

You can add a data visualization to a dashboard through the **Add new element** menu, as described in [Edit in-line Platform Analytics dashboard elements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/edit-db-elements-in-ac.md). You can edit a visualization in the dashboard by putting the dashboard in edit mode and selecting the visualization. However, some of the behavior may differ:

-   If the visualization is in the library and you own it, you need the itil, report\_user, or viz\_creator role to edit it. When you save your edit, you can save the visualization in the library, which affects all dashboards that show the visualization. Alternatively, you can save a local copy only for the dashboard.
-   If you don't have edit rights to a visualization on a dashboard that you can view, you can still edit the visualization to explore the data. You cannot, however, save those changes to the visualization or to the dashboard.
-   If the visualization is in the library and you don't own it, you need the viz\_admin or admin role to save edits to it, or the owner needs to share it with you with edit rights. When you save your edit, you can save the visualization in the library, which affects all dashboards that show the visualization. Alternatively, you can save a local copy.

    You cannot save changes to data visualizations in the library if you don't have edit rights or you don't have the viz\_admin or admin role.

-   If the visualization is in the library and you don't have the necessary roles to edit it, you can "unlink" the visualization by creating a local copy. You can then edit the local copy. For more information, see [Edit a copy of a shared dashboard element](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/editing-local-copy-saved-dv.md).
-   Some options may differ between the inline editor and the Visualization Designer. For example, in the chart interactions, you configure a data visualization to drill down to another visualization only in the Visualization Designer.

**Important:** You cannot place Core UI reports or Performance Analytics widgets on a Platform Analytics dashboard. Add data visualizations instead.

The **Actions** menu on the visualization itself provides options for changing the editor. You can also select to **Resize**, **Configure**, **Duplicate**, or **Delete** the visualization from the dashboard. If you have the viz\_admin role or higher, you can also view the visualization's PAR Dashboard Widget \[par\_dashboard\_widget\] record.

\[Omitted image "dv-on-db-more-actions.png"\] Alt text: The More Actions menu on a saved data visualization in the dashboard editor.

**Note:** If you save a Platform Analytics dashboard with Usage Insights data, a single click on that dashboard automatically redirects you to the corresponding UXA dashboard. This provides a quick and efficient way to drill down and explore specific user behavior from your Usage Insights data.

## Other topics

-   **[Add a dashboard data visualization to the library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/add-db-data-viz-to-library.md)**  
To make a data visualization on a dashboard reusable, or to be able to edit it in the Visualization Designer, add it to the data visualization library.
-   **[Open a visualization in the Visualization Designer from a dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/open-dv-on-db-in-vd.md)**  
From the dashboard editor, open a data visualization in the Visualization Designer. You have a different set of options.

**Parent Topic:**[Common data visualization tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/common-dv-tasks.md)

