---
title: Search Results component setup
description: The component enables users to browse through search results that match their search term.Configure the data and metadata.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/search-results-component-uib-setup.html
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

# Search Results component setup

The  component enables users to browse through search results that match their search term.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.search-results-config-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Search Results component properties

Configure the  data and metadata.

|Field|Property|Description|
|-----|--------|-----------|
|Is component loading|isLoading|Option to show the loading state of the search results component.|
|Search result metadata|searchResultMetadata|Metadata for the search results component.|
|Genius results|geniusResults|Data source from which to pull search results.|
|Search results|searchResults|Data source from which to pull search results.|
|Search context config|searchContextConfigId|Name of the search context configuration record to reference.|

## Search Results component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

|Event|Description|
|-----|-----------|
|PAGINATION\_BUTTON\_CLICKED|User selects to view next or previous page of search results.|
|SEARCH\_EXECUTED|After the component displays results for the correct spelling of search term, the user clicks the **Show results for...** link.|
|DECLARATIVE\_ACTION|User clicks on a declarative action control or search result card.|

