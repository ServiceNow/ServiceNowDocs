---
title: Components installed with Language Governance Center \(formerly Localization Workspace\)
description: Several types of components are installed with activation of the Language Governance Center plugin, including tables, user roles, and scheduled jobs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-workspace/lw-components-installed-with.html
release: brazil
product: Localization Workspace
classification: localization-workspace
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Language Governance Center reference, Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Components installed with Language Governance Center \(formerly Localization Workspace\)

Several types of components are installed with activation of the Language Governance Center plugin, including tables, user roles, and scheduled jobs.

## Components from Localization Framework used in Language Governance Center

Language Governance Center builds on functionality from Localization Framework, including tables and roles. Installing Language Governance Center also installs Localization Framework if it isn't already activated. For detailed information see [Components installed with Localization Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/components-installed-with-lf.md).

## Roles installed

For detailed information about roles installed see [Language Governance Center Roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/localization-workspace-roles.md).

## Scheduled jobs installed

<table id="table_ckc_n14_52c"><thead><tr><th>

Scheduled job

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Remove discarded Translation Requests

</td><td>

Runs daily to delete any abandoned translation requests \(translation requests which have been initiated but not updated for 10 days\).

 Archived or saved translation requests aren't removed. \(Saved requests display the Draft state in the My Requests list on the Home screen.\)

</td></tr></tbody>
</table>## Tables installed

<table id="table_ekc_n14_52c"><thead><tr><th>

Table label

</th><th>

Table name

</th></tr></thead><tbody><tr><td>

LW Artifact Configuration

</td><td>

\[sn\_lw\_artifact\_config\]

</td></tr><tr><td>

Glossary Source \(from version 3.0.0\)

</td><td>

\[sn\_lw\_glossary\_source\]

</td></tr><tr><td>

LW Glossary Export Data \(from version 3.1.0\)

</td><td>

\[sn\_lw\_glossary\_export\_data\]

</td></tr><tr><td>

Sn Lw Glossary Import Set \(from version 3.0.0\)

</td><td>

\[sn\_lw\_glossary\_import\_set\]

</td></tr><tr><td>

Glossary Info \(from version 3.0.0\)

</td><td>

\[sn\_lw\_glossary\_info\]

</td></tr><tr><td>

Glossary Items \(from version 4.0\)

</td><td>

\[sn\_lw\_glossary\_item\]

</td></tr><tr><td>

Glossary Translation \(from version 3.0.0\)

</td><td>

\[sn\_lw\_glossary\_translation\]

</td></tr><tr><td>

KB Cache \(from version 4.0\)

</td><td>

\[sn\_lw\_kb\_cache\]

</td></tr><tr><td>

Progress Tracker

</td><td>

\[sn\_lw\_progress\_tracker\]

</td></tr><tr><td>

Rate Change

</td><td>

\[sn\_lw\_rate\_change\]

</td></tr><tr><td>

Translation Item

</td><td>

\[sn\_lw\_trans\_item\]

</td></tr><tr><td>

Translation Item Language

</td><td>

\[sn\_lw\_trans\_item\_language\]

</td></tr><tr><td>

Translation Provider

</td><td>

\[sn\_lw\_trans\_provider\]

</td></tr><tr><td>

Translation Request

</td><td>

\[sn\_lw\_trans\_request\]

</td></tr><tr><td>

Translation Target

</td><td>

\[sn\_lw\_trans\_target\]

</td></tr><tr><td>

Translation Target Group \(from version 2.0.2\)

</td><td>

\[sn\_lw\_target\_group\]

</td></tr><tr><td>

Translation Target Group Info \(from version 2.0.2\)

</td><td>

\[sn\_lw\_target\_group\_info\]

</td></tr></tbody>
</table>**Parent Topic:**[Language Governance Center reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/localization-workspace-reference.md)

**Related topics**  


[Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md)

