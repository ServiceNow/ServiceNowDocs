---
title: Workspace Global Search Tab component setup
description: The component displays global search results.Configure the display of the results.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/global-search-tab-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Workspace Global Search Tab component setup

The  component displays global search results.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.global-search-tab-config-content-tree"\] Alt text: Workspace global search tab component in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Workspace Global Search Tab component properties

Configure the display of the  results.

|Field|Property|Description|
|-----|--------|-----------|
|Search term|term|Searched term.|
|Global search view config|globalSearchViewConfigId|Reference to a record in the workspace global search configuration \[sys\_aw\_global\_search\_config\] table.|
|Global search data config|globalSearchDataConfigId|Reference to a record in the search application \[sys\_search\_context\_config\] table.|
|Hide search results count|hideSearchResultsCount|Select to hide the total results count. Defaults to false.|

## Workspace Global Search Tab component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Record clicked|Dispatched when a user clicks a search result record.|
|Search succeeded|Dispatched when the search is completed.|

