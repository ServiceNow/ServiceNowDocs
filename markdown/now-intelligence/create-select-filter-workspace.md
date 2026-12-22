---
title: Configure a Single/Multiple select or cascading filter
description: Let users filter a dashboard tab on one or more values from a set of choices, such as incident priority. You can have a single or multiple select filter follow another filter in a cascade.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/now-intelligence/create-select-filter-workspace.html
release: australia
topic_type: task
last_updated: "2026-11-02"
reading_time_minutes: 10
keywords: [single select filter, multiple select filter, cascading filter, filter]
breadcrumb: [Filters, Platform Analytics experience, Platform Analytics]
---

# Configure a Single/Multiple select or cascading filter

Let users filter a dashboard tab on one or more values from a set of choices, such as incident priority. You can have a single or multiple select filter follow another filter in a cascade.

## Before you begin

**Important:** This procedure assumes you’ve created a filter in the Filter designer or added a filter to your dashboard with the Single select or Multiple select filter type. See [Create or add a filter on an inline dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/select-workspace-filter-type.md), [Create a filter in the Filter Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/add-filter-library.md), or [Create a filter group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/create-filter-group.md).

Role required: In the inline dashboard editor: dashboard\_admin, or you must be the dashboard owner or have had editing rights shared with you.

In the Filter Designer \(**Library** &gt; **Filters** &gt; **New**\): analytics\_filter\_admin, admin

## About this task

Filters apply to data visualizations and simple lists. For the filter to apply to a specific data visualization, it must be based on the same table or indicator breakdown as that visualization. For it to apply to a list, it must filter a field in the list.

On a tabbed dashboard, a filter can apply either to the items in a single tab or to the entire dashboard. For the filter to apply to a single tab, add the filter to that tab. For the filter to apply to the entire dashboard, add it above the tabs.

A Single select filter lets users filter items by one value.

\[Omitted image "paw-filter-single-select.gif"\] Alt text: Single select filter, showing one value being selected.

A Multiple select filter lets users select multiple values of a field or breakdown.

\[Omitted image "paw-filter-multi-select.gif"\] Alt text: Multiple select filter, showing several values being selected.

## Procedure

1.  Create a filter as described in [Create or add a filter on an inline dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/select-workspace-filter-type.md) or [Create a filter in the Filter Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/add-filter-library.md).

2.  In **Filter source type**, select a Table, an Indicator breakdown, or a Usage Insights source.

    MetricBase and Workflow Data Fabric tables are available under Tables.

3.  Specify the filter source, depending on source type.

    -   If you selected the Table type, select the table and the field.

        **Note:**

        -   You can select only reference fields, string fields, and fields that have a Choice list. If the table has only non-reference numeric fields, you do not have any fields to select from.
        -   If you select no field, you can filter only data on that table or in reference fields that point to that table. For example, if you select the Company table as your filter source, you can only filter the Company table or reference fields pointing to Company, such as Incident.Caller.Company or Incident.Location.Company.
        -   If you select a MetricBase table, don’t select a field.
        -   If you select a field that is a reference field to another table, the filter source resets to refer to that table with no field selected. The data to filter is set automatically to the reference field that you originally selected. As additional data to filter, you can set only the table in the filter source or other reference fields pointing to that table.

            \[Omitted image "paw-filter-ref-field-source.gif"\] Alt text: Changing the data source to a reference field, which in turn changes the table.

    -   If you selected the Indicator breakdown type, select an indicator breakdown.

        **Important:**

        -   You can only select a breakdown that is used by at least one indicator.
        -   Scripted breakdowns on data visualizations are not supported.
        -   Only two levels of breakdown can be applied to an indicator at the same time. On a dashboard, this could be two filters or one filter and a breakdown specified in the data visualization.
        If you create a multiple select filter, you can select multiple elements of a breakdown. The effect of such a filter on what a data visualization shows depends on whether a breakdown has been specified in that data visualization's **Group by** section. If no breakdown is specified in the visualization configuration, the visualization shows an aggregate score of all selected elements. If a breakdown is specified in the visualization configuration, the visualization shows each element separately. If you then select elements in the filter, only those elements are shown. For more information, see [Viewing multiple breakdown elements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/performance-analytics/view-multiple-breakdown-elements.md).

    -   If you selected a Usage Insights filter, select a UX Analytics property.
4.  If you selected a Table source and a user hierarchy is defined for the table, you have the option of creating a filter on that hierarchy.

    \[Omitted image "filter-hierarchy.png"\] Alt text: Filter source configuration pane showing filter hierarchy fields.

5.  To limit the values that the runtime user can choose to filter by, select **Configure values \(number\)**.

    A list of possible values opens. Clear a value to prevent runtime users from filtering by it.

    \[Omitted image "paw-filter-configure-values.png"\] Alt text: Checklist of possible table values.

    \[Omitted image "paw-filter-restricted-runtime-values.png"\] Alt text: Available values in runtime.

    **Note:** If the filter source is a reference to a table, you don’t have a list of values to configure. Instead, you can build a condition to set the values in the filter. You can also set a related list condition.

6.  Select the default value or values for the filter.

    The dashboard applies these values when a user opens the dashboard.

7.  For multiple select filters, select **Allow reset to default**.

    Single select filters support one default value. Multiple select filters support multiple default values.

8.  Select the data to filter.

    Some data to filter is chosen automatically depending on the filter source. For example, if you select the Category indicator breakdown from the Incident.Category breakdown source, the filter automatically filters the Category field on the Incident table and any indicators with the Category breakdown. You can edit the automatic data selection or add more data to filter.

    **Note:** Your selection of filter source can impact which data you can filter. For more information, see Step [3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/create-select-filter-workspace.md).

9.  Under **Other filters to follow**, if the conditions are met, you can select another filter for the current filter to follow in a hierarchy, creating a cascade.

    **Note:** You can only set **Other filters to follow** when you're configuring filters on a dashboard, not from the filter designer.

    When you set the filter to follow another filter, the choices available in the following filter are limited by the choices made in the followed filter. For more information, see the example [Cascading filters for Manager and Assignment Group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/create-select-filter-workspace.md).

    Conditions:

    -   You can follow a filter only if Pill is the UI element for that filter.
    -   Only Table and Indicator Breakdown filters support cascading filters.
    -   The filter to be followed must filter data on the same table as the filter source of the following filter.
    **Note:**

    -   Some filters have a many-to-many relationship, where values on both filters can match multiple values on the other filter. One such filter can follow another only through a connecting table. Only admins can set up these cascading filters. For more information, see [Set a filter to follow another filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/set-filter-to-follow-filter.md).
    -   Two filters can follow each other, but there are additional requirements. For more information, see [Conditions for two filters to follow each other](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/filters-follow-each-other.md).
10. Select the **Sort direction**.

    If you select **Ascending**, the lowest filtered values are shown first. If you select **Descending**, the highest values are shown first. The user can change this value.

11. To let users clear the values they selected for the filter, enable **Allow user to clear filter**.

12. Set the maximum number of elements that are loaded initially and at each page refresh.

    The default value is 500.

13. Select **Save**.


## Result

The filter is ready to use when you exit editing mode.

## Cascading filters for Manager and Assignment Group

In this example, you want your users to filter incidents by manager or by assignment group. Also, you want to limit the assignment groups that are available in the second filter to those with the manager selected in the first filter.

1.  You create data visualizations of incidents, such as a single score data visualization of the number of incidents on the Incident \[incident\] table.
2.  You create a filter to filter incidents by assignment group manager.

    1.  First, you create a Single select filter labeled Manager.

        \[Omitted image "filter-ex-inc-ass-man-label.png"\] Alt text: New single select filter with Manager label.

    2.  You select the User \[sys\_user\] table as the data source. The Manager field is in that table.

        \[Omitted image "filter-ex-inc-ass-man-source.png"\] Alt text: User table selected as the filter source for the Manager filter.

    3.  You want to apply this filter to a data visualization of Incident table data. Therefore, you edit the **Data to filter** field to point to the Incident table and the dotwalked reference field Assignment group.Manager.

        \[Omitted image "filter-inc-ass-man-data-2-filter-1.png"\] Alt text: The dotwalked field Incident.Assignment Group.Manager selected as data to filter.

    4.  Still under **Data to filter**, you select **Add+** and add the Manager field on the Group \[sys\_user\_group\] table. You will need this field later when you set up a cascading filter.

        \[Omitted image "filter-inc-ass-man-data-2-filter-2.png"\] Alt text: The Manager field on the Group table selected as a second set of data to filter.

    \[Omitted image "filter-ex-inc-ass-man.png"\] Alt text: Completed filter on the User table data source filtering the dot walked incident - assignment group - manager field.

3.  You create a filter to filter incident data by assignment group.

    1.  First, you create a multiple select filter labeled Group.
    2.  Then you select the Assignment Group field of the Incident \[incident\] table as the filter source.
    Because Assignment Group is a reference field that refers to the Group \[sys\_user\_group\] table, the filter source resets automatically to the Group table. The data to filter remains Incident.Assignment Group.

    \[Omitted image "paw-group-filter.png"\] Alt text: Filter with the Group table as filter source that filters the Assignment Group field on the Incident table.

4.  Scroll down the Group filter's configuration panel to **Follow other filters**.

5.  In the **Directly connected filters** section, you select **Follow Manager**.

    \[Omitted image "paw-follow-filter.png"\] Alt text: Other Filters to Follow section of the configuration panel for the Group filter, with a toggle to follow the Manager filter.

    This choice appears because you configured the Manager filter to filter data on the Group table and not only on the Incident table. Remember that to have a cascading filter, the filter that will be followed \(in this case Manager\) must filter data on the same table as the filter that does the following \(in this case Group, on the table sys\_user\_group\).

6.  Save and exit editing mode.

Later, a dashboard viewer selects Beth Anglin in the Manager filter. Then, when selecting assignment groups in the Group filter, only those groups with Beth Anglin as the manager are available.

\[Omitted image "paw-cascading-filters.png"\] Alt text: Dashboard filtered by Beth Anglin as manager, showing only those assignment groups they manage as available to filter by.

## What to do next

If you have the required roles, add the filter to the filter library. You can also reconfigure, delete, or duplicate the filter. For more information, see [Edit a Platform Analytics filter on a dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/edit-filters-configurable-workspaces.md).

**Related topics**  


[Applying filters to Process Mining maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/applying-filters-to-process-optimization-maps.md)

[Edit a Platform Analytics filter on a dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/edit-filters-configurable-workspaces.md)

[Configure a data visualization to follow filters or not](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/configure-dv-follow-filters-or-not.md)

