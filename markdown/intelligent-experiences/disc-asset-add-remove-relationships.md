---
title: Add or remove related AI assets
description: Keep an AI asset's relationships accurate by adding the assets that it depends on from your AI asset inventory, or by removing relationships that no longer apply.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/disc-asset-add-remove-relationships.html
release: australia
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 2
keywords: [asset relationship map, related AI assets, add from inventory, remove relationship, asset owner]
breadcrumb: [AI asset overview, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Add or remove related AI assets

Keep an AI asset's relationships accurate by adding the assets that it depends on from your AI asset inventory, or by removing relationships that no longer apply.

## Before you begin

Role required: sn\_ai\_asset\_mgmt.ai\_asset\_owner or sn\_ai\_governance.ai\_steward

## About this task

Whether you can change an AI asset's relationships depends on your role and on whether the asset is managed.

-   Users with the sn\_ai\_governance.ai\_steward role can add and remove related assets on both managed and unmanaged AI assets.
-   Users with the sn\_ai\_asset\_mgmt.ai\_asset\_owner role can add and remove related assets only on unmanaged AI assets that they own. On managed assets, and on assets that another owner manages, AI product owners can view relationships but can't change them, and the **Add from inventory** and **Remove** actions don't appear.

Users with the sn\_ai\_asset\_mgmt.ai\_asset\_owner role can't add or remove configuration items, even on assets that they own.

These rules apply to assets that have completed intake.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory**.

2.  Open the AI asset whose relationships you want to change.

3.  Select the **Overview** tab and locate the **Asset relationship map** section.

4.  Select the list view icon on the map toolbar, and then select the category of related asset that you want to change, such as **AI Models** or **Evaluation Datasets**.

5.  Add or remove a related asset.

    -   To add a related asset, select **Add from inventory**, select the check box next to each asset to add, and then select **Add**.
    -   To remove a related asset, select it in the list, and then select **Remove**.
    A confirmation message appears, such as `AI model added to Related assets.` Removing a relationship doesn't delete the related asset, which stays in your AI asset inventory.


## Result

The change is saved, and the related assets list and the asset relationship map show it.

**Parent Topic:**[AI asset overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/reviewing-ai-asset-status.md)

**Related topics**  


[Trace the relationships between AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-asset-trace-relationships.md)

[Managing AI asset details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-ai-asset-details.md)

