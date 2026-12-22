---
title: Edit a record after record generator submission
description: Keep a record editable after a playbook record generator creates it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/edit-record-after-record-generator-submission.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: task
last_updated: "2026-09-15"
reading_time_minutes: 1
breadcrumb: [Playbook record generator, Customize Playbook Experience, Playbooks, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Edit a record after record generator submission

Keep a record editable after a playbook record generator creates it.

## Before you begin

Role required: admin

After a record generator activity's form is submitted, the activity's type changes from Record Generator to Record, because it's now associated with the created record. Without an activity action to reopen it, the completed form is set to read-only.

## Procedure

1.  Navigate to **All** &gt; **Process Automation Designer** &gt; **Activity Actions**.

2.  Select **New**.

3.  Set Type to **Server Script**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Applies to|Select Record activities.|
    |State|Select Complete.|
    |Form Fields Required|Enable this option.|
    |Script|Enter `current.update();`|

5.  Select **Submit**.

6.  Add the activity action to the relevant Playbook Experience Action Assignment Map.


## Result

The record created by the record generator remains editable in Complete state.

