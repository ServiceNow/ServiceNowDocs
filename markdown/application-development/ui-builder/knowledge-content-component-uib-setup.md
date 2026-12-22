---
title: Knowledge Content component setup
description: Use the component to handle knowledge templates and knowledge blocks.Configure the content and layout of your component.The component has no configurable events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/knowledge-content-component-uib-setup.html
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

# Knowledge Content component setup

Use the  component to handle knowledge templates and knowledge blocks.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see . For instructions on using the content tree, see [UI Builder tutorial](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-tutorial.md).

    \[Omitted image "image.knowledge-content-content-tree"\] Alt text: Knowledge Content component in content tree.

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Knowledge Content component properties

Configure the content and layout of your  component.

|Field|Property|Description|
|-----|--------|-----------|
|Article details|articleDetails|Information about the article record, such as the short description and version.|
|Hide article header|hideArticleHeader|Option to hide the article header.|
|Secondary fields|secondaryFields|Secondary fields to include in the article header.|
|Hide category information|hideKbCategoryInfo|Option to hide the category breadcrumb in the article header.|
|Hide number link|hideNumberLink|Option to hide the article number link in the header. This option is automatically selected.|
|Hide author information|hideAuthorInfo|Option to hide author information in the footer.|
|Hide article actions|hideActions|Option to hide article actions in the article header.|
|Hide block information|hideBlocksInformation|Option to hide knowledge block information. This option is applicable only when the Knowledge Blocks \(com.snc.knowledge\_blocks\) plugin is active. This option is automatically selected.|
|Block information|blocksInformation|Knowledge block information. This field is applicable only when the Knowledge Blocks \(com.snc.knowledge\_blocks\) plugin is active.|

## Knowledge Content component events

The  component has no configurable events.

