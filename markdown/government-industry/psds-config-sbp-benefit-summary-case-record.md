---
title: Update the Social Benefit Case record and activate the flow
description: Update the Social Benefit Case with the benefit summary information, then save and activate the flow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-benefit-summary-case-record.html
release: brazil
topic_type: task
last_updated: "2026-03-28"
reading_time_minutes: 1
breadcrumb: [Build benefit summary, Configure benefit summary, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Update the Social Benefit Case record and activate the flow

Update the Social Benefit Case with the benefit summary information, then save and activate the flow.

## Before you begin

Role required: admin

## Procedure

1.  Select **Update Social Benefit Case Record** and review the following values:

    |Field|Value|
    |-----|-----|
    |Action|Update Record|
    |Record|Trigger - Record Updated &gt; Social Benefit Case Record|
    |Table|Social Benefit Case \[sn\_gsm\_social\_benefits\_case\]|
    |Fields|Flow Variables &gt; BenefitSummaryJson|

2.  Select **Done**, then select **Save**.

3.  Select **Activate**.

4.  In the confirmation dialog, select **Activate**.

    A sidebar modal should indicate whether the flow was activated successfully.


## Result

The Benefit Summary Calculation flow is now active.

