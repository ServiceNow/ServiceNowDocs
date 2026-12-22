---
title: Install ServiceNow Otto for CMDB
description: Install the ServiceNow Otto for CMDB application and then activate the AI agents, agentic workflows, and skills that you want to use.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-install.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
keywords: [install ServiceNow Otto for CMDB, sn\_cmdb\_gen\_ai, agentic workflows]
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Install ServiceNow Otto for CMDB

Install the ServiceNow Otto for CMDB application and then activate the AI agents, agentic workflows, and skills that you want to use.

## Before you begin

Make sure that you have the required entitlements and that all dependent applications, including ServiceNow Otto AI Agents, are installed on your instance.

Role required: admin

## About this task

The ServiceNow Otto for CMDB application \(sn\_cmdb\_gen\_ai\) requires the CMDB \(com.snc.cmdb\) and CMDB page templates \(com.snc.cmdb.page.templates\) plugins.

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the ServiceNow Otto for CMDB application \(sn\_cmdb\_gen\_ai\) using the filter criteria and search bar.

    You can search for the application by its name or ID. If you can't find the application, you might have to request it from the ServiceNow Store.

3.  Select a version from the list and select **Install**.

    In the Review Installation Details dialog box, any dependencies installed with your application are listed.

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  If demo data is available and you want to install it, select the **Load demo data** check box.

    Demo data are the sample records that describe application features for common use cases. Load the demo data when you first install the application on a development or test instance.

6.  Select **Install**.


## What to do next

Activate the AI agents, agentic workflows, and skills that you want to use. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md) and [Activate a skill in AI Skill Kit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-skill.md).

