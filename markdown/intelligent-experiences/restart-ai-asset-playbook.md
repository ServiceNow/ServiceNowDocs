---
title: Restart the playbook for an AI asset
description: Restart the lifecycle playbook for an AI asset when its details changed after the playbook's tasks were generated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/restart-ai-asset-playbook.html
release: brazil
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 3
keywords: [AI asset, playbook, lifecycle]
breadcrumb: [Managing your AI asset lifecycle, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Restart the playbook for an AI asset

Restart the lifecycle playbook for an AI asset when its details changed after the playbook's tasks were generated.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

The asset must use the V2 playbook. For information about the playbook, see [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).

## About this task

The playbook restarts automatically when the risk classification of an asset rises to a higher tier. You can also restart it yourself, for example when the asset's use and purpose changed and the tasks that were generated no longer fit.

## Procedure

1.  Open the AI asset record, and then select the **Lifecycle** tab.

2.  Select the **Onboard** phase.

3.  Select **Restart playbook** at the top right of the **Onboard** phase.

4.  Enter the reason for the restart, and then confirm.


## Result

The playbook restarts from the **Assess** phase.

**Parent Topic:**[Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md)

