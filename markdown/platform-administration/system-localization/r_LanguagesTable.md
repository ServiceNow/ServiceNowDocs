---
title: Languages table
description: The Languages \[sys\_language\] table contains a list of the languages for which translated text is available.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/system-localization/r\_LanguagesTable.html
release: brazil
product: System Localization
classification: system-localization
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Translation tables, System Localization reference, System Localization, Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Languages table

The Languages \[sys\_language\] table contains a list of the languages for which translated text is available.

To enable translation to a new language, add a record to the Languages table. The main fields for this table are:

-   Name: Language name
-   ID: [BCP 47](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) code for the language
-   Text Direction: Direction of text in this language
-   Active: Indicator that shows whether the language has been activated \(true\) for this instance or not \(false\)
-   Fallback: Name of the language that the instance uses if a translation is not available

**Parent Topic:**[Translation tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/system-localization/r_TranslationTables.md)

**Related topics**  


[Activate a language]()

[Create a language record]()

[Ensure that translated choices appear for applications added by plugins]()

