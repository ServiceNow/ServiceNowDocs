---
title: Now Mobile for BlackBerry for iOS v22.4.0
description: The iOS v22.4.0 release provides fixes for the application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile-release-notes/nowmobile-blackberry-ios-v22-4-0.html
release: mobile
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 6
breadcrumb: [Now Mobile for BlackBerry app version history, Mobile app version history for iOS and Android]
---

# Now Mobile for BlackBerry for iOS v22.4.0

The iOS v22.4.0 release provides fixes for the application.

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

PRB2128779

</td><td>

On iOS 26 and later, the **Back** button on a mobile web screen never reappears after the navigation bar refreshes

</td><td>

On devices running iOS 26 or later, after users navigate away from a mobile web screen that shows a Service Portal page, the native header's top navigation buttons aren't displayed. Users can't navigate back to the Home portal page.

</td><td>

1.  Open the mobile app on a device running iOS 26 or later.
2.  Navigate to the 'Home' tab, a mobile web screen that displays a Service Portal page.
3.  Select any item on the page to navigate away from the Home portal page.
4.  Use the **Back** button in the native header to return to the Home page.

 Expected behavior: The native header and top navigation buttons are displayed on the mobile web screen. The**Back** button returns the user to the previous page and then to the Home portal page.

 Actual behavior: The top navigation buttons aren't displayed, and the user can't navigate back to the Home portal page.

</td></tr><tr><td>

Mobile iOS

PRB2097867

</td><td>

Barcode scan screen only loads the top 3/4 of the view on iOS 26

</td><td>

On iOS 26 devices, the barcode scan screen in the Agent app loads only the top 3/4 of the scanner view. The bottom portion is overlapped by the legacy form table view.

</td><td>

1.  Install the Agent app on an iOS 26 device.
2.  Log in to the instance.
3.  Navigate to **More** &gt; **Asset**.
4.  In the 'Hardware' section, navigate to 'Assets Pending Receipt'.
5.  In the navigation bar, tap the **...** button and select **Asset Return**.
6.  On the '\(EJ\) Asset Return for Region' screen, tap the **QR Code** button in the **Tracking Number** cell.
7.  Start a scan with the barcode scanning interface and observe the scan screen.

 Expected behavior: The full scanner screen loads above the first cell of the legacy form table view, including all UI elements, controls, and the full camera preview area.

 Actual behavior: Only the top 3/4 of the scanner screen loads above the first cell of the legacy form table view, and the bottom portion is overlapped by the legacy form table view.

</td></tr><tr><td>

Mobile iOS

PRB2095184

</td><td>

Race condition between ALP browser screens and token invalidation in the Now Mobile app

</td><td>

In the Now Mobile app, when a user selects a link in a browser screen after their token is invalidated, a message says the session is invalid. After the user selects **OK**, Safari opens the destination URL instead of logging the user out. This happens because the logout and the browser navigation run at the same time.

</td><td>

1.  Log in to the instance using the Now Mobile app.
2.  Invalidate the user's token in the oauth\_credential table.
3.  Select a link.

 Expected behavior: The user receives a message saying the session is invalid, selects**OK**, and is logged out.

 Actual behavior: The user receives a message saying the session is invalid, selects**OK**, and Safari opens the destination URL.

</td></tr><tr><td>

Mobile iOS

PRB2091950

</td><td>

On iOS, opening a document attachment in the mobile app reloads the form when the user navigates back

</td><td>

On iOS, document attachments \(for example, PDFs\) open within the mobile app instead of externally. Navigating back reloads the screen and clears any data the user entered in input fields. This doesn't occur on Android, where attachments open outside the app.

</td><td>

1.  Open any catalog item or knowledge base \(KB\) article with attachments \(for example, a PDF\) in the mobile app.
2.  Select the PDF.

 Expected behavior: The attachment opens outside the app, and going back doesn't reload the screen, as on Android.

 Actual behavior: On iOS, the attachment opens within the app, and going back reloads the screen, which clears any user-entered data in input fields.

</td></tr><tr><td>

Mobile iOS

PRB2100489

</td><td>

Long greeting message isn't displayed in the Now Mobile app on iOS

</td><td>

When Virtual Agent is opened from the Now Mobile app on iOS devices, the configured greeting topic doesn't appear. The same greeting is displayed correctly on Android devices.

</td><td>

1.  Log in to the Now Mobile app on an iOS device.
2.  From the 'Quick Actions' menu, select **Chat with Virtual Agent**.

 Expected behavior: The greeting topic or message is displayed when the Virtual Agent conversation starts.

 Actual behavior: The greeting topic or message doesn't appear on iOS devices.

</td></tr><tr><td>

Mobile iOS

PRB2108474

</td><td>

Text from a webview overlaps the navigation bar header in Virtual Agent in the Now Mobile app

</td><td>

When a catalog item is submitted through Virtual Agent in the Now Mobile app, text from the webview overlaps the navigation bar header at the top of the screen.

</td><td>

1.  Sign in to the Now Mobile app.
2.  Navigate to the 'Home' tab.
3.  Select the **Chat** icon in the top-right corner to start Virtual Agent.
4.  Select **No**.
5.  Select **Submit**.
6.  Enter 'zebra printer'.
7.  Select the **Add/Modify Wristband...** request.
8.  Complete the required fields and select **Order Now** to submit the form.

 Observe that text at the top of the screen overlaps the navigation bar header.

</td></tr><tr><td>

Mobile iOS

PRB2126902

</td><td>

A deep link in a push notification banner is ignored when the app is launched from a closed state, and the app stays on the home screen

</td><td>

When the mobile app on iOS is closed and then launched by tapping a push notification banner that contains a deep link \(for example, a link to a knowledge base \(KB\) article\), the app opens on the home screen and never navigates to the target screen. This issue affects version 22.2.0 and doesn't occur in version 22.0.1. Any deep link that opens a screen from the home tab \(for example, a record form\) is likely affected too.

</td><td>

1.  Install version 22.2.0 of the app and log in to an instance whose home tab is a web view.
2.  Force-quit the app.
3.  Send a push notification whose link is a /mobileapplink URL for a knowledge base \(KB\) article.
4.  Tap the notification banner.

 Observe that the app opens on the home screen and doesn't navigate to the KB article.

</td></tr><tr><td>

Mobile iOS

PRB2099372

</td><td>

Scalable Vector Graphics \(SVG\) icons aren't displayed for citations in the bottom sheet of the Now Mobile app

</td><td>

When a link in a Virtual Agent result is opened in the Now Mobile app, the citation appears in a bottom sheet without its SVG icon. On iOS, the mobile client skips SVG files, so an icon that appears on the web isn't shown.

</td><td>

1.  Log in to the Now Mobile app.
2.  Launch Virtual Agent from a quick action.
3.  Enter the query 'report IT issues'.
4.  When the result appears, select the link in the result.

 Observe that a pop-up opens from the bottom of the screen and the citation's SVG icon isn't displayed.

</td></tr><tr><td>

Mobile iOS

PRB2094900

</td><td>

**The View Record** button in Virtual Agent doesn't open the record in the Agent mobile app

</td><td>

In the Agent mobile app, selecting View Record for an incident opened from Virtual Agent shows a 'Page not found' message instead of the record. This doesn't occur on Android.

</td><td>

Provision an instance on the Zurich release.

 1.  Navigate to the 'Check IT Ticket Status' template topic.
2.  Set **Active** to 'True'.
3.  Select **Publish**.
4.  Open the applet launcher record in the sys\_sg\_applet\_launcher table.
5.  Scroll down to the 'Quick Actions Menus' embedded list.
6.  Create a quick action menu and set **Quick Action** to 'Chat'.
7.  Open the button instance record in the sys\_sg\_button\_instance table.
8.  Set **Active** to 'True'.
9.  Create an incident as a system administrator.
10. Log in as a system administrator in the Agent mobile app version 22.1.0.
11. Navigate to the 'My Work' launcher.
12. In the top-right corner, select the three-dot menu, then select **Chat with Virtual Agent**.
13. Enter 'check my IT Ticket Status'.
14. Select **Incident**.
15. Select the incident number created in step nine.
16. Select **View Record**.

 Expected behavior: The incident record opens.

 Actual behavior: A 'Page not found' message appears.

</td></tr></tbody>
</table>This version also includes other minor bug fixes and performance improvements.

**Parent Topic:**[Now Mobile for BlackBerry app version history](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/mobile/markdown/mobile-release-notes/nowmobile-blackberry-available-versions.md)

