---
title: Review duplicate AI assets
description: Keep a single governed record for each AI system by reviewing groups of likely duplicates and confirming which asset is the main one.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/action-performed-on-duplicate-assets.html
release: brazil
topic_type: task
last_updated: "2026-08-03"
reading_time_minutes: 2
keywords: [AI asset deduplication, duplicate assets, AI Inventory, AI stewards]
breadcrumb: [Reviewing duplicate AI assets, Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Review duplicate AI assets

Keep a single governed record for each AI system by reviewing groups of likely duplicates and confirming which asset is the main one.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

AI systems that look alike, such as copies of the same agent, are grouped as likely duplicates. Each group has a main asset, chosen because it's managed or has the richest metadata, and a list of duplicates. When you confirm a group, the duplicates stay in the inventory but point to the main asset, which becomes the asset that's referenced.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory** &gt; **Assets**.

2.  Select the Action icon \(\[Omitted image "aict-action.png"\] Alt text:\), and select **Review duplicates**.

3.  Select a group to expand it.

4.  Review the main asset and its duplicates.

    To compare an asset's details and relationships, select its name. A side panel opens with the asset's details and its relationship map.

5.  Adjust the group before you resolve it.

<table><thead><tr><th align="left" id="d153138e126">

Change

</th><th align="left" id="d153138e129">

Steps

</th></tr></thead><tbody><tr><td id="d153138e135">

**Make a different asset the main asset**

</td><td>

1.  For the duplicate that should be the main asset, select the More actions icon \(\[Omitted image "aict-action.png"\] Alt text:\).
2.  Select **Convert to main asset**.


</td></tr><tr><td id="d153138e161">

**Take an asset out of the group**

</td><td>

1.  For the asset, select the More actions icon \(\[Omitted image "aict-action.png"\] Alt text:\).
2.  Select **This is not a duplicate**.


</td></tr></tbody>
</table>    When you convert an asset, the previous main asset moves to the list of duplicates. When you take an asset out of the group, it's removed from the list of duplicates.

6.  Resolve the group.

    To mark assets as duplicates, the group must still have at least one duplicate.

<table><thead><tr><th align="left" id="d153138e203">

Decision

</th><th align="left" id="d153138e206">

Steps

</th></tr></thead><tbody><tr><td id="d153138e212">

**Confirm the duplicates**

</td><td>

1.  Select **Actions**.
2.  Select **Mark assets as duplicates**.
3.  If the main asset is unmanaged, choose the onboarding review and evaluation options in the dialog that opens, and then select **Mark assets as duplicates**.
 For more information about the dialog's options, see [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md).

</td></tr><tr><td id="d153138e252">

**Close the group without changing any asset**

</td><td>

1.  Select **Actions**.
2.  Select **None of these are duplicates**.


</td></tr></tbody>
</table>    -   When you mark assets as duplicates, the group closes. An unmanaged main asset moves to managed. Each duplicate stays in the inventory, keeps its managed status, and points to the main asset. Assets that were already recorded as duplicates of these assets are repointed to the main asset too.
    -   When you select **None of these are duplicates**, the group closes and no asset changes.

