---
title: Activate ERP skills
description: Activate the ERP data discovery and ERP data query skills in Otto admin so that users can use them, and deactivate a skill if necessary.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/erp-integration-framework/erpc-activate-and-manage-erp-skills.html
release: brazil
product: ERP Integration Framework
classification: erp-integration-framework
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [erp, zero, copy, connector, ai, otto, skill, activate, deactivate, data discovery, data query]
breadcrumb: [Configuring, Zero Copy Connector for ERP, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Activate ERP skills

Activate the ERP data discovery and ERP data query skills in Otto admin so that users can use them, and deactivate a skill if necessary.

## Before you begin

Role required: admin

The ServiceNow Otto for Zero Copy Connector plugin is installed. For more information, see [Install the ServiceNow Otto for Zero Copy Connector plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-install-the-erp-ai-plugin.md).

## About this task

The ServiceNow Otto for Zero Copy Connector plugin includes the following skills:

-   [ERP data discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-query-sap-data-with-erp-data-discovery.md)
-   [ERP data query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-identify-sap-objects-with-erp-data-query.md)

Both skills are inactive by default. Activate each skill that you want users to use.

For more information about managing skills, see [Overview tab in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-now-assist.md).

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills** &gt; **Data and Analytics** &gt; **Analytics**.

    The ERP data discovery and ERP data query skills appear in the list.

2.  To activate a skill, select **Turn on**.

    Repeat this step for each skill that you want users to use.

3.  To deactivate a skill, select the options icon and select **Deactivate**.

    \[Omitted image "erpc-deactivate-ai-skill.png"\] Alt text: Select the options and then select deactivate.


## What to do next

Configure the skills by following the steps in [Prepare ServiceNow Otto for agentic workflows and AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erpc-prepare-otto-for-erp-agentic-workflows.md).

**Parent Topic:**[Configuring Zero Copy Connector for ERP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/erp-integration-framework/erp-integration-configuration-overview.md)

