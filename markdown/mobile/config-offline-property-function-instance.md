---
title: Configure offline mode properties for function instances
description: Determine if the function instance available to users in online mode is also available in offline mode. This option gives you more control over how users manage their offline tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/config-offline-property-function-instance.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Supported functions, Align apps, screens, and functions, Offline mode setup options, Offline mode, Before implementation, Configuration detail, Configuring the Mobile Platform, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure offline mode properties for function instances

Determine if the function instance available to users in online mode is also available in offline mode. This option gives you more control over how users manage their offline tasks.

## Before you begin

Role required: mobile-admin, admin

## About this task

Function instances define the location of the function within the screen. For example: the footer area, top menu, or on a specific field. Define whether a function instance is available in offline mode. By default, all button instances are available offline, but you can disable specific ones if needed.

## Procedure

1.  Navigate to **All** &gt; **System Mobile** &gt; **Mobile App Builder**.

    The Mobile App Builder opens in a new browser tab and displays the application scope selection screen.

2.  Search for the application scope you are working in and then select the name of the application scope.

    The Mobile App Builder categories home screen displays.

3.  Select one of the following methods to access a function instance.

<table><thead><tr><th align="left" id="d85755e102">

Method

</th><th align="left" id="d85755e105">

Procedure

</th></tr></thead><tbody><tr><td id="d85755e111">

**From an existing screen**

</td><td>

1.  Select the **Screens** category and select the screen that contains your function instances.
2.  In the configuration tree, navigate to an existing function instance.
3.  In the Settings area, select the Disable Offline field if you do not want this function instance to display in offline mode.

**Note:** The default value of the **Disable Offline** field is turned off.

</td></tr><tr><td id="d85755e140">

**From the function instance table**

</td><td>

1.  Select **All mobile records** from the menu.
2.  From the **Record type** field, select Function instance \[sys\_sg\_button\_instance\] and then either select **New** or an existing record.
3.  In the Settings area, select the Disable Offline field if you do not want this function instance to display in offline mode.

**Note:** The default value of the **Disable Offline** field is turned off.

</td></tr></tbody>
</table>4.  Select **Save**.


**Parent Topic:**[Supported functions for offline mode](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/functions-offline.md)

