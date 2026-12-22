---
title: Confirm access to Settings table
description: As part of the configuration for Language Governance Center, confirm access to the Settings table of Localization Framework.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-workspace/lw-confirm-access-settings-table.html
release: brazil
product: Localization Workspace
classification: localization-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring Localization Workspace, Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Confirm access to Settings table

As part of the configuration for Language Governance Center, confirm access to the Settings table of Localization Framework.

## Before you begin

Localization Framework must be installed. It is included with Language Governance Center if not already installed.

Role required: admin. The Localization admin role \(localization\_admin\) can't complete this procedure.

## About this task

Language Governance Center requires access to a Localization Framework table, Settings \[sn\_lf\_setting\]. The Settings table controls the ability to create and update translation projects. Confirm access using the following procedure.

## Procedure

1.  Navigate to **All** &gt; **System Definitions** &gt; **Tables**.

2.  In the **Name** field, search for `sn_lf_setting`.

3.  In the Table form, select the **Application Access** tab.

4.  Select two check boxes: **Can read**, **Can update**.

5.  Select **Update**.


**Parent Topic:**[Configuring Localization Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/configuring-localization-workspace.md)

