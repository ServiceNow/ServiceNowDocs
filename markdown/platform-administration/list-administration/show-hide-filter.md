---
title: Show/hide filter controls
description: The Show/hide filter in list configuration lists the fields that you can use in filter conditions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/list-administration/show-hide-filter.html
release: brazil
product: List Administration
classification: list-administration
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, List administration, Forms, fields, and lists, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Show/hide filter controls

The Show/hide filter in list configuration lists the fields that you can use in filter conditions.

The fields in the Show/hide filter are sorted alphabetically.

**Note:** If field names start with an accented character, those fields are placed at the end of the list.

You can enable the **guide.ui.condition\_builder.sort\_labels\_by\_locale** system property to sort the fields of the Show/hide filter according to the locale-based language. The system property is set to **False**, by default. If you have a customized script that's based on alphabetical sorting of the fields, the locale-based language setting might break your script. Enable the system property only when you need the filter to be locale-based language.

**Note:** If the system property isn't enabled, the fields are sorted alphabetically. The fields starting with an accented character are placed at the end of the list.

**Parent Topic:**[Configuring lists on the ServiceNow AI Platform](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/list-administration/c_ListConfiguration.md)

