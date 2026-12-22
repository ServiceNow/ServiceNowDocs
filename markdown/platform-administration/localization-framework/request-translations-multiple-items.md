---
title: Request translations for Service Catalog items
description: Request translations for multiple Service Catalog items to localize them from English into one or more languages.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-framework/request-translations-multiple-items.html
release: brazil
product: Localization Framework
classification: localization-framework
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Request translations, Request translations, Localization Framework, Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Request translations for Service Catalog items

Request translations for multiple Service Catalog items to localize them from English into one or more languages.

## Before you begin

Roles required:

-   localization\_requestor: To request translations
-   catalog\_admin: To access the Service Catalog items \[sc\_cat\_item\] table.
-   catalog\_editor \(or catalog\_manager\) if you are the editor or manager of the item that is being translated: To access the Service Catalog items \[sc\_cat\_item\] table.

## Procedure

1.  Navigate to **All** &gt; **Service Catalog** &gt; **Catalog Definitions** &gt; **Maintain Items**.

2.  Select single or multiple items from the list or select the **Select All** check box.

3.  From the **Actions on selected rows** drop-down list, select **Request Translations**.

4.  In the **Request Translations** dialog box, select the languages.

5.  Select **Submit**.

    Localization requested items \(LRITMs\) are created for the selected items in all the selected languages. A success message with a link to the list of requested items is displayed. Click the link to see the list of requested items.


**Parent Topic:**[Request translations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/language-picker-ui.md)

