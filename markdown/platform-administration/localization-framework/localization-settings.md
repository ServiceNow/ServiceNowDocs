---
title: Localization Framework settings
description: You can define translation and workflow preferences for languages, artifacts, and translation providers with Localization Framework settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/localization-framework/localization-settings.html
release: australia
product: Localization Framework
classification: localization-framework
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Configure the Localization Framework, Localization Framework, Translation and localization, Configure core features, Administer the ServiceNow AI Platform]
---

# Localization Framework settings

You can define translation and workflow preferences for languages, artifacts, and translation providers with Localization Framework settings.

Before you define the translation and workflow preferences in the \[sn\_lf\_setting\] table, ensure that you have configured the required artifacts. For more information, see [Artifact configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/framework-configuration.md).

**Note:** Languages with no localization settings can't be selected for translation requests.

You can enable one or more of the following translation modes to define the translation preferences. For more information, see [Translation modes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/translation-modes.md).

-   To use machine translation, set up at least one third-party translator. Machine translation in Localization Framework is powered by [Dynamic Translation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/dynamic-translation/dynamic-translation-overview.md) \(com.glide.dynamic\_translation\).
-   Configure a TMS service of your choice if you want to send the content to a translation management system for translation. For more information, see [Translation Management System configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/tms-configuration.md).
-   Configure an email subflow if you want to use a subflow other than the default subflow for sending the translatable content file for translation via email. For more information, see [Create a custom email subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/create-email-subflow.md).

-   **[Create a custom email subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/create-email-subflow.md)**  
Create an email subflow according to your requirements. You can then select this subflow to define translation preferences for a language.
-   **[Translation Management System configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/tms-configuration.md)**  
The Localization Framework supports integration with a translation management system to localize the content.
-   **[Configure the Localization Framework preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/define-translation-preferences.md)**  
Configure the preferences to request the translation in the activated languages.
-   **[Localization Framework Properties: Update Set Strategies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/lf-update-set-strategies.md)**  
Use update sets to migrate your translations to another instance. Configure properties for update sets according to your business requirements.

**Parent Topic:**[Configure the Localization Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/configuring-localization-framework.md)

