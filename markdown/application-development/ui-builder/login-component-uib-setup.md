---
title: Login component setup
description: The component authenticates users for your application.You can configure the component by adding text, a destination URL, and a logo.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/login-component-uib-setup.html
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

# Login component setup

The  component authenticates users for your application.

## Before you begin

Role required: ui\_builder\_admin

## Procedure

1.  Define a label for your  component that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.login-config-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  component label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Login component properties

You can configure the  component by adding text, a destination URL, and a logo.

|Field|Property|Description|
|-----|--------|-----------|
|Logo|logoUrl|Reference to the company logo image. You can enter a URL or you can enter the name of the image \[db\_image\] record in your instance.|
|Heading|heading|Text that appears at the top of the login component.|
|Label for SSO|ssoLabel|A label to specify an SSO login.|
|Destination url|destinationUrl|For multi-SSO, this the target page users are taken to after they log into the instance.|

## Login component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the Recommended Actions component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  events to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|User Triggered Action|User triggers an action. For example, the event dispatches when the user clicks **Forgot password**.|
|Login Successful|User enters valid login credentials.|
|Login Failed|User enters invalid login credentials.|

