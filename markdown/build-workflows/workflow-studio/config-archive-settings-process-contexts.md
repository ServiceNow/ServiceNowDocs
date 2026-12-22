---
title: Configure archive settings for process contexts
description: Change the default settings for the automated archiving feature for process contexts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/config-archive-settings-process-contexts.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Archive process contexts, Administering Playbooks, Configure, Playbooks, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure archive settings for process contexts

Change the default settings for the automated archiving feature for process contexts.

## Before you begin

Role required: playbook.admin

If you want to turn off automated archiving instead, see [Turn off automated archiving](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/turn-off-automated-archiving.md).

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  Search for and open the **sn\_pa\_designer.data\_retention\_policy** property.

3.  Select the **here** link in the warning message to edit the record.

4.  Change the **Value** to the number of days a complete or cancelled playbook must be unedited before the context records for it can be archived.

    The default value is 14. If you want context records for executions to be archived as soon as a playbook is complete or cancelled, you can set the value to O. If you want to wait longer before context records can be archived, enter a greater number.

    **Warning:** Changing other fields in this record could potentially break automated archiving.

5.  Select **Update**.

    Your change is saved.


## Change the wait period for automated archival

\[Omitted video\] Description: Configure automated archival

**Parent Topic:**[Archive process contexts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/archive-process-executions.md)

