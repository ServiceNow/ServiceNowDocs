---
title: Set the default language for an instance
description: Define the language that appears by default for an instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/system-localization/r\_GlobalLanguage.html
release: australia
product: System Localization
classification: system-localization
topic_type: task
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Configuring System Localization, System Localization, Translation and localization, Configure core features, Administer the ServiceNow AI Platform]
---

# Set the default language for an instance

Define the language that appears by default for an instance.

## Before you begin

-   Activate the languages that your users need. For more information, see [Activate a language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/system-localization/t_ActivateALanguage.md) for supported languages or [Translating to an unsupported language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/system-localization/self-localize.md) for custom languages.
-   Role required: admin

## About this task

The system default language, configured using the sys property glide.sys.language, determines the displayed language for the following situations:

-   the instance's login page
-   users who have a role but have not specified a language in their preferences \(user record\)
-   users who don't have a user role, such as guest users

For more information see [User specific language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/system-localization/r_UserSpecificLanguage.md) and [Available system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/r_AvailableSystemProperties.md).

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **System Localization**.

2.  In the **Default language for the system \(two character values\)** field, enter a two-character language code.

    You can set the default language to any language that is active on the instance. The following language codes and languages are examples of possible values.

    \[Omitted image "DefaultLanguage.png"\] Alt text: List of two-character values for default language.

3.  Select **Save**.


