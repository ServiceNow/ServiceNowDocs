---
title: Set a filter to follow another filter
description: In some cases, values on a pair of filters can refer to multiple values on each other. For one such filter to follow another, it must go through a connecting table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/set-filter-to-follow-filter.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [many-to-many filters, connecting table, filter following, Collection table]
breadcrumb: [Select or cascading filters, Filters, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Set a filter to follow another filter

In some cases, values on a pair of filters can refer to multiple values on each other. For one such filter to follow another, it must go through a connecting table.

## Before you begin

Role required: admin

## About this task

In most cases, a filter follows another filter either in a one-to-one relationship or in a one-to-many relationship. In the latter case, the filter source is a reference field. Anyone who can edit a dashboard can set up one such filter to follow another on that dashboard, in a direct connection. Users with the analytics\_filter\_admin role can also create such filters in the filter library. For more information, see the example in [Configure a Single/Multiple select or cascading filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/create-select-filter-workspace.md).

If the values on each filter can refer to multiple values on the other filter \(a many-to-many relationship\), you have to select a connecting table. This connecting table has a unique record for every possible reference between the two filters. The connecting tables between two tables are defined in the Collection \[sys\_collection\] and Many to Many Definition \[sys\_m2m\] tables. Only administrators can access these tables.

**Note:** Connection tables come predefined for any relevant tables included in the base system or in Platform Analytics Solutions. However, if you want to use a custom table in a many-to-many relationship, you must define that relationship in the Many to Many Definition table. Instructions on doing so are outside the scope of this topic. For more information, see [Create a many-to-many table relationship](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateAManyToManyRelationship.md).

## Procedure

1.  Add at least two single or multiple select filters to the relevant dashboard.

    For more information about adding filters to a dashboard, see [Create or add a filter on an inline dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/select-workspace-filter-type.md).

2.  Put the dashboard in Edit mode.

3.  Open the configuration menu for the filter that you want to follow the other filter.

    If the filter can follow any other filters on the dashboard in a many-to-many relationship, these filters are listed under **Filters with table connection** in the **Other filters to follow** section.

    \[Omitted image "m2m-filter-toggles.png"\] Alt text: Toggles for two filters under Filters with table connection.

4.  Turn following on for the filters that you want this filter to follow.

5.  If no connecting table has been selected for that filter, a dialog opens to select the connecting table.

    The Table icon by the toggle is grayed out when no connecting table has been selected yet.

    \[Omitted image "m2m-filter-conn-table-not-selected.png"\] Alt text: Table symbol showing that the connecting table has not been selected yet.

    After you set the connecting table, you can select the table icon to change it.

    If you have the choice between more than one connecting table, the names of the connecting tables should suggest which one to select. For example, Excluded Users \[sys\_user\_license\_exclude\] filters on users who don’t have a subscription whereas User Subscription \[sys\_user\_has\_license\] filters on users who do.

    \[Omitted image "m2m-filter-select-connecting-table.png"\] Alt text: Selection of two possible connecting tables.

6.  Save the dashboard and exit editing mode.


## Filter users by their manager

In this example, you pick an assignment group and see which incidents are assigned to each member of the group.

1.  Start by creating a dashboard and adding a List of incidents.

    \[Omitted image "list-incidents.png"\] Alt text: Unfiltered list of incidents.

2.  Add a single select filter on the Group \[sys\_user\_group\] table, with no fields specified.\[Omitted image "group-filter-config.png"\] Alt text: Configuration panel of filter on the Group table, of Group records.
3.  Add another single select filter, of data on the User \[sys\_user\] table with no fields specified.
4.  On this filter, add under Data to filter the "Assigned to" field on the Incident \[incident\] table.

    \[Omitted image "incident-ass-to-filter.png"\] Alt text: Filter on User data with the Incident table Assigned to field as a second target.

5.  Scroll down the Configuration panel to the Follow other filters section.
6.  Under Filters with table connections, toggle on **Follow Group** and select the Group Member \[sys\_user\_grmember\] connecting table.\[Omitted image "grmember-connecting-table.png"\] Alt text: Group Member connecting table in the Follow other filters section.
7.  Save the dashboard and exit editing mode.

Now, when you select a group and then select a member of that group, you filter the incidents by that member.

\[Omitted image "m2m-filter-in-use.gif"\] Alt text: The example filter being used to filter incidents.

