---
title: Audio Player component setup
description: The component to embed sound content into a web page document.Configure the audio file location and player behavior such as looping with these properties.Enable the user to mute, autoplay, or loop audio on the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/audio-player-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Audio Player component setup

The  component to embed sound content into a web page document.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.audio-player-content-tree"\] Alt text: in content tree.

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Audio Player component properties

Configure the audio file location and player behavior such as looping with these properties.

<table id="table_hqk_1hf_yrb"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Audio file URLs

</td><td>

sources

</td><td>

A JSON array of URLs for audio content. The browser chooses the first source that it supports. The URLs can be a full URL, a file on the instance, or embedded data.Examples:

-   Full URL: `["https://file-examples-com.github.io/uploads/2017/11/file_example_MP3_700KB.mp3"]`
-   From instance: `[\"connect_alert.mp3\"]`
-   Embedded data: `["data:audio/mp3;base64,//....<data hash>...]`

</td></tr><tr><td>

Muted

</td><td>

muted

</td><td>

When true, audio is silent. To give the user the choice of muting the audio, set the value in a client state parameter. See "Set up UI controls for mute, autoplay, and loop."Default: false

</td></tr><tr><td>

Autoplay

</td><td>

autoplay

</td><td>

When true, plays the audio content automatically when it loads. To give the user the choice of autoplaying the audio, set the value in a client state parameter. See "Set up UI controls for mute, autoplay, and loop."**Note:** The audio player does not begin to autoplay until a user interacts with it.

 Default: false

</td></tr><tr><td>

Loop

</td><td>

loop

</td><td>

When true, the audio content automatically repeats when it reaches the end. To give the user the choice of looping the audio, set the value in a client state parameter. See "Set up UI controls for mute, autoplay, and loop."Default: false

</td></tr></tbody>
</table>## Set up UI controls for mute, autoplay, and loop

Enable the user to mute, autoplay, or loop audio on the  component.

### Before you begin

You configure a  component as part of this procedure. Consider opening the reference for that component in another browser tab.

Role required: ui\_builder\_admin

### Procedure

1.  In the UI Builder, open the page that contains the Audio Player component.

2.  On that page, set the Muted, Autoplay, and Loop client state parameters.

    \[Omitted image "image.audio-player-client-state-parms"\] Alt text: The Muted, Autoplay, and Loop client state parameters.

3.  Bind the client state parameters to the Mute, Autoplay, and Loop properties of the  component.

    \[Omitted image "image.audio-player-data-bindings"\] Alt text: Data bindings for the Muted, Autoplay, and Loop properties.

    For more information, see [Create and bind a client state parameter to a component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/state-parameters.md).

4.  Add a  component to the page.

5.  In the **check box items** property of the Checklist, add an item for each of the  properties.

    The following JSON defines a check box for the Mute and Loop properties, but not Autoplay.

    ```
    [{"order":0,"checked":false,"itemId":"Muted","label":"Muted","link":{"text":"","url":""}},
    {"order":2,"checked":false,"itemId":"Loop","label":"Loop","link":{"text":"","url":""}}]
    ```

6.  Write a client script to serve as the event handler.

    ```
    /**
    * @param {params} params
    * @param {api} params.api
    * @param {any} params.event
    * @param {any} params.imports
    * @param {ApiHelpers} params.helpers
    */
    function handler({api, event, helpers, imports}) {
        const {checked, itemId} = event.payload;
        api.setState(itemId, checked);  
    }
    ```

    For more information, see [Define and bind client scripts to components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/define-client-scripts.md).

7.  Select the client script as the NOW\_CHECKLIST\#ITEM\_CLICKED event handler.

    \[Omitted image "image.audio-player-checklist-event-handler"\] Alt text: The ITEM\_CLICKED event on a component showing a client script selected.


###  in runtime

The following Next Experience runtime page shows an  component. The component opens a file at a full URL. There is a  component under the . A user can use the  component to mute or loop the audio.

\[Omitted image "image.audio-player-with-buttons"\] Alt text: in runtime.

**Note:** The  does not begin to autoplay until a user interacts with it.

## Audio Player component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

The  events are only meant to notify that an event has happened. They do not have payloads.

### Event descriptions

|Event|Description|
|-----|-----------|
|Audio has started|Dispatched when playback or streaming has started because of autoplay. Toggles off the pause.|
|Audio has paused|Dispatched when playback or streaming has paused.|
|Audio has ended|Dispatched when playback or streaming has ended.|

