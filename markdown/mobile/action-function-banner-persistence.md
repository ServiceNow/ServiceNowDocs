---
title: Define banner display persistence
description: Define if a message or banner displayed on a mobile device requires the user to acknowledge the receipt of the message.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/action-function-banner-persistence.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Action functions, Mobile functions, Mobile app components, Building mobile apps, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Define banner display persistence

Define if a message or banner displayed on a mobile device requires the user to acknowledge the receipt of the message.

## Before you begin

Role required: admin

## About this task

Configure specific messages to remain on a screen until the user actively dismisses the message. By default, messages fade after a few seconds.

When a function button has multiple messages associated to it, then all associated messages are consolidated into a single message. If one of these messages contains a persistence attribute, then the single consolidated message adopts the persistence behavior.

Only one banner message is displayed at a time. Newer banner messages replace existing banner messages. This replacement occurs even if the original existing banner contains persistent attributes.

|Banner display for iOS|Banner display for Android|Banner variants according to message|
|----------------------|--------------------------|------------------------------------|
|\[Omitted image "toast-alert-ios.png"\] Alt text: iOS interface with green positive banner|\[Omitted image "toast-alert-android.png"\] Alt text: Android interface with red negative error|\[Omitted image "toast-alert-variants.png"\] Alt text: Variants listed showing different colors and messages for banner|

## Procedure

1.  Navigate to **All** &gt; **System Mobile** &gt; **Mobile App Builder**.

    The Mobile App Builder opens in a new browser tab and displays the application scope selection screen.

2.  Search for the application scope you are working in and then select the name of the application scope.

    The Mobile App Builder categories home screen displays.

3.  Select **Functions** from the menu.

4.  Select a function where you want to add the persistence banner behavior.

5.  In the Function record, make sure **Action item** is selected for the **Type** field.

6.  Scroll down to the **Messages** section, and enter text in the **Success Message** field.

7.  Scroll down to the **Button attributes** section and select an existing button attribute record or select **New** to add one.

8.  In the Button Attribute record, complete the following fields as needed to add the persistent behavior attribute.

    |Field|Description|
    |-----|-----------|
    |Button|Name of the button record. This information is automatically populated from the function record.|
    |Name|The button attribute. Select **alerts\_require\_dismissal**.|
    |Value|Whether the attribute is turned on. Enter `true` to turn on the attribute. By default, the Value is set to true.|

9.  Select **Save**.


## Result

A banner remains on the screen until the user actively dismisses it.

