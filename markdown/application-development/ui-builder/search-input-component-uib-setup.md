---
title: Search Input component setup
description: The component gives users the ability to search your portal or workspace.Configure the search settings for the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/search-input-component-uib-setup.html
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

# Search Input component setup

The  component gives users the ability to search your portal or workspace.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.search-input-config-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the search input component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Search Input component properties

Configure the search settings for the  component.

|Field|Property|Description|
|-----|--------|-----------|
|Search term|searchTerm|Text that displays in the  before a user enters their own search term. A user has to delete this text before entering their own text.|
|Search context config|searchContextConfigId|Search application configuration to use for this component. Select a record from the Search Application Configuration \[sys\_search\_context\_config\] table. For more information on search application configurations, see [Search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/defining-search-app-cfgs-ais.md).|
|Placeholder|placeholder|Text that displays in the  before a user enters their own search term. This text disappears when a user starts entering their own text.|
|Disable auto-complete|disableAutocomplete|Option to disable auto-complete.|

## Search Input component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

|Event|Description|
|-----|-----------|
|SEARCH\_EXECUTED|User searches for a term pressing or clicking on the search icon.|
|NAVIGATION\_EXECUTED|User clicks on a content item in the search suggestions.|

