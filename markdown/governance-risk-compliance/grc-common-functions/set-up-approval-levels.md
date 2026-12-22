---
title: Assign approval level for approval configuration record
description: Assign one or more approval levels for the approval configuration record to support each step of approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/set-up-approval-levels.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 1
breadcrumb: [Approver Configurator for setting up approvals, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Assign approval level for approval configuration record

Assign one or more approval levels for the approval configuration record to support each step of approval.

## Before you begin

Role required: sn\_grc\_appr.admin

## About this task

An approval level represents one stage of approval in an approval configuration. The approvers for a level come from the approval rules that you add to that level. The levels are processed in ascending order, so that the approvers at level 1 respond before the approvers at level 2.

## Procedure

1.  Navigate to **All** &gt; **Assignment and Approval Configurations** &gt; **Approval Configurations**.

2.  Select an approval configuration record.

3.  To add an approval level, select **New** in the Approval Levels section.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the approval level. For example, Level 1.|
    |Level|Stage of approval, from 1 through 10. You can set up a maximum of 10 approval levels for an approval configuration.|

    **Note:** You cannot have more than one approval level for an approval configuration with the same level.

5.  Select **Submit**.


## Result

The approval level is added to the Approval Levels section of the approval configuration record. Approvals are then requested one level at a time, in ascending order.

## What to do next

Set up at least one approval rule for each approval level to define who approves at that level. A level that has no active approval rule resolves to no approvers, and approvals aren't requested for that level or for any level after it. For more information, see [Set up an approval rule for the approval level](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/set-up-approval-rules.md).

**Parent Topic:**[Using Approver Configurator for setting up approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/approval-configuration.md)

