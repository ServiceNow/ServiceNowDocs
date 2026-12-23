---
title: Define agile structure in EAP
description: Add organizational entities and teams to an Enterprise Agile Planning \(EAP\) configuration so that users can plan work for them in the EAP Backlog and Planning Board.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-business-management/enterprise-agile-planning/define-agile-structure-in-eap.html
release: zurich
product: Enterprise Agile Planning
classification: enterprise-agile-planning
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure, Enterprise Agile Planning, Strategic Planning, Strategic Portfolio Management]
---

# Define agile structure in EAP

Add organizational entities and teams to an Enterprise Agile Planning \(EAP\) configuration so that users can plan work for them in the EAP Backlog and Planning Board.

## Before you begin

[Activate an EAP configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/enterprise-agile-planning/activate-eap-configuration.md).

Ensure that **Application Scope** of your ServiceNow instance is set to **Strategic Planning**.

Role required: sn\_apw\_advanced.eap\_admin

## About this task

\[Omitted video\] Description: Define your Agile team structure in Enterprise Agile Planning.

Based on your configuration, add entities such as Portfolios, Solutions Trains, ARTs, and Agile Teams to different team levels of the configuration.

**Note:** This task is explained using **Full Configuration** as an example. Use these steps as guidance to add entities and teams to any other configuration in EAP.

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace**.

2.  From the **Settings** menu, select **Enterprise Agile Planning** &gt; **Agile structure**.

3.  Add a Portfolio by selecting the + icon \(\[Omitted image "eap-add-icon.png"\] Alt text: Add icon.\) next to the configuration name.

    1.  On the SAFe Portfolio form, fill in details such as name, description and parent portfolio.

    2.  Select **Submit**.

    3.  Repeat the action to add as many portfolios as you need.

4.  Repeat this action to add other entities to a Portfolio.

    -   To a portfolio, add Solution Trains.
    -   To a Solution Train, add Agile Release Trains \(ART\).
    -   To an ART, add Agile Teams.

        The teams that you add as Agile Teams must be groups of the type **Agile Team**. If you need new teams or cannot find any existing teams, contact your admin.If you have the sn\_apw\_advanced.eap\_admin role, you can create a group by navigating to **All** &gt; **Strategic Planning** &gt; **Enterprise Agile Planning** &gt; **Create Agile Group**, entering a name, and selecting **Submit**. If you don't have that role, or you can't find existing teams, contact your admin. For more information, see [Assignment groups in Agile Development 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/agile-development/manage-groups-agile-dev.md).


