---
title: Duplicate AI assets
description: AI asset deduplication in Super Intelligence Control Tower identifies AI systems in the inventory that are likely duplicates, for AI stewards to review and consolidate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/review-duplicates.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [AI asset deduplication, duplicate assets, AI Inventory, AI stewards]
breadcrumb: [Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Duplicate AI assets

AI asset deduplication in Super Intelligence Control Tower identifies AI systems in the inventory that are likely duplicates, for AI stewards to review and consolidate.

## AI asset deduplication

AI asset deduplication detects AI systems in your inventory that appear to perform the same function. AI stewards can review and consolidate redundant entries instead of governing them independently.

Large organizations often have multiple teams building AI assets to solve the same problem independently and without visibility into each other's work. This results in duplicate entries in the AI asset inventory, where the same functionality appears more than once under different names.

AI asset deduplication helps identify these redundant entries. The feature surfaces likely duplicates for review and routes the resolution decision to AI stewards, who confirm or dismiss each group. No automatic changes are made to asset records. Detection and flagging are informational, with resolution actions taken by a human reviewer.

## Key benefits

AI asset deduplication provides the following benefits:

-   Reduces governance overhead by consolidating redundant assets under a single primary record.
-   Prevents duplicate risk assessments and policy enforcement across functionally identical assets.
-   Improves accuracy of AI asset inventory reporting and audit trails.
-   Surfaces instances of uncoordinated AI development across teams and environments.

## AI asset deduplication process

Deduplication works as follows:

-   AI asset inventory scans AI systems that aren't retired, rejected, or already marked as duplicates, and identifies groups that appear to perform the same function. Each group is assigned a duplicate record with a unique ID in the format DUP followed by a number, for example, DUP0001028.
-   Within each group, AI asset inventory selects a main asset, the asset recommended as the primary reference going forward.
-   The duplicate group appears on the Review duplicates page in AI asset inventory, where AI stewards can examine the group and take action.
-   The AI steward either confirms the duplicate grouping \(**Mark assets as duplicates**\) or dismisses it \(**None of these are duplicates**\).

## How assets are detected as duplicates

Detection is informational only; no automatic changes are made to asset records until an AI steward confirms or dismisses a group.

The two detection methods:

1.  Predictive Intelligence \(default\): Uses machine learning clustering to group AI systems whose names and descriptions, and those of their AI models, prompts, and tools, are similar. This is the original detection method and remains available.
2.  LLM-powered detection: Uses a large language model to generate descriptive tags for each AI system from its metadata, and then groups AI systems whose tags overlap.

**Note:** The system property: sn\_ai\_governance.asset\_dedup.agent.enabled acts as the primary switch controlling which detection method is active:

-   Off \(false\): The system uses Predictive Intelligence clustering only.
-   On \(true\): The system uses LLM-powered detection, and the Predictive Intelligence job that creates duplicate groups stops running.

## Enabling intelligent asset duplicate detection

To detect duplicates from tags that describe what each AI system does, turn on LLM-powered detection. LLM-powered detection is off by default, so AI asset inventory uses Predictive Intelligence clustering until an AI steward turns it on.

When LLM-powered detection is on, a daily scheduled job uses the AI Asset Tag Generator skill to generate descriptive tags for each AI system from its metadata. AI asset inventory then groups AI systems with similar tags as duplicates. By default, neither detection method evaluates AI systems with less than 70% metadata completeness.

**Note:** To use LLM-powered detection, install the ServiceNow Otto for Control Tower \(com.sn\_aict\_genai\) plugin.

To turn on LLM-powered detection, navigate to **Settings** &gt; **Rules and templates** &gt; **AI skills** and set the **Intelligent Asset Deduplication** toggle to **Active**. The toggle sets the sn\_ai\_governance.asset\_dedup.agent.enabled system property to true. To return to Predictive Intelligence clustering, set the toggle to **Inactive**.

The sn\_ai\_governance.ai\_steward role is required to change this setting.

Also activate the AI Asset Tag Generator skill from AI Admin Center. The skill is inactive by default, and until it's active, LLM-powered detection creates no duplicate groups, even when the toggle is set to **Active**.

## Main asset selection

The system selects the main asset from the duplicate group based on the following criteria \(in order of priority\):

-   Managed status: A managed asset takes precedence over an unmanaged asset.
-   Metadata: The asset with the most complete metadata takes precedence, counting its name, short description, description, AI models, and AI prompts.
-   Similarity: If assets are still tied, the asset that most closely matches the rest of the group takes precedence.

## Effect on managed status

When an AI steward marks a duplicate group, the following managed status changes occur:

-   Main asset: If the main asset is currently unmanaged, it's promoted to managed when the group is marked, and its lifecycle restarts at New with AI steward review. On the Review duplicates page, a dialog lets you choose whether to start its onboarding review and turn on evaluation.
-   Duplicate assets: No managed status change occurs on duplicate assets. Their status remains unchanged after marking.

## Actions performed on duplicates

The following tables summarize Review duplicates page actions on the main asset and duplicates with each action's effect and resulting asset status.

|Action|Effect|Resulting asset status|
|------|------|----------------------|
|Mark assets as duplicates|Confirms the AI-identified duplicates as true duplicates. The main asset is retained as the referenced record. All other assets in the group are marked as duplicates. Only the main asset is referenced going forward. Assets that were already recorded as duplicates of these assets are repointed to the main asset.|Main asset: promoted to managed if it was previously unmanaged \(no change if already managed\). Duplicate assets: no managed status change; they remain as they were.|
|None of these are duplicates|Dismisses the entire duplicate group and removes it from the Review duplicates page. No asset records are changed.|No managed status change on any asset in the group.|
|This is not a duplicate|Removes one asset from the duplicate group and records it as not a duplicate. The group stays open for review.|No managed status change.|
|Convert to main asset|An AI steward overrides the system-recommended main asset by selecting a different asset from the duplicates list. The previously designated main asset moves to the duplicates list; the selected asset is designated as the new main asset.|A newly designated main asset is set to the primary reference for the group. The previously designated main asset moves to the duplicates list and is treated as a duplicate going forward.|

## Notes

If the main asset is already managed when the group is marked, no status change occurs; this is the default, no-op case rather than a distinct behavior.

Convert to main asset changes which asset is designated as the main asset but doesn't, by itself, resolve the group. An unmanaged main asset is promoted to managed only when you mark the group as duplicates.

Marking assets as duplicates can't be undone from the Review duplicates page.

