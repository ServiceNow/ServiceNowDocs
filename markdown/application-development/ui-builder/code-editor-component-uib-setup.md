---
title: Now Code Editor component setup
description: The component enables users to edit snippets of code and markup languages. supports JavaScript, JSON, CSS, XML, and HTML languages.Configure the code editing and debugging capabilities of the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/code-editor-component-uib-setup.html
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

# Now Code Editor component setup

The  component enables users to edit snippets of code and markup languages.  supports JavaScript, JSON, CSS, XML, and HTML languages.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.nce-content-panel"\] Alt text: Code editor content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Now Code Editor component properties

Configure the code editing and debugging capabilities of the  component.

|Field|Property|Description|
|-----|--------|-----------|
|Language|language|Scripting language or markup language of the snippet displayed in the editor.|
|Script type|isClientScript|Server side JavaScript or client side JavaScript. This field applies only when the language is JavaScript.|
|Scope|scope|Application scope of the script. This field applies only when the language is JavaScript.|
|Initial content|content|Initial text loaded in the editor.|
|Disable editing|readOnly|Option to disable editing in the editor.|
|Disable word wrap|disableWordWrap|Option to disable word-wrapping in the editor.|
|Disable full screen|disableFullScreen|Option to disable full screen view of the editor.|
|Hide toolbar|hideToolbar|Option to hide the toolbar in the editor.|
|Hide gutter|hideGutter|Option to hide the gutter section in the editor.|
|Hide minimap|disableMinimap|Option to hide the minimap in the editor.|
|Disable debugging|disableDebugging|Option to disable debugging in the editor.|
|Record type|recordType|Name of the table associated with the script.|
|Script field|scriptField|Script field of the table associated with the script.|
|Sys id|sysId|Sys ID of the record.|
|Autocomplete suggestions|autocompleteSuggestions|Option to show auto-complete suggestions for the script languages in the editor.|
|Editor mode|editorMode|Mode of the editor. The available options are normal and diff \(side by side\).|
|Compare with|originalContent|Content to compare with the initial content in the diff mode.|
|Disable switching between modes|disableToggleDiffView|Option to toggle between the normal and diff mode in the editor.|
|Custom gutter icons|customIcons|Option to enable custom icons in the gutter area of the editor. This field applies only when the language is JSON.|

## Now Code Editor component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  events to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Editor content changed|Action dispatched when the user changes the content in the editor.|
|Editor focus changed|Action dispatched when the user changes focus in the editor.|
|Editor full screen toggled|Action dispatched when the user toggles to full screen.|
|Editor mode changed|Action dispatched when the user changes the editor mode.|

