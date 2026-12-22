---
title: Configure the Cloud Asset Collection Configs table
description: Choose which types of cloud assets, such as virtual machines and databases, are collected for Cloud asset explorer by setting their records to active or inactive in the Cloud Asset Collection Configs table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/cloud-account-management/configure-cloud-asset-collection-table.html
release: australia
product: Cloud Account Management
classification: cloud-account-management
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 3
keywords: [cloud asset collection, asset collection configuration]
breadcrumb: [Configure, Cloud Account Management, ITOM Cloud Accelerate, IT Operations Management]
---

# Configure the Cloud Asset Collection Configs table

Choose which types of cloud assets, such as virtual machines and databases, are collected for Cloud asset explorer by setting their records to active or inactive in the Cloud Asset Collection Configs table.

## Before you begin

-   The cloud CIs must be discovered and stored in the CMDB.
-   The Cloud Workspace plugin `(sn_itom_cam)` must be installed and active on your instance.

Role required: sn\_itom\_cam.cw\_admin

## About this task

Cloud asset explorer builds one list of the cloud configuration items \(CIs\) that are discovered and stored in your CMDB, together with their key relationships. You can filter and search this list by category, subcategory, and provider. Only the CI classes that are marked active in the Cloud Asset Collection Configs table are collected, and the job skips any CI class that isn't active. A scheduled job refreshes the list every 30 minutes. For more information about how the list is kept up to date, see [Viewing cloud assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/viewing-cloud-assets.md).

The Cloud Asset Collection Configs table includes six CI class records. You can't add new records. For descriptions of the table fields, see [Cloud Asset Collection Configs table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/cloud-asset-collection-table.md).

## Procedure

1.  Navigate to **All** &gt; **Cloud Workspace**.

2.  Remove the text in the URL after `*service-now.com/` and enter the table name `sn_itom_cam_asset_collection_config_list.do`.

    The table entries are as follows.

    \[Omitted image "cloud-asset-collection.png"\] Alt text: Cloud Asset Collection Configs

3.  Double-click an entry to update the Active or Comments column, then select the Save icon\[Omitted image "save-icon.png"\] Alt text: Save.

    **Note:** You can stop collecting cloud assets by setting the Active column as false.

4.  Update the **sn\_itom\_cam.cmdb.query.batchsize** system property to set the batch size.

    Navigate to **All** &gt; **System Properties** &gt; **All Properties** to find this property. The default value is 10,000 records per batch. Reduce the batch size if records are missing after the first run. A large batch size can exceed the capacity of the available nodes.

5.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs** and confirm that the **Populate Flat Table With CI Assets Job** scheduled job is active.

    This job runs every 30 minutes.

6.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs** and confirm that the **Populate Asset Summary Table** scheduled job is active.

    This job also runs every 30 minutes and populates the aggregation table that provides the asset counts by category and provider.

7.  Wait for the first run to finish.

    The first run loads all existing CIs. Large CMDB tables can take longer. After the first run, each run picks up only new and changed CIs, and removes CIs that were deleted from the CMDB. For virtual machine instances, each run also retrieves CI relationships to capture relationship changes. Each run handles the CI classes in order. A run is skipped if the previous run is still in progress, and you can check its status in the `sn_itom_cam_subscription_account_batch_job` table.


## Result

After the first run finishes, verify the results in Cloud asset explorer:

-   The Cloud assets page lists assets for each CI class that you marked active. To check the data directly, open the `sn_itom_cam_asset` table.
-   The category, subcategory, and provider filters return results quickly.
-   For virtual machine instances, the service account, logical datacenter, image, hardware, and server fields are filled.
-   The counts by category and provider match the assets in the list.

If an asset is missing from Cloud asset explorer, see [Assets are missing from Cloud asset explorer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/cloud-account-management/cloud-asset-collection-table-troubleshooting.md).

