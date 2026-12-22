---
title: Enable photo search on your launcher screen
description: Enable photo search on your launcher screen record in Mobile App Builder to present the photo search option for your users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/sg-image-search-alp.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure photo search, Mobile photo search, Global search, Launcher screens, Mobile app components, Building mobile apps, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Enable photo search on your launcher screen

Enable photo search on your launcher screen record in Mobile App Builder to present the photo search option for your users.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Mobile** &gt; **Mobile App Builder**.

    The Mobile App Builder opens in a new browser tab and displays the application scope selection screen.

2.  Search for the application scope you are working in and then select the name of the application scope.

    The Mobile App Builder categories home screen displays.

3.  Select **Screens** from the menu, and then select the launcher screen that you want to update.

4.  Scroll down to the **Search configuration** area and select the search configuration record that is associated with the launcher screen to open it.

5.  In the Search Config record, scroll down to the **Settings** area and select the **Enable photo search** option.

    **Note:** If the **glide.sg.image\_recognition.search.enable** has not been added to your ServiceNow instance, or the value is set to `false`, the **Enable photo search** option is not available in Mobile App Builder.

6.  Select **Save**.


**Parent Topic:**[Configure photo search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/sg-configure-image-search.md)

