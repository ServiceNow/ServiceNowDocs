---
title: Sync definitions
description: Enable definition synchronization and push new, customized, or overridden definitions from a development instance to production.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/sync-new-customized-overridden-defs.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Definitions integration, Scan Engine integrations, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Sync definitions

Enable definition synchronization and push new, customized, or overridden definitions from a development instance to production.

## Before you begin

Role required: Scan Engine Admin \(sn\_se.scan\_engine\_admin\).

## Procedure

1.  Enable definition synchronization
2.  Navigate to **ALL** &gt; **Impact** &gt; **Configuration** &gt; **Scan Engine Properties**.

3.  On the **Definitions** properties tab, ensure **Enable definition synchronization** is active.

4.  Sync a definition
5.  Navigate to **ALL** &gt; **Impact** &gt; **Definitions** and open the definition to sync.

6.  Select the appropriate sync action.

    Before the sync writes anything to the target instance, the definition versions on the source and target instances are compared. If the versions match, the sync runs as usual.

    |Action|Result|
    |------|------|
    |**Sync Definition**|Syncs the definition with a sync note.|
    |**Delete and Sync**|Deletes the definition on the target instance and propagates the current version.|


## Result

The definition is pushed to the production instance.

-   To bulk sync multiple definitions, select the checkbox for each definition in the Definitions list view, then select **Sync Definition** or **Delete and Sync** from the actions menu.
-   If the definition versions on the source and target instances don't match, the sync is before anything is written to the target instance. The error names the source version, the target version, and the incompatible fields.
-   A sync will not drop a definition field without showing an error.
-   To resolve a version mismatch, up date your instances to match.

**Parent Topic:**[Definitions integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/definitions-integrations.md)

