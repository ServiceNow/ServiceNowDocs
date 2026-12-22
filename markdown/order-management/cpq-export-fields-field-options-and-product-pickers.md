---
title: Export fields, field options, and product pickers
description: Export fields, field options, and product pickers from ServiceNow CPQ to CSV files that you can edit and reuse for configuration management or environment migration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-export-fields-field-options-and-product-pickers.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Configure the Matrix Loader, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Export fields, field options, and product pickers

Export fields, field options, and product pickers from ServiceNow CPQ to CSV files that you can edit and reuse for configuration management or environment migration.

## Before you begin

The fields, field options, or product pickers that you want to export must exist in ServiceNow CPQ.

Role required:

## About this task

Export a CSV file of the fields and field options that are defined in your environment. You can then edit the file in a spreadsheet and upload it again with the Matrix Loader, which is useful for configuration management and environment migration.

## Procedure

1.  Choose what you want to export.

    -   To export fields and field options:

        1.  In the Admin navigation pane, click **Fields**. You see a list of all defined fields.
        2.  Optional: Enter a search string, and then press Enter to narrow the list of fields.
        3.  Select **Export**. A message temporarily appears at the bottom of the page.
        4.  Select the notification center in the lower left corner.

            \[Omitted image "cpq-matrix-loader-csv-export-prepared.png"\] Alt text: CSV fields export

        5.  Click **Download** to download the CSV file.

            \[Omitted image "cpq-matrix-loader-csv-export-ready.png"\] Alt text: Notifications screen

        Field options are exported in the same operation as fields. The resulting ZIP file contains the fields CSV file and the field options CSV file.

    -   To export a product picker:

        1.  In ServiceNow CPQ Admin, click **Fields**.
        2.  Click **Product Pickers**.
        3.  Select the product picker that you want to export.
        4.  Click **Export**.

## Result

You have a CSV file of the selected fields, field options, or product picker that you can edit or upload to another environment.

**Related topics**  


[Upload fields and field options with the Matrix Loader](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-upload-fields-and-field-options-with-matrix-loader.md)

[Create a product picker with the Matrix Loader](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-create-a-product-picker-with-matrix-loader.md)

