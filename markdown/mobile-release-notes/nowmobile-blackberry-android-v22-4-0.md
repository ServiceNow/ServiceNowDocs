---
title: Now Mobile for BlackBerry for Android v22.4.0
description: The Android v22.4.0 release provides fixes for the application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile-release-notes/nowmobile-blackberry-android-v22-4-0.html
release: mobile
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 8
breadcrumb: [Now Mobile for BlackBerry app version history, Mobile app version history for iOS and Android]
---

# Now Mobile for BlackBerry for Android v22.4.0

The Android v22.4.0 release provides fixes for the application.

## Download the latest mobile app version

To download the latest release, visit the [Google Play store](https://play.google.com/store/apps/details?id=com.servicenow.fulfiller). Users can launch a demo to try the ServiceNow Agent app. You can use a demo account from the initial post-download screen or the instance list screen.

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

Mobile Android

PRB2132473

</td><td>

On Android, a card image with Fill scaling draws past its frame and covers the text below it on Home page News cards

</td><td>

In the Now Mobile app on Android, News cards that use the base instance 'News card \(placeholder image with headline\)' view configuration can show the image extending below its frame. This happens when the thumbnail isn't about 1.9:1 \(for example, 800x600\), so the image covers the headline. iOS isn't affected.

</td><td>

Provision an instance with a home page item section that uses the 'News card \(placeholder image with headline\)' view configuration. The section's news items have thumbnails that aren't about 1.9:1 \(for example, 800x600\).

 1.  Log in to the Now Mobile app on Android.
2.  Navigate to the 'Home' tab.
3.  View the 'News' cards.

 Expected behavior: The image is cropped to its frame, and the headline sits below it with no overlap, as on iOS.

 Actual behavior: The image extends about 34dp below its frame and covers the headline.

</td></tr><tr><td>

Mobile Android

PRB2091523

</td><td>

m\_form.addInfoMessage truncates the message in the Android mobile app

</td><td>

On Android, an info message added with m\_form.addInfoMessage in a mobile UI rule action client script is truncated on an input form screen \(parameter screen\). Users can't read the full message in the Agent or Now Mobile app.

</td><td>

Provision an instance on the Zurich release.

 1.  Open the sys\_sg\_parameter\_screen record for the Create Incident input form.
2.  In the 'UI Rules' related list, select **New** to create a mobile UI rule.
3.  Set the following fields:
    -   **Condition**: empty
    -   **Triggers**: onLoad, onChange
    -   **Parent Table**: Parameter Screen
    -   **Parent**: the parameter screen record
4.  Select **Save**.
5.  In the 'Mobile UI Rule Actions' related list of the new rule, select **New**.
6.  Set the following fields:
    -   **Operation**: Run Client Script
    -   **UI Rule**: the new mobile UI rule
7.  In the **Client Script** field, enter an onChange function that calls m\_form.addInfoMessage with a long message \(for example, several hundred characters of Lorem Ipsum text\).
8.  Select **Save**.
9.  Log in to the Agent mobile app on Android.
10. Select the **My Work** launcher.
11. Select the **+** icon, then select **Create Incident**.
12. Select any value in the **Urgency** field \(for example, '2'\).

 Expected behavior: The blue info message displays in full.

 Actual behavior: The blue info message is cut off after the word 'took'.

</td></tr><tr><td>

Mobile Android

PRB2121168

</td><td>

ImageMaxDimensionPreset isn't applied to photos taken with the camera from a web page file input on Android \(for example, Playbook\), causing large uploads

</td><td>

On Android, when a web page in the WebView \(for example, Playbook on a work order task\) opens a file input and the user selects Take Photo, the captured image is returned at full size. The ImageMaxDimensionPreset mobile property is ignored, though gallery photos chosen through the same input are scaled correctly. This causes large, slow uploads of 2 MB or more when the property is set to Low.

</td><td>

1.  Create the ImageMaxDimensionPreset mobile property in the sys\_sg\_properties table with the value 'Low' and the scope 'Global', then log in to the app.
2.  Open a work order task whose Playbook has an image upload field \(for example, **Upload Images**\).
3.  Tap **Add file**, select **Take Photo**, and capture a photo.
4.  Check the size\_bytes, image\_width, and image\_height values of the uploaded attachment.
5.  Repeat the steps with a photo chosen from the gallery.

 Expected behavior: Both uploads are scaled to a 960px longest side.

 Actual behavior: The camera photo is full size and 2 MB or more, while the gallery photo is scaled.

</td></tr><tr><td>

Mobile Android

PRB2089421

</td><td>

Tapping the location icon for a work order task shows the nearest road in Maps instead of the exact Global Positioning System \(GPS\) coordinates

</td><td>

In the Agent app on Android, tapping the location icon for a work order task opens Maps at the nearest road instead of the task's exact Global Positioning System \(GPS\) coordinates. The coordinates appear briefly before Maps moves to the road. This affects technicians navigating to service point addresses in Field Service Management \(FSM\).

</td><td>

1.  Log in to the Agent app.
2.  Impersonate a technician user.
3.  On the 'My Work' navigation tab, tap **My Group Tasks**.
4.  Tap the location icon for one of the tasks.

Notice that the location opens in Maps.


 Expected behavior: Maps shows the exact Global Positioning System \(GPS\) coordinates of the location on the work order task.

 Actual behavior: Maps shows the nearest road. The GPS coordinates flash on the map for a split second before changing to the road.

</td></tr><tr><td>

Mobile Android

PRB2099487

</td><td>

Sharing a video from an input form in the Now Agent app displays an error and the video isn't shared

</td><td>

In the Now Agent app on Android, a video recorded from an input form can't be shared. Gmail displays an error that the file couldn't be attached, and Teams displays 'Uploading failed'.

</td><td>

1.  Log in to a base instance on the Australia release as an admin.
2.  Open any incident.
3.  Select the three-dot icon in the top-right corner.
4.  Select **myInput**.
5.  Select the camera button in the top-right corner, next to the **Image** button.
6.  Record a short video with the camera.
7.  Select the check mark icon to confirm.
8.  Open the video file and select the upload icon in the top-right corner to share it.
9.  Select a sharing app \(for example, Gmail\).

 Expected behavior: The video can be shared to Gmail and Teams.

 Actual behavior: The video can't be shared to Gmail or Teams, and each displays an error message. On some instances, the Agent app also displays 'Can't play this video' afterward.

</td></tr><tr><td>

Mobile Android

PRB2099994

</td><td>

Unsaved changes pop-up in the Now Agent app doesn't display its message text on Android phones but works on tablets

</td><td>

In the Now Agent app on Android phones, the unsaved changes pop-up displays only its title and no message body text. The pop-up appears when a user enters a value in a task and closes it without saving. On tablets, the message body displays correctly.

</td><td>

1.  Log in to the Now Agent app on an Android phone.
2.  Navigate to the 'Sites' menu and select a site from the 'My Sites' list.
3.  Select a task from the 'New Tasks' list.
4.  Enter any value in an input.
5.  Tap the X icon in the top-left corner.

 Expected behavior: On a mobile device, the pop-up displays the message body text, as it does on a tablet.

 Actual behavior: On a mobile device, the pop-up displays only the message title text.

</td></tr><tr><td>

Mobile Android

PRB2104883

</td><td>

On Android, the All Pages sheet shows a stale 'X of Y items completed' count after UI rules reveal questions on a fully answered page

</td><td>

In the Now Agent app on Android, the 'All Pages' sheet shows an outdated completed count after a UI rule reveals more questions on a fully answered page. The count doesn't update when the revealed questions are answered \(for example, '3 of 8 items completed' when all eight are answered\). It refreshes only after an answer is changed and changed back.

</td><td>

Provision an instance on Australia Patch 5a with a form whose UI rules reveal questions when an answer is 'Yes'.

 1.  Open the Now Agent app 22.2.0 on Android and open the form.
2.  Open a page and answer the three initially visible questions.
3.  Navigate to the 'All Pages' sheet and confirm that it shows '3 of 3'.
4.  Close the 'All Pages' sheet.
5.  Answer 'Yes' to the question that reveals more questions \(for example, 'Is the Potassium Permanganate dosing system enabled?'\).
6.  Answer every revealed question, including numeric and comment fields.
7.  Don't change any of the earlier answers.
8.  Navigate to the 'All Pages' sheet.

 Expected behavior: The sheet shows '8 of 8 items completed'.

 Actual behavior: The sheet shows '3 of 8 items completed'. It refreshes only after a Yes/No answer is changed and changed back.

</td></tr><tr><td>

Mobile Android

PRB2099370

</td><td>

Citation in the bottom sheet shows the wrong icon in the Now Mobile app

</td><td>

In the Now Mobile app, selecting a link in a Virtual Agent \(VA\) result opens a bottom sheet where the citation displays the wrong icon. The icon isn't read from the citation's correct value.

</td><td>

1.  Log in to the Now Mobile app.
2.  Launch VA from a quick action.
3.  Enter the query 'report IT issues'.
4.  When the result appears, select the link in the result.

 Notice that a pop-up opens from the bottom of the screen and the citation shows the wrong icon.

</td></tr><tr><td>

Mobile Android

PRB2102292

</td><td>

In-app camera photos lose DateTimeOriginal and location metadata in the Agent app

</td><td>

In the Agent app on iOS and Android, photos captured with the in-app camera lose Exchangeable Image File Format \(EXIF\) metadata. The GPS location and DateTimeOriginal values are dropped, while gallery uploads keep them. This affects field technicians who submit closeout photos as evidence.

</td><td>

1.  Take a photo with the in-app camera on an Android phone.
2.  Upload a photo of the same scene from the device gallery.
3.  Download both files and check the EXIF data for the GPS location and DateTimeOriginal values.
4.  Record which metadata is kept for each source and platform.

 Observe that in-app camera captures drop the GPS location and DateTimeOriginal values on iOS and Android, while gallery uploads keep them.

</td></tr></tbody>
</table>This version also includes other minor bug fixes and performance improvements.

**Parent Topic:**[Now Mobile for BlackBerry app version history](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/mobile/markdown/mobile-release-notes/nowmobile-blackberry-available-versions.md)

