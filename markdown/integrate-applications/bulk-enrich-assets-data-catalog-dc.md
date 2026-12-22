---
title: Bulk-enrich assets from the Data Catalog
description: Select specific assets directly from the Data Catalog page and submit them for bulk enrichment by AI agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/bulk-enrich-assets-data-catalog-dc.html
release: brazil
topic_type: task
last_updated: "2026-09-17"
reading_time_minutes: 1
keywords: [bulk enrichment, Data Catalog, AI metadata, data steward]
breadcrumb: [Enriching data assets with AI, Metadata enrichment with ServiceNow Otto, Data Catalog, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Bulk-enrich assets from the Data Catalog

Select specific assets directly from the Data Catalog page and submit them for bulk enrichment by AI agents.

## Before you begin

Role required: df\_data\_steward, now\_assist\_panel\_user, and wdf\_operator

## Procedure

1.  Navigate to **All** &gt; **Workflow Data Fabric** &gt; **Workflow Data Fabric Home**.

2.  In the left sidebar, select the Data Catalog icon.

3.  Open the three-dot menu and select **Bulk Enrich Assets**.

4.  Select data assets to bulk enrich.

    1.  In the asset-selection view, search, filter, or browse to narrow down the assets to enrich.

    2.  Use the **Add all** button to select all data assets, or select **Add** next to each asset to select them individually.

    \[Omitted image "dc-bulk-enrich-ai-select-assets.png"\] Alt text: Asset selection view for bulk enrichment

5.  Confirm the selection.


## Result

Workflow Data Fabric creates the job and shows a selection-completion screen with a job ID, plus links to monitor progress and open the review workspace. See [Monitor an enrichment job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/monitor-enrichment-job-dc.md).

\[Omitted image "dc-bulk-enrich-ai-submitted.png"\] Alt text: Enrichment job submitted confirmation screen showing job ID and links

**Parent Topic:**[Enriching data assets with AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/enrich-data-assets-ai-dc.md)

