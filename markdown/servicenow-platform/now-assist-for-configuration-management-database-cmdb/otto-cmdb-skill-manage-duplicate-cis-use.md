---
title: Manage duplicate CIs with Otto
description: Remediate duplicate CIs by using the manage duplicate CIs skill to review root causes of duplication and run de-duplication templates in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-use.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
keywords: [duplicate CI, manage duplicate CIs, ServiceNow Otto for CMDB, de-duplication template]
breadcrumb: [Manage duplicate CIs skill, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Manage duplicate CIs with Otto

Remediate duplicate CIs by using the manage duplicate CIs skill to review root causes of duplication and run de-duplication templates in the ServiceNow Otto panel.

## Before you begin

The manage duplicate CIs skill must be activated, as described in [Configuring the manage duplicate CIs skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis-configure.md).

Role required: sn\_cmdb\_user and cmdb\_dedup\_admin

## Procedure

1.  Select the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] on the banner.

    The ServiceNow Otto panel opens.

2.  In the ServiceNow Otto panel, select **Manage duplicate CIs**, or enter similar text.

    The skill lists the CI classes that have unresolved de-duplication tasks, with the number of tasks for each class, and offers options for remediating duplication. The options adjust as you make selections.

3.  Select one of the actions.

    1.  Review the root causes of duplication.

        The analysis surveys IRE identification rules, including criterion attributes, and discovery sources. The skill groups the causes to suggest related groups of tasks. Use the results to avoid creating more duplicate CIs.

    2.  Preview and apply a de-duplication template.

        1.  Select **Review existing templates**.
        2.  Follow the suggestions to preview the results of applying a template. The skill generates the preview without running the remediation, and you can preview any existing template.
        3.  When the preview shows the result that you want, specify that template and continue the de-duplication process.
        4.  To run the template on every task, select **Run template for all tasks**. To run it on some tasks, select **Select specific tasks** and choose the tasks. The skill adds the tasks to the template and starts a template run, and the response links to the progress of the run.

## What to do next

To start over, select **Reset conversation** in the More menu.

For more information, see [Working in the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-overview.md).

To learn how the identification and reconciliation engine detects duplicate CIs, see [Detecting duplicate CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/id-detect-dup-ci.md). To remediate tasks by using de-duplication templates, see [Duplicate CIs remediation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/de-duplication-tasks.md).

