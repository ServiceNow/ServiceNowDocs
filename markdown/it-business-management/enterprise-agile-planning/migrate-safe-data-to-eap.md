---
title: Start migration of SAFe data to EAP
description: Submit a SAFe-EAP migration request and start the migration of data between the tables of Scaled Agile Framework and Enterprise Agile Planning.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enterprise-agile-planning/migrate-safe-data-to-eap.html
release: brazil
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Migrate from SAFe, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Start migration of SAFe data to EAP

Submit a SAFe-EAP migration request and start the migration of data between the tables of Scaled Agile Framework and Enterprise Agile Planning.

## Before you begin

Role required: sn\_apw\_advanced.eap\_admin

## About this task

\[Omitted video\] Description: Start data migration of SAFe to EAP.

## Procedure

1.  Navigate to **All** &gt; **Strategic Planning** &gt; **Enterprise Agile Planning** &gt; **SAFe Migration requests**.

2.  Select **New**.

3.  On the form, fill in the fields.

    For field information, see [SAFe-EAP migration request form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/safe-eap-migration-request-form.md).

    **Note:**

    -   Planning intervals, formerly known as program increments, can only be migrated one time per team. Planning intervals falling before the selected date in the migration request and those created after the migration is complete, cannot be migrated through the automated migration \(Guided Setup\).

        For example, submit migration requests in the sequence of PI 1 &gt; PI 2 &gt; PI 3 and so on.

    -   If the composition of a SAFe ART has been changed any time after it is created. In this case, migrate only those PIs that have the current composition of the ART.
    -   For a Portfolio SAFe migration, if a SAFe Epic is associated with SAFe Features but is not linked to any Portfolio. In that case, this Epic is not migrated by the automated migration.
    -   Migration can be run multiple times for the same criteria. In such case, any newly created records will be migrated to EAP. Records that were already migrated are skipped and are not updated, so their team, ART, planning interval, and sprint values stay as they were.
    -   Tags and attachments migrate with each story and scrum task. Work notes, comments, and other journal history do not migrate.
    -   If changes are made to already migrated SAFe records, these changes will not be synched with the EAP records.
4.  Select **Submit**.

    **Important:** Submitting the request does not trigger the migration. Open the submitted recorded from the SAFe Migration requests list and select **Start migration**.


## Result

Monitor the progress of data migration:

-   If the migration is successful, the Import Requests related list shows the details of the data migration. These details include failed count, insert count, and total count of records moved from SAFe to EAP.
-   If the migration encounters any error, the Migration Errors related list shows the details of records that failed to migrate from SAFe to EAP.

When the migration finishes, the system fills the **Parent work level 1** through **Parent work level 7** fields for the epics, features, and stories it migrated. The Hierarchy tab then shows the full hierarchy at the ART and team levels. If the system can't fill these fields, it adds an entry to the Migration Errors related list. The migration still completes.

## What to do next

[Add Agile Team type to SAFe groups for EAP migration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enterprise-agile-planning/change-safe-groups-type-to-agile-team.md).

To fill these fields for records from earlier migration requests, open the **Populate parent level data for work item and stories** scheduled job and select **Execute Now**. For large data volumes, use the **Populate parent level data for work item and stories \(Bulk\)** job instead. Switch to the global scope and select **Insert and Stay** first. Test it on a sub-production instance. Running either job also turns on the Hierarchy tab.

