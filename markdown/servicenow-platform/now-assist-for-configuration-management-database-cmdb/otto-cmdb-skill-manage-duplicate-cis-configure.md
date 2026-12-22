---
title: Configuring the manage duplicate CIs skill
description: Verify the application, roles, and scheduled jobs, and then activate the manage duplicate CIs skill.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-configure.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-24"
reading_time_minutes: 1
keywords: [duplicate CI, manage duplicate CIs, ServiceNow Otto for CMDB, configure]
breadcrumb: [Manage duplicate CIs skill, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configuring the manage duplicate CIs skill

Verify the application, roles, and scheduled jobs, and then activate the manage duplicate CIs skill.

## Prerequisites

Verify the following before you use the manage duplicate CIs skill:

-   ServiceNow Otto for CMDB \[sn\_cmdb\_gen\_ai\] is installed.
-   To run the skill, you must have the sn\_cmdb\_user and cmdb\_dedup\_admin roles. To activate the skill, you must have the admin role.
-   The scheduled jobs that support the skill are active. For the jobs, see [Manage duplicate CIs skill scheduled jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-scheduled-jobs.md).

## Activation

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

Activate the skill before users can open it in the ServiceNow Otto panel.

## Scheduled jobs

Three scheduled jobs prepare the de-duplication data that the skill reads. For the jobs and their default state, see [Manage duplicate CIs skill scheduled jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-scheduled-jobs.md).

For steps to enable each job, see [Components installed for duplicate CI remediation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/components-installed-with-dup-ci.md), [Components installed with CMDB Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/installed-with-cmdb-workspace.md), and [Enable and configure a CMDB Health Dashboard job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/t_EnableCMDBHealthDashboardJob.md).

