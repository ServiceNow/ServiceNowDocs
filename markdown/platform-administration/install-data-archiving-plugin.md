---
title: Install Live Archive
description: Install Live Archive to archive data in object storage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/install-data-archiving-plugin.html
release: australia
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 4
breadcrumb: [Configure, Data Management, Tables and data, Configure core features, Administer the ServiceNow AI Platform]
---

# Install Live Archive

Install Live Archive to archive data in object storage.

## Before you begin

**Warning:** Don't install Live Archive on a production instance on your own. The production rollout includes manual steps that ServiceNow performs to protect the stability of your instance and its database. Installing without these steps can put your instance and database at risk. Install Live Archive on a non-production instance to evaluate it, and open a support case to plan a production installation.

<table><thead><tr><th>

Requirement

</th><th>

Details

</th></tr></thead><tbody><tr><td>

Entitlement

</td><td>

RaptorDB Professional v2. Required on production instances. Non-production instances don't need the entitlement to install the plugin. If your instances run RaptorDB Professional v1 or RaptorDB Standard, contact your account team to upgrade.

</td></tr><tr><td>

Platform release

</td><td>

Australia Patch 6 or later. The latest Australia patch is recommended.

</td></tr><tr><td>

RaptorDB Professional version

</td><td>

At least version 37.1, including on non-production instances.**Warning:** Earlier versions carry a data integrity risk for columnar tables.

 Ask your account team to confirm your version and to schedule an upgrade if needed.

</td></tr><tr><td>

Archive rules

</td><td>

**Retain references** turned on for each archive rule whose table you want to migrate. Live Archive migrates only archive tables whose rules retain references. The setting is turned off by default when you create an archive rule. Archive rules that ship with applications might have it turned on or off. After a table migrates, you can't change it.

</td></tr><tr><td>

Instance type

</td><td>

ServiceNow hosted instance.

</td></tr><tr><td>

Earlier archive pilot data

</td><td>

If you took part in the earlier Tier 2 archive pilot, restore your pilot data to primary storage before you install. Migration stays blocked until that restore completes. The Tier 2 restore is separate from, and slower than, bulk restore. A large pilot archive can take weeks to restore, so open a support case early to plan it.

</td></tr></tbody>
</table>Role required: admin

## About this task

The following aspects of Live Archive migration apply before installation:

-   Archive rule processing is paused during the migration, so plan installations around any time-sensitive archiving schedules.
-   Existing archived data is converted to columnar storage format.
-   Converted data is moved to object storage as the migration progresses.
-   Archive rule processing is resumed after the migration completes.
-   Migration of your existing archive data starts automatically after installation. Installation needs no downtime.

Migration duration depends on the volume of data in the archive tables. Large archives require longer migration windows. Non-archived data and standard instance operations remain unaffected during the migration.

A threshold change made after installation can take up to a month to apply.

## Procedure

1.  In the System Properties \[sys\_properties\] table, delete the **glide.db.attachment.migration.stop\_job** property if it exists.

    This property holds attachment migration off, and migration can't run while it's present.

    1.  Navigate to **All** and enter `sys_properties.list` in the filter.

    2.  In the **Name** column, search for `glide.db.attachment.migration.stop_job`.

    3.  If the property appears, open it and select **Delete**.

2.  Set the **com.glide.db.columnar.archive.table\_size\_threshold\_mb** system property to the minimum archive table size, in MB, that you want to migrate to object storage.

    The default value is 104857600 \(100 TB\), so installing the plugin doesn't migrate any archive tables until you change the value. Tables below the value stay on primary storage. A lower value migrates more tables, and a higher value migrates fewer.

    -   Use 10240 \(10 GB\) as the starting value. This migrates very large tables and leaves small tables, which gain little, on primary storage.
    -   For a non-production evaluation with modest archive volumes, values between 10 and 100 MB migrate enough data to test.
    RaptorDB Professional reserves roughly 1 GB for each columnar table, even an empty one, so very small tables are better left on primary storage. For more information about both properties, see support knowledge base article [Performance Degradation Caused by Live Archive Plugin \[KB3137341\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3137341).

    1.  In the System Properties list, search the **Name** column for `com.glide.db.columnar.archive.table_size_threshold_mb`, and then open the property.

    2.  In the **Value** field, enter the threshold in MB.

    3.  Select **Update**.

3.  Navigate to **All** &gt; **Application Manager**.

4.  Search for `live archive` and select **Live Archive**.

    The Live Archive plugin \[com.glide.db.columnar.archive\] is automatically downloaded with the product.The search also returns Live Archive Attachments; you don't need to install it separately.

5.  Select **Install** and review the installation instructions.

6.  Select **Install Now**.

    Live Archive also installs Live Archive Attachments, Columnar Table, and S3 Standard Service.

7.  Confirm the installation.

    1.  Select the **Installed** tab.

    2.  In the **Search your licensed applications and plugins** field, enter `Live Archive` and press the Enter key.

    3.  Verify that Live Archive and Live Archive Attachments appear in the results.

8.  Verify that S3 facade endpoints have been created in each datacenter in the instance's datacenter pair.

    1.  Navigate to **All** &gt; **Filter** and search for `sys_service_endpoint_list.do`.

    2.  In the **Name** column, enter `s3_facade`.

    3.  Confirm that the two endpoints are listed, each with **Active** status set to **true**.

    If the endpoints are missing, open a support case before you continue. Nothing can be offloaded without them.

9.  Verify whether a new **Object Storage** tile is available by navigating to **System Data Management** &gt; **Data Management Console** and checking the summary section.

    Storage statistics refresh once a day, so an empty tile on the first day is normal.

    If the tile is still empty after 24 hours, open a support case instead of changing the threshold again.


## Result

Migration of your existing archive data starts automatically. Archive rules pause while migration runs and resume after it completes.

## What to do next

Before you use Live Archive in production, see [Prepare Live Archive for production](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/prepare-live-archive-production.md).

**Parent Topic:**[Configuring Data Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/configuring-data-management.md)

