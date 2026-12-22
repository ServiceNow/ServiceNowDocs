---
title: Live Archive with RaptorDB Professional V2
description: Live Archive \(formerly Data Archiving\) moves records and attachments to object storage, freeing up space in the primary database while keeping data accessible for compliance and reporting.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/data-archiving-with-raptordb-professional-v2.html
release: australia
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 5
breadcrumb: [Explore, Data Management, Tables and data, Configure core features, Administer the ServiceNow AI Platform]
---

# Live Archive with RaptorDB Professional V2

Live Archive \(formerly Data Archiving\) moves records and attachments to object storage, freeing up space in the primary database while keeping data accessible for compliance and reporting.

\[Omitted video\] Description: Live Archive overview video covering what Live Archive is and how to install it.

Live Archive requires RaptorDB Professional V2. To upgrade, contact your account representative.For details on what happens after you install, see [Live Archive migration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/live-archive-migration.md).

Live Archive uses object storage hosted by ServiceNow, so it is available on ServiceNow hosted instances only. Your object storage allocation is 50 TB per licensed account, shared across your instances.

## Key benefits

-   Stores data in a compressed columnar format, freeing up primary storage.
-   Offloads archive tables to object storage across two datacenters, keeping records searchable, reportable, and restorable.
-   Improves query performance on active data by reducing the primary database size.
-   Reuses existing archive rules that retain references, without requiring other changes.
-   Retains closed records for compliance and audit purposes.
-   Provides scalable storage capacity for larger archives without impacting primary database performance.
-   Applies the same security controls, ACLs, and role-based access to archived records as to live records.
-   Enables you to monitor live and archive table volumes in the Data Management Console.

## Live Archive architecture

Live Archive extends the existing archive rules framework. When records match the archive rule conditions, they move from primary tables to archive tables.

\[Omitted image "s3-facade-data-archiving.png"\] Alt text: Live Archive routes archived data through the S3 facade.

-   **S3 facade**

    To keep archived data accessible even if a datacenter is unavailable, Live Archive uses an S3 facade, which is a communication layer between RaptorDB Professional and object storage. It handles authentication, routing, and resilience.

    Live Archive automatically creates two S3 facade endpoints, one per datacenter in your instance's datacenter pair. The S3 facade is verified during Live Archive installation.

    Live Archive writes each object to both datacenters before it marks the write complete. This dual write avoids the replication lag that would otherwise affect large archives, and losing one datacenter does not lose data. For reads, the instance tries the nearer endpoint first and falls back to the other, retrying for up to 10 seconds before a query fails.

    If one endpoint is down, access to offloaded tables is slower but stays available, and new data stops offloading until the endpoint returns. If both endpoints are down, offloaded tables are unavailable. Tables that never moved to object storage are unaffected in every case.

-   **Archive rules**

    Use archive rules to define which records should be archived. Time-based conditions are common. For example, to archive incidents closed more than two years ago. However, any field-based condition is supported.

    Existing archive rules continue to run on their normal schedule, every 60 minutes by default, provided they retain references. For guidance on creating and managing archive rules, see [Create an archive rule in Core UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/t_CreateAnArchiveRule.md).

    When an archive rule runs, records and attachments move from live tables to archive tables. A background process then moves the archive table data to object storage.

-   **Retain references**

    Live Archive migrates only archive tables whose rules retain references. A retained reference keeps the original sys\_id of the record that a reference field points to, instead of storing only its display value.

    For more information, see [Live Archive migration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/live-archive-migration.md).

-   **Monitoring storage**

    Track object storage volume in the Data Management Console. Storage stats refresh once daily and reflect compressed sizes.

    Only archive tables at or above the size threshold set in the **com.glide.db.columnar.archive.table\_size\_threshold\_mb** system property move to object storage and appear in the **Object Storage** tile.

-   **Primary database space reclamation**

    Live Archive reclaims space in the primary database in two ways:

    -   It migrates archive tables from row-based to columnar format, and then offloads them to object storage.
    -   It offloads the attachments of archived records to object storage.
    Columnar format compresses archive table data. An optimization process offloads records to object storage, and a vacuum process reclaims the freed space so that the primary database can reuse it for new data.

    Attachments of archived records move from the sys\_attachment\_doc table to the sys\_attachment\_doc\_columnar table, and then offload to object storage. Compaction reclaims the space that they used in sys\_attachment\_doc. Compaction runs automatically for smaller tables, based on system thresholds.

    For large tables, open a support case to schedule a table rebuild that reclaims the space. The sys\_attachment\_doc table is commonly large.

-   **Security**

    Live Archive maintains all ServiceNow AI Platform security controls. ACLs, role-based access, and row-level security apply to archived records the same way as live records. Users without access to live records can't access the corresponding archived records.

    Data is encrypted in transit from your instance to object storage, and at rest in object storage, without additional configuration. The encryption key rotates daily, and your data is logically separated from data that belongs to other customers.


## Querying archived data

Live Archive tables use a columnar format. A row store keeps all the fields of a record together, while a columnar store keeps all the values of each column together. This layout improves the performance of aggregate queries, such as counts, sums, and filters across many records, because the database reads only the columns that a query needs.

A lookup of one individual record, such as a single sys\_id, might take longer than on a row-store table. For the best results, build reports and filters around fields that select groups of records, and pair them with a date range or state.

Live tables don't contain archived rows. A report that needs both current and archived records queries the live table together with its ar\_ table.

## Operating Live Archive

-   The sys\_audit, sys\_attachment, and sys\_journal\_field tables can't be archived directly. Attachments and journal entries move with their parent record.
-   The Archive Log \[sys\_archive\_log\] table is the only restore path for archived records.

    **Warning:** Don't delete entries from the Archive Log \[sys\_archive\_log\] table. Without them, you can't restore the archived records.

-   Instance clones exclude Live Archive columnar archive data. Archived data already on the target instance stays in place. To use Live Archive on the clone, repeat the Live Archive setup on it.

**Related topics**  


[Live Archive migration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/live-archive-migration.md)

[Install Live Archive](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/install-data-archiving-plugin.md)

