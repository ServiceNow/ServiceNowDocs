---
title: Search Facets component setup
description: Give users a way to narrow down search results by clicking on the metadata value based on the current search results.Narrow down the search by defining the label and filters of your component with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/search-facets-component-uib-setup.html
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

# Search Facets component setup

Give users a way to narrow down search results by clicking on the metadata value based on the current search results.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.search-facets-content-tree"\] Alt text: Image showing content tree

2.  Select the s component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Search Facets component properties

Narrow down the search by defining the label and filters of your  component with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Facets|facets| response received from data broker|
|Label|label|The text in the label|
|Selected options|selectedOptions|The options that are selected|
|Search context config|searchContextConfigId|sys\_id for the search application from sys\_search\_context\_config table|
|Search term|searchTerm|Term that has been searched|

## Search Facets component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

|Event|Description|
|-----|-----------|
|SN\_SEARCH\_FACETS\#SELECTIONS\_UPDATED|Dispatched when a user selects any of the facet options|

