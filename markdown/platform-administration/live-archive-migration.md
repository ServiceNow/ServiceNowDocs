---
title: Live Archive migration
description: After you install Live Archive, it converts your existing archive tables to columnar format, one table at a time, and moves eligible data to object storage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/live-archive-migration.html
release: australia
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 3
keywords: [Live Archive migration]
breadcrumb: [Explore, Data Management, Tables and data, Configure core features, Administer the ServiceNow AI Platform]
---

# Live Archive migration

After you install Live Archive, it converts your existing archive tables to columnar format, one table at a time, and moves eligible data to object storage.

## What happens during migration

When you install Live Archive, your archive tables, named with the `ar_` prefix, exist as ordinary row-store tables. Migration converts them one at a time. For each eligible table, the system copies the rows into a new columnar table in the background, and then swaps that table into place under the original name.

You end with one `ar_` table for each original table, with the same name and the same fields. No second copy exists to manage, and no application or report needs to change.

Archive rules pause while migration runs. The duration grows with the size of your archive.

## How a migrated table is stored

After migration, only one table exists for each archive. Applications, scripts, reports, and users query the `ar_` table, such as `ar_incident`, exactly as before. None of them needs to track where the data is physically stored.

Behind that table, Live Archive stores the data in chunks. A subset of the chunks stays on primary database storage, and a background process moves the rest to object storage. Live Archive tracks where each chunk lives. When a query arrives, it reads the chunks it needs from wherever they are and returns a single result.

The size threshold system property decides which tables are eligible for object storage, and Live Archive determines which chunks within those tables move.

## How long threshold changes take

The **Archive Columnar Storage Migration Orchestration Trigger** scheduled job determines which tables to migrate. It runs hourly while a migration is active. When no table qualifies, the job switches to a monthly schedule, so that tables that grow past the threshold later are still picked up.

If you install the plugin while the threshold is high and then lower the value, the system might not check your tables again for up to a month. To avoid the delay, set the system properties before you install. For more information, see [Install Live Archive](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/install-data-archiving-plugin.md).

If you have already installed the plugin, run the job manually. Open the **Archive Columnar Storage Migration Orchestration Trigger** record in the sys\_trigger table and run it manually.

Set the threshold with your largest table sizes in mind. Check the **Object Storage** tile in the Data Management Console the next day.

## Retain references requirement

A retained reference means that when a record is archived, its reference fields keep the original sys\_id of the record they point to. Without it, the archive stores only the display value, which is a text label. Live Archive requires retained references for these reasons:

-   Archive rules that use conditions need real identifiers to evaluate.
-   Archived records must restore with their relationships intact.
-   Migration needs a complete and consistent set of references before it converts a table to columnar form.

Live Archive doesn't migrate a table whose rule doesn't retain references. It logs the message `Skipping columnar migration for <table>: archive table does not retain references` in the instance node log, which you can view in the System Log \[syslog\] table, and leaves the table as it is.

**Retain references** is turned off by default when you create an archive rule. Archive rules that ship with applications might have it turned on or off, so check the setting on each rule whose table you want to migrate. Turn it on only for the archive rules whose tables you want to migrate to columnar storage. After a table migrates, you can't change its **Retain references** setting.

If you already have archived data without retained references, turn on **Retain references** for the rule. The platform then reprocesses the existing archived records for that table and copies real references in. Reprocessing can take several days on a large table, so allow time before the migration job runs again. Reprocessing queries the archive table, so schedule it for a quiet period.

**Warning:** Don't run the background script in [Migrating non-reference fields to reference fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/archive-reference-migration.md) for tables that you plan to migrate to Live Archive.

## Entitlement and migration

An instance that has the plugin but not the RaptorDB Professional v2 feature set installs normally and then migrates nothing. The instance node log, which you can view in the System Log \[syslog\] table, reports `Columnar migration is not enabled`.

For installation requirements and steps, see [Install Live Archive](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/install-data-archiving-plugin.md).

