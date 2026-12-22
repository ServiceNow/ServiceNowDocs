---
title: Assets list- managed and unmanaged assets
description: Learn about the AI assets list in Super Intelligence Control Tower, managed and unmanaged assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ai-control-tower/assets-list-managing-and-unmanaging-assets.html
release: brazil
product: AI Control Tower
classification: ai-control-tower
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [AI asset inventory, AI assets, Dashboard, Exploring \(legacy\), Super Intelligence Control Tower \(legacy\), Establishing AI governance, Enable AI Experiences]
---

# Assets list- managed and unmanaged assets

Learn about the AI assets list in Super Intelligence Control Tower, managed and unmanaged assets.

## Assets list

AI assets are presented in a list format and organized by display name, provider, vendor, managed by, lifecycle phase, state, status, and risk classification.

## Managed &amp; Unmanaged assets

Starting with the March \(2026\) release, you can designate assets as managed or unmanaged directly from the list. By default, all the assets in Control Tower are under unmanaged assets.

When an unmanaged asset is marked as managed, it gains access to Control Tower capabilities such as governance, lifecycle management, value assessment, risk classification, security, and privacy. If a managed asset is switched back to unmanaged, it loses all the before mentioned Control Tower capabilities.

The Automation rules define how AI assets are set to managed. For information on Automation rules page, see [Automation rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-control-tower/automation-rules.md)

\[Omitted image "unamanged-managed-asset.png"\] Alt text: Unmanaged and managed assets

**Note:** Initiating a steward review for an unmanaged asset triggers the lifecycle process and automatically transitions the asset to a managed state.

