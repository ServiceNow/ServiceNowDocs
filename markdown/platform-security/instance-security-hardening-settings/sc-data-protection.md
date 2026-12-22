---
title: Data protection
description: The data protection category addresses the elements of confidentiality, integrity and availability \(CIA\) of data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-data-protection.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Hardening settings, Platform Security]
---

# Data protection

The data protection category addresses the elements of confidentiality, integrity and availability \(CIA\) of data.

The CIA components are:

-   Confidentiality: Data is protected from unauthorized access in transit and at rest.
-   Integrity: Data is protected from unauthorized creation, deletion or change.
-   Availability: Data is accessible when required.

-   **[Clear pasteboard when app backgrounds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-require-clearing-pasteboard-when-backgrounding-mobile-application.md)**  
The **glide.sg.clear\_pasteboard\_when\_backgrounded** property controls whether text copied from the ServiceNow mobile app is kept in the clipboard and pasteboard after the app moves to the background. If it is not set to the recommended value of `true`, then sensitive information may be disclosed to the Android or iOS clipboard where it can be exposed to other applications on the device.
-   **[Remove remember me](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-remove-remember-me.md)**  
Use the **glide.ui.forgetme** property to remove the **Remember Me** check box from the login page to prevent login information from being cached.
-   **[Require obfuscation of classic mobile app UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-classic-mobile-app-ui-obfuscation.md)**  
Use the **glide.sg.blur\_ui\_when\_backgrounded** property to blur the mobile app's UI when the app is moved to the background.
-   **[Require obfuscation of mobile app UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-mobile-app-ui-obfuscation.md)**  
Use the **glide.sg.blur\_ui\_when\_backgrounded** property to blur the mobile app UI when the app runs in the background.
-   **[Restrict HR case updates from personal emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-hr-case-updates-from.md)**  
Use the **sn\_hr\_core.restrict\_guest\_email** property to control whether an HR case can be updated by an email reply sent from a personal email account.
-   **[Restrict oauth parameters to POST body](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-restrict-oauth-parameters-to-post-body.md)**  
Use the **glide.oauth.allow.parameters.in.post.body.only** property restricts OAuth credentials to POST request bodies when set to `true`.

**Parent Topic:**[Hardening settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/security-hardening-settings.md)

