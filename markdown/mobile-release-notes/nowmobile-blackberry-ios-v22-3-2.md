---
title: Now Mobile for BlackBerry for iOS v22.3.2
description: The iOS v22.3.2 release provides fixes for the application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile-release-notes/nowmobile-blackberry-ios-v22-3-2.html
release: mobile
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 1
breadcrumb: [Now Mobile for BlackBerry app version history, Mobile app version history for iOS and Android]
---

# Now Mobile for BlackBerry for iOS v22.3.2

The iOS v22.3.2 release provides fixes for the application.

## Download the latest mobile app version

To download the latest release, visit the [Apple App Store](https://apps.apple.com/us/app/servicenow-agent/id1446951408). Users can launch a demo to try the Mobile Agent. You can use a demo account from the initial post-download screen or the instance list screen.

## Fixed in this release

<table id="AllOtherFixes" class="custom-rows"><thead><tr><th class="filter">

Problem

</th><th>

Short description

</th><th>

Description

</th><th>

Steps to reproduce

</th></tr></thead><tbody><tr><td>

Mobile iOS

 PRB2143488

</td><td>

BlackBerry versions of the Agent and Now Mobile apps don't launch on iOS 27

</td><td>

On devices running iOS 27, the BlackBerry versions of the Agent and Now Mobile apps show a blank screen instead of launching. This happens because the app reads stored data before BlackBerry authorization completes, and no workaround is available.

</td><td>

1.  Download the BlackBerry version of the Agent or Now Mobile app from the App Store or Firebase.
2.  Launch the app on a device running iOS 27.

Expected behavior: The app launches.

Actual behavior: A blank screen appears instead of the app launching.

</td></tr></tbody>
</table>This version also includes other minor bug fixes and performance improvements.

**Parent Topic:**[Now Mobile for BlackBerry app version history](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/mobile/markdown/mobile-release-notes/nowmobile-blackberry-available-versions.md)

