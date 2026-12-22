---
title: Upload fields and field options with the Matrix Loader
description: Bulk create and edit fields and field options in ServiceNow CPQ by uploading CSV files to the Matrix Loader.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-upload-fields-and-field-options-with-matrix-loader.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 4
breadcrumb: [Configure the Matrix Loader, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Upload fields and field options with the Matrix Loader

Bulk create and edit fields and field options in ServiceNow CPQ by uploading CSV files to the Matrix Loader.

## Before you begin

The Matrix Loader must be available in ServiceNow CPQ admin.

Fields that you add in bulk must be associated with one or more blueprints. For instructions, see [Associate multiple fields to a blueprint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-associate-multiple-fields-to-a-blueprint.md).

Role required:

## About this task

All field types can be added and edited with the Matrix Loader. Most admins prepare the data in a spreadsheet application, such as Google Sheets or Microsoft Excel, and then export the result to a CSV file for upload.

Use the sample files in the Matrix Loader as a starting point. The fields upload explainer file shows the field types and parameters that the Matrix Loader accepts. Cells with gray backgrounds are not relevant to the context of the row.

## Procedure

1.  In the Matrix Loader, click the **Fields** link in the Sample Files section to download the explainer file.

    **Important:** The explainer file is not intended to be uploaded as is. Use its format examples to build an upload file that meets the requirements of your project.

2.  Create a spreadsheet of fields that uses the columns in the following table.

    The order of the columns is not fixed. You can rearrange the columns in your spreadsheet and the resulting CSV file.

<table id="table_fields_csv_columns"><thead><tr><th>

Column name

</th><th>

Description

</th><th>

Valid values

</th><th>

Notes

</th></tr></thead><tbody><tr><td>

field\_type

</td><td>

Defines the data type of the field

</td><td>

textField \| booleanField \| numberField \| pickListField

</td><td>

Required

</td></tr><tr><td>

name

</td><td>

The name that the admin sees on the Fields page in Admin

</td><td>

Up to 255 characters, including letters, numbers, spaces, and the following special characters: `{}[]()|\~`_^@?<=>;:/.-,+*ʼ&%$#”!`

</td><td>

Required

</td></tr><tr><td>

variableName

</td><td>

Distinct string used to reference the field

</td><td>

Up to 128 letters, numbers, and underscores. The first and last character must be a letter or number.

</td><td>

Required; must be unique

</td></tr><tr><td>

required

</td><td>

Not currently used by the application

</td><td>

TRUE \| FALSE

&lt;empty&gt;

</td><td>

Optional; not currently used by the application

</td></tr><tr><td>

defaultValue

</td><td>

Provides an initial value in the field when the configuration experience starts

</td><td>

\[See note\]

</td><td>

Optional; relevant to textField, booleanField, numberField, and single pickListField only. Multi pickListFields set defaults in the field options file.

</td></tr><tr><td>

minLength

</td><td>

Minimum number of characters accepted

</td><td>

&lt;number&gt;

</td><td>

Optional; relevant to textField only

</td></tr><tr><td>

maxLength

</td><td>

Maximum number of characters accepted

</td><td>

&lt;number&gt;

</td><td>

Optional; relevant to textField only

</td></tr><tr><td>

precision

</td><td>

Defines the digits of precision to the right of the decimal

</td><td>

&lt;number&gt;

</td><td>

Optional; relevant to numberField only

</td></tr><tr><td>

minValue

</td><td>

Minimum numeric value accepted

</td><td>

&lt;number&gt;

</td><td>

Optional; relevant to numberField only

</td></tr><tr><td>

maxValue

</td><td>

Maximum numeric value accepted

</td><td>

&lt;number&gt;

</td><td>

Optional; relevant to numberField only

</td></tr><tr><td>

selectType

</td><td>

Defines whether a pickListField is single-select or multi-select

</td><td>

single \| multi

&lt;empty&gt;

</td><td>

Optional; relevant to pickListField only. If &lt;empty&gt;, the field is single-select.

</td></tr></tbody>
</table>    **Note:** When a field has defined values, the default value must conform to one of the defined values. For example:

    -   Valid Boolean field default values are TRUE and FALSE.
    -   If a number field has minValue or maxValue defined, the default value must conform to those values.
    -   The default value of a single pickListField must match an option value defined for the field. That option value can be defined in a field options CSV file that the Matrix Loader processes in the same batch as the fields CSV file.
    -   Text field values are limited to 2000 characters.
3.  If your pickListFields have options, create a field options CSV file that uses the columns in the following table.

<table id="table_field_options_csv_columns"><thead><tr><th>

Column name

</th><th>

Description

</th><th>

Valid values

</th><th>

Notes

</th></tr></thead><tbody><tr><td>

variableName

</td><td>

The variable name of the field for which this row's option will be added

</td><td>

&lt;field variableName&gt;

</td><td>

Required

</td></tr><tr><td>

name

</td><td>

Option name visible to the end user

</td><td>

Up to 255 characters, including letters, numbers, spaces, and the following special characters: `{}[]()|\~`_^@?<=>;:/.-,+*ʼ&%$#”!`

</td><td>

Required

</td></tr><tr><td>

value

</td><td>

Distinct string used to reference the field option

</td><td>

Up to 128 letters, numbers, and underscores. The first and last character must be a letter or number. Option variable names must be unique within the same field.

</td><td>

Required

</td></tr><tr><td>

defaultValue

</td><td>

Provides an initial value in the field when the configuration experience starts

</td><td>

TRUE \| FALSE

&lt;empty&gt;

</td><td>

Optional; relevant to multi pickListFields only

</td></tr><tr><td>

extendedDescription

</td><td>

Contextual description for admin reference

</td><td>

Up to 255 characters, including letters, numbers, spaces, and the following special characters: `{}[]()|\~`_^@?<=>;:/.-,+*ʼ&%$#”!`

</td><td>

Optional

</td></tr><tr><td>

imageUrl

</td><td>

Image that the end user sees for this pickListField option

</td><td>

&lt;URL&gt;

</td><td>

Optional; for use with pickListField.

The display type is defined as VisualPicker or MultiSelectVisualPicker in the layout.

</td></tr></tbody>
</table>    The field options explainer in the Sample Files section shows the field option parameters that the Matrix Loader accepts. Cells with gray backgrounds are not relevant to the context of the row.

    **Note:** The field options explainer is not intended to be uploaded as is. Use its format examples to build your upload file, and then export it to CSV format.

4.  Export each spreadsheet to a CSV file.

5.  In the Matrix Loader, upload the CSV files, and then click **Import**.


## Result

The fields and field options appear in ServiceNow CPQ Admin.

## What to do next

Associate each uploaded field with one or more blueprints. For instructions, see [Associate multiple fields to a blueprint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-associate-multiple-fields-to-a-blueprint.md).

**Related topics**  


[Export fields, field options, and product pickers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-export-fields-field-options-and-product-pickers.md)

[Create a product picker with the Matrix Loader](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-create-a-product-picker-with-matrix-loader.md)

