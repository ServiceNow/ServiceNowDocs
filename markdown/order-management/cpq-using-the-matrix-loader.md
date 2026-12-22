---
title: Configure the Matrix Loader
description: Use the Matrix Loader to efficiently add, edit, and migrate fields, field options, rules, and layouts in ServiceNow CPQ. Upload CSV files, validate configurations, and streamline bulk updates or environment migrations with error-handling and verification support.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/cpq-using-the-matrix-loader.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Matrix Loader

Use the Matrix Loader to efficiently add, edit, and migrate fields, field options, rules, and layouts in ServiceNow CPQ. Upload CSV files, validate configurations, and streamline bulk updates or environment migrations with error-handling and verification support.

The Matrix Loader is the most efficient means of adding and editing fields, field options, rules, and layouts, particularly when the number of elements gets large. When using the Matrix Loader, administrators define their configuration elements in a spreadsheet file. This spreadsheet artifact provides a backup of data in ServiceNow CPQ; it also facilitates fast test-to-production migration processes.

Here is a quick tutorial on how to use the Matrix Loader.

1.  Click **Matrix Loader** in the navigation pane.

    \[Omitted image "cpq-matrix-loader.png"\] Alt text: Menu

2.  On the page that opens, export sample files in the upload formats that are accepted by the Matrix Loader: fields, field options, rules, and tables. Each sample file demonstrates a broad range of the features of the upload format.

    \[Omitted image "cpq-matrix-loader-tutorial-sample-files.png"\] Alt text: Sample files

3.  Drag, or use the file browser to select the CSV files you intend to upload.

    \[Omitted image "cpq-matrix-loader-tutorial-choose-files.png"\] Alt text: Drag and drop or use the file browser to select the CSV files

    We discuss the formats of these CSV files in the following articles:

    -   [Matrix Loader CSV fields and field options upload and export](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/cpq-matrix-loader-csv-fields-and-field-options-upload-and-export.md)
    -   [Matrix Loader: CSV rules upload](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/matrix_loader_csv_rules_upload.md)
    -   [Matrix Loader: CSV table upload](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/cpq-matrix-loader-csv-table-upload.md)
    Queued files are displayed. If necessary, add more files or delete files, and then click **Next**.\[Omitted image "cpq-matrix-loader-tutorial-choose-files-selected-files-shown.png"\] Alt text: Import

4.  The Matrix Loader guesses at the contents of each file according to keywords in the file titles. Confirm that the Matrix Loader guessed the upload file types correctly. If necessary, make corrections.

    The Matrix Loader performs the uploads in the sequence necessary to ensure all elements are uploaded correctly. Click **Import**.

    \[Omitted image "cpq-matrix-loader-tutorial-confirm-type.png"\] Alt text: Import user interface

5.  Confirm that all the uploads succeeded. Most errors originate in a mistake or mismatch in an upload file. When all uploads have succeeded, click **Continue**.\[Omitted image "cpq-matrix-loader-tutorial-import-files.png"\] Alt text: Import files
6.  In the appropriate administration areas \(fields and rules, if you uploaded these ﬁles\), check and confirm the elements that were created as a result of this Matrix Loader upload.

**Related topics**  


[Matrix Loader](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/order-management/matrix_loader_table_of_contents.md)

