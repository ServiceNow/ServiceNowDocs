---
title: Selecting languages on your mobile device \(ServiceNow mobile client version 22.1 and earlier\)
description: There are two areas where you define the language for your ServiceNow mobile apps: the instance language setup and the mobile app language setup.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/language-selection-mobile-device.html
release: brazil
topic_type: reference
last_updated: "2026-10-01"
reading_time_minutes: 1
breadcrumb: [Languages on your mobile device, Using the mobile apps, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Selecting languages on your mobile device \(ServiceNow mobile client version 22.1 and earlier\)

There are two areas where you define the language for your ServiceNow mobile apps: the instance language setup and the mobile app language setup.

**Note:** For the optimum user experience, the same language should be used for the instance and the ServiceNow mobile app language.

For a list of supported languages, see [Localization on mobile devices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/localization-mobile-device.md).

## Defining the ServiceNow instance language from mobile app login screen

You can change the instance language by selecting the relevant language from the drop-down field in the mobile app login screen. If this field isn't displayed, this means that your instance has been preconfigured for a specific language and can't be changed.

\[Omitted image "mobile-app-login-language.png"\] Alt text: ServiceNow mobile instance login screen with language selection.

Alternatively, you can change the instance language from your mobile device, after you log in. Navigate to **Settings** &gt; **Preferences** &gt; **Language** &gt; **Instance language**. \[Omitted image "instance-language-flow.png"\] Alt text: Flow of images showing the selections made from the Settings menu to select the instance language

## Defining the mobile app language

You can change the mobile app language in the ServiceNow mobile app itself. The process differs for Android and iOS applications as shown.

-   **__Changing the language in__ ServiceNow __mobile apps__ - iOS**

    \[Omitted image "lang-config-workflow-ios.png"\] Alt text: Selecting language from within iOS devices.

-   **__Changing the language in__ ServiceNow __mobile apps__ - Android**

    \[Omitted image "lang-config-workflow-android.png"\] Alt text: Selecting language from within Android devices.


## Language page in your ServiceNow mobile apps

<table id="table_ayg_mhr_byb"><tbody><tr><td>

For both the iOS and Android workflows when changing the language for ServiceNow mobile apps you're directed to the Language Preferences page in the ServiceNow mobile app. The Language Preferences page contains the following fields.

**Note:** You can only select languages that are available on your instance.

 The **Preferred Language** is the ServiceNow mobile app language and can be configured from this page.

 The **Instance Language** is the selected setting on your ServiceNow mobile app instance. These localized components from the instance include things like field labels and web content.

</td><td>

\[Omitted image "lang-prefer-instance.png"\] Alt text: Language page options within ServiceNow mobile apps.

</td></tr></tbody>
</table>