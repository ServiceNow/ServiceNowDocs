---
title: Components installed with Customer Dispute Management
description: Activating Customer Dispute Management adds the tables, roles, playbook, flows, and notifications listed here.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/cdm-components-installed.html
release: brazil
topic_type: reference
last_updated: "2026-11-05"
reading_time_minutes: 1
keywords: [customer dispute management, components installed, roles, tables]
breadcrumb: [Reference, Customer Dispute Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Components installed with Customer Dispute Management

Activating Customer Dispute Management adds the tables, roles, playbook, flows, and notifications listed here.

## Tables

<table id="table_cdm_installed_tables"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

CDM Complaint\[sn\_telco\_adr\_mgmt\_complaint\]

</td><td>

Customer disputes. Extends the complaint case table. Create, read, and update access are enabled, and the table is audited.

</td></tr><tr><td>

CDM Regulatory Data\[sn\_telco\_adr\_mgmt\_regulatory\_data\]

</td><td>

Regulatory authorities that disputes can be referred to. Create, read, and update access are enabled, and the table is audited.

</td></tr></tbody>
</table>## Playbook and process components

|Component|Description|
|---------|-----------|
|Customer Dispute Management process definition|The dispute playbook, with the Intake, Investigate, Resolution and dispute analysis, and Closure stages.|
|Activity definitions and playbook renderers|The forms and screens that back each playbook activity, including capture CDM information, lookup record history, analyze linked facts, implement resolution, add resolution notes, and resolution feedback.|
|Flows|Two flows and a record trigger that advance the dispute and send the stage correspondence.|

## Notifications

CDM installs one email notification and one registered event that drive the correspondence sent during the dispute playbook.

**Related topics**  


[Customer Dispute Management data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/cdm-data-model.md)

