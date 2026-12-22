---
title: Configure the Matrix Loader
description: Use the Matrix Loader to efficiently add, edit, and migrate fields, field options, rules, and layouts in ServiceNow CPQ. Upload CSV files, validate configurations, and streamline bulk updates or environment migrations with error-handling and verification support.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-using-the-matrix-loader.html
release: brazil
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Matrix Loader

Use the Matrix Loader to efficiently add, edit, and migrate fields, field options, rules, and layouts in ServiceNow CPQ. Upload CSV files, validate configurations, and streamline bulk updates or environment migrations with error-handling and verification support.

## Before you begin

Role required: None

## About this task

The Matrix Loader is the most efficient means of adding and editing fields, field options, rules, and layouts, particularly when the number of elements gets large. When using the Matrix Loader, you define your configuration elements in a spreadsheet file. This spreadsheet artifact provides a backup of data in ServiceNow CPQ; it also facilitates fast test-to-production migration processes.

## Procedure

1.  In the navigation pane, select **Matrix Loader**.

    \[Omitted image "cpq-matrix-loader.png"\] Alt text: Menu

2.  On the page that opens, export sample files in the upload formats that the Matrix Loader accepts: fields, field options, rules, and tables.

    Each sample file demonstrates a broad range of the features of the upload format.

    \[Omitted image "cpq-matrix-loader-tutorial-sample-files.png"\] Alt text: Sample files

3.  Drag the CSV files that you intend to upload, or select them by using the file browser.

    \[Omitted image "cpq-matrix-loader-tutorial-choose-files.png"\] Alt text: Drag and drop or use the file browser to select the CSV files

    For the formats of these CSV files, see the following topics:

    -   [Export fields, field options, and product pickers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-export-fields-field-options-and-product-pickers.md)
    -   [Matrix Loader: CSV rules upload](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/matrix_loader_csv_rules_upload.md)
    -   [Matrix Loader: CSV table upload](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-matrix-loader-csv-table-upload.md)
    Queued files are displayed.\[Omitted image "cpq-matrix-loader-tutorial-choose-files-selected-files-shown.png"\] Alt text: Import

4.  If necessary, add more files or delete files, and then select **Next**.

5.  Confirm that the Matrix Loader identified the upload file types correctly, and correct any that are wrong.

    The Matrix Loader guesses at the contents of each file according to keywords in the file titles.

    \[Omitted image "cpq-matrix-loader-tutorial-confirm-type.png"\] Alt text: Import user interface

6.  Select **Import**.

    The Matrix Loader performs the uploads in the sequence necessary to ensure all elements are uploaded correctly.

7.  Confirm that all the uploads succeeded, and then select **Continue**.

    Most errors originate in a mistake or mismatch in an upload file.

    \[Omitted image "cpq-matrix-loader-tutorial-import-files.png"\] Alt text: Import files

8.  In the administration areas \(fields and rules, if you uploaded these files\), check and confirm the elements that were created as a result of this Matrix Loader upload.


**Related topics**  


[Matrix Loader](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/matrix_loader_table_of_contents.md)

