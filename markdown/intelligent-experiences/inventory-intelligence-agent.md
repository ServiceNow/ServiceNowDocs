---
title: Enriching asset data
description: Keep your AI asset records complete enough to govern by reviewing the values that Super Intelligence Control Tower proposes for their missing fields.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/inventory-intelligence-agent.html
release: australia
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Enriching asset data

Keep your AI asset records complete enough to govern by reviewing the values that Super Intelligence Control Tower proposes for their missing fields.

Governance, risk assessment, and reporting all depend on complete asset records, and filling in missing fields by hand across a large inventory is slow. Enrichment finds the gaps for you. On a regular schedule, Control Tower checks your managed AI assets for empty fields that matter for governance and proposes a value for each one. Nothing is saved to an asset until you review the proposal and accept it.

## What enrichment proposes

Each proposed enrichment covers one asset and lists the fields that are empty on its record, with a proposed value for each. The fields depend on the asset type. For an AI system, for example, they include its department, the user who manages it, its vendor, and the name, description, and documentation of its model. An asset has at most one proposal waiting at a time, and fields that are found empty later are added to that proposal.

Proposed values come from these sources:

-   A directly related record that already has the value, such as an AI system's parent AI system or an AI model's base model.
-   The value that's most common among similar assets of the same type in your inventory.
-   For AI models, public model catalogs, which supply specifications such as the context window, parameter count, model size, and supported languages.
-   When AI-generated enrichment is turned on, a value that Otto generates for a field that the other sources can't fill.

Each proposed value comes with a rationale that explains where the value came from, such as how many similar assets share it. Open the rationale to judge whether the value fits the asset before you accept it.

## Confidence levels

Each proposed enrichment shows a confidence level: **High confidence**, **Medium confidence**, or **Low confidence**. Each proposed value is rated by its source, and the level combines the ratings of all of the values in the proposal. A value copied from a directly related record or found in a public model catalog rates high. A value from similar assets rates high when most of them share it and lower when fewer do. An AI-generated value carries the confidence that Otto assigns it.

Use the level to decide where to spend your review time, and read the rationale closely for low-confidence proposals. When you review proposals across the inventory, you can filter the list by confidence level.

## Checking proposals for accuracy

Proposed values are suggestions, not verified facts. The enrichment panel reminds you to always check AI-generated content for accuracy. A value learned from similar assets is only as good as their data, so if those assets share a wrong value, the proposal repeats it. Before you accept a proposal, compare each value with what you know about the asset, and edit any value that isn't right.

## What accepting does

Accepting a proposed enrichment saves all of its values to the asset's record at once. If you edit a value before you save, your value is saved instead, and its rationale changes to **Edited manually**. Rejecting a proposed enrichment leaves the asset unchanged. You need write access to the asset's fields to accept a proposal.

Accepted, rejected, and reverted enrichments move to the enrichment history. If you accepted a proposal by mistake, revert it from the history to restore the fields' original values. A field that's empty again after a revert can be proposed again later.

## Inventory data completeness

See how complete your inventory's data is, and whether it's improving, from the **Inventory data completeness** metric in the enrichment panel. Each managed asset has a completeness score: the percentage of its most important fields, on the asset and on its model, that have a value. The metric averages those scores across your managed AI assets and shows the change since last week. Accepting proposals raises the scores of the assets that you update, and the metric reflects the change the next time it's captured.

For AI systems, AI models, and MCP servers, selecting the asset type's tab in the panel narrows the metric to that type. Prompts and datasets count toward the overall metric but don't have a figure of their own.

Next to it, **Proposed enrichments** shows how many proposals are waiting for review, and how many were reviewed since last week.

## Reviewing proposed enrichments

Review proposals across the whole inventory when you want to work through them in bulk, or review them on an asset's record when you're already working on that asset. For more information, see [Review proposed enrichments across your inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-proposed-enrichments-inventory.md) and [Review proposed enrichments for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/review-proposed-enrichments-asset.md).

Proposed enrichments also appear as a recommendation on Home and on the **Recommendations** page of the Activity Center, where **Review** opens the same panel for your whole inventory.

## Turning on AI-generated enrichment

Have Otto fill the fields that no related record, similar asset, or public catalog can supply, such as the name, description, and documentation of an asset's model, by turning on AI-generated enrichment. AI-generated enrichment is off by default, so until it's on, proposals come only from the other sources. **Generate description using Otto** in the asset brief also depends on AI-generated enrichment.

**Note:** AI-generated enrichment requires the ServiceNow Otto for Control Tower \(com.sn\_aict\_genai\) plugin.

To turn on AI-generated enrichment, navigate to **Settings** &gt; **Rules and templates** &gt; **AI skills** and set the **AI-generated enrichment** toggle to **Active**. The toggle sets the sn\_ai\_governance.enrichment.generative\_enabled system property to true. Only users with the AI steward \[sn\_ai\_governance.ai\_steward\] role can change this setting.

Also activate the AI Asset Metadata Enrichment Recommender skill from AI Admin Center. The skill is inactive by default, and until it's active, no AI-generated values are proposed, even when the toggle is set to **Active**.

