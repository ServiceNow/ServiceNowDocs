---
title: MFA validate component setup
description: The component enables a user to log into their instance with credentials and a generated passcode supplied by an multifactor authentication \(MFA\) authentication app, like Okta Verify or Google Authenticator.Configure the heading for the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/mfa-validate-component-uib-setup.html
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

# MFA validate component setup

The  component enables a user to log into their instance with credentials and a generated passcode supplied by an multifactor authentication \(MFA\) authentication app, like Okta Verify or Google Authenticator.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.mfa-setup-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## MFA validate component properties

Configure the heading for the  component.

|Field|Property|Description|
|-----|--------|-----------|
|Heading|heading|Text to introduce the component.|

## MFA validate component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  events to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Device paired successfully|The device has been properly configured to accept an MFA passcode before logging into the instance.|
|Validation failed|The MFA authenticator app did not accept the verification code sent to pair the device.|
|Device unpaired|The device has not been properly configured to accept an MFA passcode before logging into the instance.|
|MFA disabled|The instance does not have multifactor authentication enabled.|
|Forget all browsers|Set your instance to prompt MFA when a user logs in from a new device or browser.|

