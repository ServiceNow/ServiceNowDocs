---
title: Viewing the Cloud asset explorer
description: Cloud asset explorer gives you a single, searchable view of the cloud assets that are discovered across AWS, Azure, GCP, and OCI. See asset counts by provider and category, find a specific asset, and review its details and relationships with other configuration items \(CIs\).Cloud asset explorer gives you a single, searchable view of the cloud assets that are discovered across various cloud providers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/cloud-account-management/viewing-cloud-asset-explorer.html
release: australia
product: Cloud Account Management
classification: cloud-account-management
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [cloud asset explorer, cloud assets, cloud asset overview, cloud asset explorer, monitor cloud assets]
breadcrumb: [Viewing Cloud Account Management dashboards, Use, Cloud Account Management, ITOM Cloud Accelerate, IT Operations Management]
---

# Viewing the Cloud asset explorer

Cloud asset explorer gives you a single, searchable view of the cloud assets that are discovered across AWS, Azure, GCP, and OCI. See asset counts by provider and category, find a specific asset, and review its details and relationships with other configuration items \(CIs\).

## Benefits of Cloud asset explorer

-   Find assets quickly. You can filter by category, subcategory, and provider.
-   See your cloud assets in one place. CIs and their key relationships appear together instead of across multiple CMDB tables.
-   Get ready-made counts. The **Cloud asset overview** page shows the number of assets by category and provider.
-   Control what assets are collected. Only the CI classes that you mark as active are processed.
-   See complete virtual machine details. For virtual machine instances, details such as the service account, logical datacenter, image, hardware, and server are populated.

## Cloud asset overview

The **Cloud asset overview** page shows one tile for each cloud provider, with the number of accounts and the number of assets in the following categories: Compute, Databases, Load balancers and network, and Storage.

You can access the dashboard by navigating to **All** &gt; **Cloud Workspace** &gt; **Monitor and track** &gt; **Cloud asset explorer**.

\[Omitted image "cam-cloud-asset-overview.png"\] Alt text: Cloud asset overview page with a tile for each cloud provider

Select a number against each category in the tiles to view the matching assets. The counts are refreshed every 30 minutes, together with the asset list, and the list includes only the CI classes that are marked active in the `sn_itom_cam_asset_collection_config` table.

**Parent Topic:**[Viewing Cloud Account Management dashboards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/about-cam-dashboard.md)

## Monitor cloud assets with Cloud asset explorer

Cloud asset explorer gives you a single, searchable view of the cloud assets that are discovered across various cloud providers.

### Before you begin

Role required: sn\_itom\_cam.cw\_admin

For the roles that control access to **Cloud asset explorer**, see [Cloud Account Management ACL groups, roles, and responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/cam-acl-groups-and-roles.md).

### About this task

**Cloud asset explorer** has two pages: the **Cloud asset overview** page, which summarizes your assets by provider and category, and the **Cloud assets** page, which lists individual assets that you can filter, sort, group, and open.

### Procedure

1.  Choose which CI classes are collected, and then verify the results after the first run.

    For the steps, see [Configure the Cloud Asset Collection Configs table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/configure-cloud-asset-collection-table.md).

2.  Find, filter, and open individual assets.

    For the steps and for how the asset data is kept up to date, see [Viewing cloud assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/viewing-cloud-assets.md).

3.  If the SecOps integration is configured, review the security findings for each asset.

    For more information, see [Security findings from SecOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/viewing-cloud-assets.md).


If assets are missing or out of date, see [Assets are missing from Cloud asset explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/cloud-asset-collection-table-troubleshooting.md).

