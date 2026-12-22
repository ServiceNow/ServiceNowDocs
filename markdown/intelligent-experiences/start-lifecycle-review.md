---
title: Start an onboarding review
description: Start the onboarding playbook for a managed AI asset that has no onboarding review, so that governance tasks are created for the asset.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/start-lifecycle-review.html
release: brazil
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 2
keywords: [lifecycle review, onboarding review, onboarding, managed asset]
breadcrumb: [Managing your AI asset lifecycle, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Start an onboarding review

Start the onboarding playbook for a managed AI asset that has no onboarding review, so that governance tasks are created for the asset.

## Before you begin

The AI asset must be managed, and the **Managed by** field must be filled in. You can't start the review without it. To move an unmanaged asset to managed, see [Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-asset-to-managed-from-record.md) or [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md).

Role required: AI steward \[sn\_ai\_governance.ai\_steward\]

## About this task

An onboarding review starts the onboarding playbook for a managed asset. The playbook creates the tasks that you complete before the asset can move from the **Onboard** phase to **Maintain**.

## Procedure

1.  Open the AI asset record.

    To open the record, see [Managing AI asset details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-ai-asset-details.md).

2.  Start the review.

    -   On the **Actions** menu, select **Start lifecycle review**.
    -   On the **Lifecycle** tab, in the **Onboard** phase, select **Start review**.
    The **Start AI steward review?** dialog box opens.

3.  In the **Managed by** field, search for and select the user to assign the lifecycle review to.

4.  Select **Start review**.

    The onboarding playbook starts. The **Lifecycle** tab shows the **Onboard**, **Maintain**, and **Retire** phases. The **Maintain** and **Retire** phases are disabled until onboarding is complete.


## Result

The **Onboard** phase shows the playbook and its tasks. To complete the tasks and move the asset through onboarding, see [Complete a lifecycle task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ac-complete-lifecycle-task.md).

**Parent Topic:**[Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md)

