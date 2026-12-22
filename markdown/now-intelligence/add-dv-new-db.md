---
title: Add a visualization to a dashboard from the Visualization Designer
description: Add a visualization from the Visualization Designer to a new dashboard or to an existing dashboard.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/add-dv-new-db.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [visualization dashboard addition, dashboard visualizations]
breadcrumb: [Share, edit, or delete, Data visualizations, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Add a visualization to a dashboard from the Visualization Designer

Add a visualization from the Visualization Designer to a new dashboard or to an existing dashboard.

## Before you begin

Role required: You must have a role that allows access to the data in the visualization. You must own the visualization, or it must be shared with you. You must have the right to edit the dashboard in which you want to add the visualization.

## Procedure

1.  Navigate to **All** &gt; **Platform Analytics** &gt; **Library** &gt; **Data Visualizations**.

2.  Create a data visualization, or open a data visualization that you want to add to a dashboard.

3.  Expand **Add to Dashboard** and choose from the following options.

    \[Omitted image "dv-add-viz-to-db.png"\] Alt text: The Add to Dashboard menu on a data visualization.

<table id="choicetable_u1x_qwv_c1c"><thead><tr><th align="left" id="d71389e108">

Option

</th><th align="left" id="d71389e111">

Result

</th></tr></thead><tbody><tr><td id="d71389e117">

**Add to new dashboard**

</td><td>

A new, untitled dashboard opens in the inline dashboard editor. The data visualization is already on this dashboard. Complete the dashboard, adding any more desired elements and naming it. For more information, see [Create a Platform Analytics dashboard with the inline editor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/create-db-in-ac.md).

</td></tr><tr><td id="d71389e136">

**Add to existing dashboard**

</td><td>

The Select dashboard dialog box opens. To open a list of dashboards in which you can add the data visualization, click or begin entering in the **Select dashboard** field. Only dashboards that you can edit are available. Technical dashboards are not available.When you have made your choice, select **Add to dashboard**. The dashboard opens in the inline editor for further editing. The visualization is the last element in the dashboard.

**Tip:** If you don't see your data visualization, refresh the browser page.

</td></tr></tbody>
</table>
## Adding a visualization to an existing dashboard

You have just completed creating the data visualization Open incidents - Priority. You want to add it to the dashboard Incidents Overview, which you have the right to edit.

1.  First, you save your last changes to the visualization.

    \[Omitted image "dv-to-db-ex-save.png"\] Alt text: Header of visualization showing Save button.

2.  After you save, the **Add to dashboard** options are available.

    \[Omitted image "dv-add-viz-to-db.png"\] Alt text: The Add to Dashboard menu on a data visualization.

3.  Because you already have a dashboard in mind, you select **Add to existing dashboard**. A dialog box opens.

    \[Omitted image "dv-to-db-ex-select-db.png"\] Alt text: The Select dashboard dialog box.

4.  You enter `Inc` into the **Select dashboard** field, and you see the Incidents Overview dashboard listed.

    \[Omitted image "dv-to-db-ex-typeahead.png"\] Alt text: Typeahead in the Select dashboard field revealing the Incident Overview dashboard.

5.  You select the Incidents Overview dashboard and then select **Add to dashboard.**
6.  The Incidents Overview dashboard opens in the inline editor. After you refresh the browser page, you see the Open Incidents - Priority data visualization added to the end.

    \[Omitted image "dv-to-db-ex-final.png"\] Alt text: Dashboard showing the added Open incidents - Priority data visualization with its configuration panel open.


**Parent Topic:**[Common data visualization tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/common-dv-tasks.md)

