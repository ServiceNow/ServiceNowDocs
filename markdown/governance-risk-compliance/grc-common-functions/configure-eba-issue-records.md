---
title: Enable entity-based access restrictions on an issue record
description: Enable entity-based access restriction in individual issue records to scope access only to the linked entity users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/configure-eba-issue-records.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-11-10"
reading_time_minutes: 1
keywords: [entity-based access, issue, access restriction]
breadcrumb: [Manage Entity Based Access, Entity Based Access, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Enable entity-based access restrictions on an issue record

Enable entity-based access restriction in individual issue records to scope access only to the linked entity users.

## Before you begin

The issue must be linked to an entity, and at least one linked entity must have an active entity-based access configuration. For steps, see [Configure access to an entity's related records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-an-entity-access-configuration.md).

Role required: sn\_grc\_ent\_access.admin and sn\_grc.eba\_restriction\_field\_editor

## About this task

The Entity based access restriction field is available only on the Issue form. For all other records, you must configure a bulk access update to enable an entity-based access restriction.

## Procedure

1.  Navigate to **Workspaces**, and select your desired workspace.

2.  Select the List icon \[Omitted image "ListsIcon.jpg"\] Alt text:.

3.  In the **Lists** tab, select **Issues**.

4.  Open the issue to restrict its access to a linked entity.

5.  In the Details tab, navigate to **Access settings** and select the **Entity based access restriction** option.

6.  To apply the restriction, select **Save**.

    The restriction is applied to the issue. Secondary records, such as remeditation tasks, also inherit the restriction.


**Parent Topic:**[Managing Entity Based Access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/using-entity-based-access.md)

