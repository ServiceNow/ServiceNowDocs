---
title: Create a product picker with the Matrix Loader
description: Create a product picker in ServiceNow CPQ by uploading a field CSV file, a field options CSV file, and a YAML file to the Matrix Loader.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-create-a-product-picker-with-matrix-loader.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [Configure the Matrix Loader, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product picker with the Matrix Loader

Create a product picker in ServiceNow CPQ by uploading a field CSV file, a field options CSV file, and a YAML file to the Matrix Loader.

## Before you begin

The Matrix Loader must be available in ServiceNow CPQ Admin.

The products that the product picker displays must be defined in the field options CSV file.

Role required:

## About this task

The product picker is named `My product picker` and includes three products. Each product has an option name and a product name, for example `Option1/Product1 - Product One`.

The YAML file links the field CSV file and the field options CSV file during upload. Without it, the product picker is not created.

## Procedure

1.  Extract a sample CSV file for fields from the Matrix Loader.

    This file must contain the field information required to create a product picker. Add an extra line at the top of the file that specifies the field type as a product picker. This field type might not be present in the sample file.

    \[Omitted image "cpq-matrix-loader-csv-upload-fields-sample.png"\] Alt text: Sample fields CSV file with product picker field type

2.  Extract a sample CSV file for field options from the Matrix Loader.

    This file must contain the product names that the end user sees for the fields that you created in the previous step.

    \[Omitted image "cpq-matrix-loader-csv-export-field-options-sample.png"\] Alt text: Sample field options CSV file with product names

3.  Create a YAML file that links the fields in the product picker.

    The YAML file must include the fields that the product picker contains, as defined in the fields CSV file in the first step. Use spaces, not tabs, for indentation. Example:

    ```
    ---
    - variableName: myProductPicker
      fields:
        - variableName: myProductPicker.value
          target: ProductId
        - variableName: myProductPicker.select
        - variableName: myProductPicker.quantity
          target: ProductQuantity
    ```

4.  Compress the two CSV files and the YAML file into a ZIP file.

    In the Matrix Loader, upload the ZIP file, click **Import**, then click **Continue**.

    \[Omitted image "cpq-matrix-loader-import-files-dialog.png"\] Alt text: Matrix Loader import dialog with ZIP file upload

5.  Check that the product picker appears in ServiceNow CPQ Admin.

    The new product picker appears in the Fields list in ServiceNow CPQ Admin.

    \[Omitted image "cpq-matrix-loader-product-picker-setup.png"\] Alt text: Fields list in Admin showing the new product picker


## Result

The product picker is available in ServiceNow CPQ Admin and contains the products that you defined.

## What to do next

Associate the product picker with one or more blueprints. For instructions, see [Associate a field with a blueprint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-associate-field-with-a-blueprint.md).

**Related topics**  


[Upload fields and field options with the Matrix Loader](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-upload-fields-and-field-options-with-matrix-loader.md)

[Export fields, field options, and product pickers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-export-fields-field-options-and-product-pickers.md)

