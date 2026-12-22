---
title: Run scheduled imports
description: A scheduled import allows administrators to import data on a regular schedule. Run import operations on a daily, weekly, or monthly basis based on your business requirements. Scheduled import runs a datasource similar to how a scheduler job runs the script.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/run-scheduled-imports.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 1
breadcrumb: [Import data using FTP server, Procurement File Transfer Framework, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Run scheduled imports

A scheduled import allows administrators to import data on a regular schedule. Run import operations on a daily, weekly, or monthly basis based on your business requirements. Scheduled import runs a datasource similar to how a scheduler job runs the script.

## Before you begin

Role required: import\_scheduler, import\_admin, or admin

## About this task

Six scheduled imports ship with the application. Each one is tied to a data source.

|Scheduled import|Data source|
|----------------|-----------|
|Example File Based Catalog Import|Spend FTP Catalog Import|
|Example File Based Price Import|Spend FTP Price Import|
|Example File Based Product Availability Import|Spend FTP Product Availability Import|
|Example File Based Order Acknowledgement Import|Spend FTP Order Acknowledgement Import|
|Example File Based Shipment Import|Spend FTP Shipment Import|
|Example File Based Invoice Import|Spend FTP Invoice Import|

The scheduled imports ship inactive with a **Daily** run. Open the one that you need, set a run time, select **Active**, and save the record before you run it.

## Procedure

1.  Navigate to **All** &gt; **System Import Sets** &gt; **Administration** &gt; **** &gt; **Scheduled Imports**.

    A list of available scheduled imports appears with Run, Data source, Active, and Updated information.

2.  Select **Example File Based Catalog Import**

    \[Omitted image "spo-run-scheduled-import.png"\] Alt text: The Example File Based Catalog Import form.

3.  Follow the steps for [data import](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/integrate-applications/t_ScheduleADataImport.md).


## What to do next

-   You can verify the data transfer records from **Procurement Integrations** &gt; **Catalog** &gt; **FTP Catalog Imports**. You can see all the data as one single payload content. See Payloads for more information.
-   The same record is then transformed and available from **Procurement Integrations** &gt; **Catalog** &gt; **Catalog Imports**.
-   For the other record types, open the matching module under **Procurement Integrations**: **FTP Order Acknowledgements**, **FTP Shipment Imports**, or **FTP Invoice Imports**. Price and availability files appear with the catalog imports.

**Parent Topic:**[Import data using FTP server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/ftp-data-import.md)

