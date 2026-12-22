---
title: Create a scheduled extraction in Zero Copy Connector for ERP
description: Schedule extraction of information for an ERP \(Enterprise Resource Planning\) extraction table to capture large amounts of data from the ERP system at a regular interval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/erp-integration-framework/erpc-create-a-scheduled-extraction.html
release: australia
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-10-26"
reading_time_minutes: 1
keywords: [erp, canvas, erp canvas, integration, data hub, zero, copy, connector, sap, schedule, extract, interval, data]
breadcrumb: [Data retrieval, Using, Zero Copy Connector for ERP, Workflow Data Fabric]
---

# Create a scheduled extraction in Zero Copy Connector for ERP

Schedule extraction of information for an ERP \(Enterprise Resource Planning\) extraction table to capture large amounts of data from the ERP system at a regular interval.

## Before you begin

**Important:**

If you have existing scheduled extractions and have upgraded to Zurich or Australia, run the **Scheduled Extraction V2 Move** fix script. The script places scheduled extractions in a new table where scheduling is done by the scheduled scripts engine. For detailed steps, see [Run fix scripts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/t_RunFixScripts.md).

You must have a standard or custom ERP extraction table in place to use. For more information, see [Add an ERP extraction table in Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-canvas-add-new-extraction-table.md).

Role required: sn\_erp\_integration.erp\_admin

Users with only the sn\_erp\_integration.erp\_user role can view scheduled extractions, but they can't create, edit, delete, or run them.

This video was recorded in the Zurich release.

\[Omitted video\] Description: Video that shows how to create a scheduled extraction.

## Procedure

1.  Navigate to **All** &gt; **Zero Copy Connector for ERP** &gt; **Zero Copy Connector for ERP Home**.

2.  Open the ERP scheduled extractions page by selecting the scheduled extractions icon \[Omitted image "erpc-scheduled-extractions-icon.png"\] Alt text: in the side panel.

3.  Select the **New** button.

4.  On the form, fill in the fields.

    For a description of the field values, see [Zero Copy Connector for ERP scheduled extraction field descriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-data-hub-scheduled-extraction-field-descriptions.md).

    \[Omitted image "erpc-schedule-extraction-ys2.png"\] Alt text: New scheduled extraction fields.

5.  Select **Save**.

    The scheduled extraction runs on the date and time specified.

6.  To run the extraction immediately, select **Run now** at any time.

    \[Omitted image "erpc-schedule-extraction-run-now-ys2.png"\] Alt text: Scheduled extraction record with run now button highlighted.


## What to do next

Check the executions. After the scheduled job has run, select the **Executions** tab. For details about an extraction, select any line item in the **Extraction table** column.

\[Omitted image "erpc-view-extraction-executions-ys2.png"\] Alt text: ERP scheduled extraction executions list.

**Parent Topic:**[Retrieving data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/erp-integration-framework/erp-retrieving-data.md)

