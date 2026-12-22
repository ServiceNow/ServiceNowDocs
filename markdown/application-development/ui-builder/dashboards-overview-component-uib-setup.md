---
title: Dashboard Overview component setup
description: enables users to navigate between Next Experience dashboards they own or that are shared with them. Users can see all these dashboards or only those that are bookmarked or certified, or that they created.Configure what information to show on the with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/dashboards-overview-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Dashboard Overview component setup

 enables users to navigate between Next Experience dashboards they own or that are shared with them. Users can see all these dashboards or only those that are bookmarked or certified, or that they created.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.dashboards-overview-content-tree"\] Alt text: Content tree showing one Dashboards Overview component

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Dashboard Overview component properties

Configure what information to show on the  with these properties.

<table id="table_vz4_m3m_mnb"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Title

</td><td>

heading

</td><td>

Sets the name that is shown at the top of the component, above the dashboard cards.Default: Dashboards

</td></tr><tr><td>

Number of dashboard cards

</td><td>

limit

</td><td>

Sets the number of dashboard cards that the dashboard overview displays.Default: 6

</td></tr><tr><td>

Display all dashboards

</td><td>

displayAllDashboards

</td><td>

Replaces the limited number of large dashboard cards with dashboard previews. When true, displays simple cards listing all the available dashboards, along with a filter and a button to create a new dashboard.Default: False

</td></tr><tr><td>

User Info

</td><td>

userInfo

</td><td>

\(Hidden, read-only\) Stores information about which user is logged in. This information determines which dashboards are displayed.Default: @context.session.user

</td></tr></tbody>
</table>## Dashboards Overview component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

<table id="table_wjz_msm_mnb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

'See all' Clicked

</td><td>

Dispatched when you click on See all and replaces the card view with a list of all available dashboards.Event handler: Link to Destination

 Suggested app route: All dashboards

 Sub-navigation route: `current`

</td></tr><tr><td>

Dashboard card clicked

</td><td>

Dispatched when you click on a dashboard card and opens the corresponding dashboard.Event handler: Link to Destination

 Suggested app route: Dashboard

 Destination **sysid**: `@payload.routeSysid`

</td></tr></tbody>
</table>\[Omitted image "image.dashboard-overview-card-event-config"\] Alt text: Link Destination event handler with /dashboard app route and destination Sysid field value @payload.routeSysid

