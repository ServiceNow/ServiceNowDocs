---
title: Migration of search configurations from ITSM Agent Workspace to Service Operations Workspace for ITSM
description: Migration of the search configuration from ITSM Agent Workspace to Service Operations Workspace \(SOW\) includes identifying the eligible form header records and the migration process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/search-config-migration-itsm-aw-sow.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Configure and customize the migration to SOW, Migrate from ITSM Agent Workspace to Service Operations Workspace for ITSM, Migration from ITSM Agent Workspace to Service Operations Workspace for ITSM, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Migration of search configurations from ITSM Agent Workspace to Service Operations Workspace for ITSM

Migration of the search configuration from ITSM Agent Workspace to Service Operations Workspace \(SOW\) includes identifying the eligible form header records and the migration process.

## How the migration utility identifies search configuration for migration

The migration utility in SOW identifies the eligible set of search configuration records to be migrated based on the following sequence:

1.  Filters the application search sources records \(sys\_search\_source\) that are mapped to ITSM Agent Workspace master config record using the m2m\_search\_context\_config\_search\_source table.
2.  Checks the application search sources that are mapped to SOW context config record.
3.  Searches each filtered record that is mapped to ITSM Agent Workspace master config record and checks if that record is not mapped to SOW context config record to identify the search sources which are unique to ITSM Agent Workspace only and not mapped to SOW context config record.
4.  For all those unique search records that are mapped to ITSM Agent Workspace, the SOW migration utility creates similar mapping to SOW context config record at m2m\_search\_context\_config\_search\_source table.
5.  If common search sources mapped between ITSM Agent Workspace and SOW are found and the order of the mapping differs in SOW from ITSM Agent Workspace, the SOW migration utility updates the order from ITSM Agent Workspace mapping to SOW mapping.
6.  Migrates the values of ITSM Agent Workspace search view config record to SOW search view config record.
7.  When both the search view config and the search sources are mapped to SOW from ITSM Agent Workspace, the SOW migration utility updates the **globalSearchDataConfigIdSOW** page property to reflect SOW context config record available in the base system.

## How the migration works

The SOW migration utility uses the following sequence to migrate the search configuration records from ITSM Agent Workspace to SOW:

1.  Searches the reference record for Global Search Data Config and Global Search View Config using the sys\_aw\_master\_config table in ITSM Agent Workspace.
2.  Determines the Search engine type in the Global Search Data Config record. If the search engine is zing then migration proceeds. Else, the migration process stops.
3.  Using the Global Search Data Config record, the migration utility runs a query on the Application Search Sources \(m2m\_search\_context\_config\_search\_source\) table to retrieve all the search sources.
4.  Using the SOW search context config available in the base system, the migration utility runs a query on the Application Search Sources \(m2m\_search\_context\_config\_search\_source\) table to retrieve all the search sources.

    The SOW search context config exists as a record in the sys\_search\_context\_config table and sys\_id can be found at SOW page property called **globalSearchDataConfigId**.

5.  Compares the search sources by executing a query on the Application Search Sources \(m2m\_search\_context\_config\_search\_source\) table using Global Search Data Config record \(ITSM Agent Workspace search sources\) and SOW search context config record \(SOW search sources\), to find unique search sources mapped to ITSM Agent Workspace but not SOW.
6.  If the order value of a SOW search source is different than the order value of the ITSM Agent Workspace search source at the Application Search Sources table, the SOW migration utility updates the SOW search source with the same order value as mapped in ITSM Agent Workspace.
7.  Creates a record in the Application Search Sources \(m2m\_search\_context\_config\_search\_source\) table with SOW context config record that is available in the base system and searches the unique sources that are found by comparing the ITSM Agent Workspace search sources and SOW search sources.
8.  Opens the Global Search View Config reference record that is retrieved using the sys\_aw\_master\_config table in ITSM Agent Workspace and copies all the values to SOW view config record \(SOW page property with name global\_search\_configurations\). The SOW view config record is available in the base system.
9.  Updates the SOW page property **globalSearchDataConfigId** to have the base system SOW context config record.

-   **[Perform post-migration tasks for search configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/verify-migration-status-search-config.md)**  
Verify that the search configurations in Service Operations Workspace \(SOW\) are consistent with the search configurations in ITSM Agent Workspace \(ITSM AW\) and are ready for use in SOW. You can update the migrated search configurations settings in SOW based on your requirements.

**Parent Topic:**[Migration of ITSM Agent workspace configurations to SOW for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/configurations-and-customizations-from-itsm-aw-sow-itsm.md)

**Related topics**  


[Migration of UI actions and layouts from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Ribbons migration from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Migration of view rules from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[New record menu items migration from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Migration of highlighted fields in lists and forms from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[List actions migration from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[List categories and modules migration from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Migration of form headers from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Migration of Agent assist from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Migration of Related list declarative actions from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

[Migration of field decorators from ITSM Agent Workspace to Service Operations Workspace for ITSM]()

