---
title: Exploring field administration
description: You can enter data in fields by using the list editor or by using a form. In form view, fields appear as fields in the form, and in list view they appear as columns of data in the table. Administrators can create new fields or change the type of existing fields.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/c\_IntroductionToFields.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Field administration, Forms, fields, and lists, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Exploring field administration

You can enter data in fields by using the list editor or by using a form. In form view, fields appear as fields in the form, and in list view they appear as columns of data in the table. Administrators can create new fields or change the type of existing fields.

## Field administration considerations

-   If you edit a field on a child table that is present on the parent table, it's also changed in the parent table and all other child tables.
-   Kanji characters aren't currently supported. If a table column identifier is created using Kanji characters, it's ignored in any update or insert operation from a form.
-   When you create a custom field, use one of the supported field types described in [Field types reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/r_FieldTypes.md). Other field types, such as User Input, are for internal use only and aren't supported for custom fields.
-   The Field Name and Table Name field types have a built-in dependency relationship. For example, Field Name fields don't exist independently; they require a Table Name field. Also, Field Name fields always contain a value, which is sys\_id by default. You can't set the value for a Field Name field to None, even if you apply the attribute allow\_null=true.
-   If you need to change the data type for a field, create a new column using the new data type, copy the data from the old column to the new column via a background script, and then rename the original column label.

