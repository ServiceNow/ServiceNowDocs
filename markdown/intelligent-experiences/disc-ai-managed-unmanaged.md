---
title: Managed and unmanaged AI assets
description: Control whether an AI asset participates in governance workflows by changing the status in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/disc-ai-managed-unmanaged.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing your AI asset inventory, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Managed and unmanaged AI assets

Control whether an AI asset participates in governance workflows by changing the status in Super Intelligence Control Tower.

You can set or change the management status of any asset directly from the inventory list. Use these guidelines to decide when to move assets between states:

-   Assets discovered automatically or imported through connectors enter the inventory as unmanaged by default. Move assets to managed when you're ready to bring them into your governance program. You can move one asset or multiple assets at the same time. When an asset's **Use and purpose** field is populated on creation, the system assigns it an initial risk rating automatically, whether the asset is managed or unmanaged. This lets you evaluate an asset's risk before deciding whether to bring it into your governance program.
-   Move assets to unmanaged when they no longer need to participate in governance workflows. For example, you might move an asset to unmanaged when an asset has been superseded, is under evaluation for retirement, or was discovered but doesn't yet require governance oversight. Unmanaged assets remain in the inventory but are excluded from active workflows and lifecycle reviews.

Initiating a steward review for an unmanaged asset transitions it to managed status automatically. Automation rules can also set or change management status based on conditions you define. See [Managing AI assets in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-ai-bulk-managing-assets.md).

**Note:** Only users with the sn\_ai\_governance.ai\_steward role can use the **Move to Managed** and **Move to Unmanaged** actions, including on assets that an AI product owner manages.

You can also change whether an asset is managed or unmanaged from the asset record itself. See [Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-asset-to-managed-from-record.md) or [Move an AI asset to unmanaged](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-asset-to-unmanaged-from-record.md).

