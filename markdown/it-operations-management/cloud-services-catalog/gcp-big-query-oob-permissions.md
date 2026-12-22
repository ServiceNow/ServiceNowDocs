---
title: Google Cloud Platform \(GCP\) Big Query Out Of Box permissions
description: GCP Big Query Out Of Box catalog items permissions
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-services-catalog/gcp-big-query-oob-permissions.html
release: brazil
product: Cloud Services Catalog
classification: cloud-services-catalog
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [GCP Big Query, Out Of Box Catalogs using Cloud Services Catalog, Cloud Services Catalog, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Google Cloud Platform \(GCP\) Big Query Out Of Box permissions

GCP Big Query Out Of Box catalog items permissions

<table id="table_ug3_wqz_dbc"><thead><tr><th>

Catalog item

</th><th>

Services

</th><th>

Permission

</th></tr></thead><tbody><tr><td rowspan="3">

CSC GCP BigQuery

</td><td>

Provision

</td><td>

-   bigquery.datasets.create
-   bigquery.tables.create
-   storage.objects.get

</td></tr><tr><td>

Pointed discovery

</td><td>

-   bigquery.tables.list
-   bigquery.datasets.get

</td></tr><tr><td>

Deprovision

</td><td>

-   bigquery.tables.delete
-   bigquery.datasets.delete
-   bigquery.routines.delete
-   bigquery.models.delete

</td></tr></tbody>
</table>**Parent Topic:**[Google Cloud Platform \(GCP\) Big Query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-services-catalog/google-cloud-platform-big-query.md)

