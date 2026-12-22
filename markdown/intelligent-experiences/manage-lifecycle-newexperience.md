---
title: Managing your AI asset lifecycle
description: Get a structured view of an AI asset's progression through its operational phases in Super Intelligence Control Tower, from initial onboarding to retirement.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/manage-lifecycle-newexperience.html
release: brazil
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 8
breadcrumb: [Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Managing your AI asset lifecycle

Get a structured view of an AI asset's progression through its operational phases in Super Intelligence Control Tower, from initial onboarding to retirement.

When you open an AI asset record, the **Lifecycle** tab shows the current lifecycle phase of that asset. The lifecycle provides governance visibility across the full lifespan of an AI asset.

## Lifecycle phases

Lifecycle is divided into three phases, displayed as a horizontal progress indicator at the top of the tab. Each phase shows its status: **Not started**, **In progress**, **Complete**, or **Canceled**. Which phases appear depends on the type of asset:

-   For prompts, only the **Onboard** phase is available.
-   For MCP servers, the **Maintain** phase isn't available.
-   The **Maintain** phase requires the Super Intelligence Control Tower plugin.

The phases appear only for an asset that is managed. On an unmanaged asset with no onboarding review, the tab shows the message “Unable to show lifecycle details” instead of the phases. If you can manage inventory, the tab tells you to manage the asset first; if you can't, it tells you to contact an AI steward or administrator.

-   **Onboard**

    The initial phase for a newly added AI asset. The **Onboard** phase contains the Onboarding playbook with tasks displayed. If tasks aren't already present in the Onboarding playbook, the sn\_ai\_governance.ai\_steward role can create tasks by selecting **New** and assigning them to an asset owner or other AI stewards.

-   **Maintain**

    After onboarding is complete, the asset enters the Maintain phase. The **Maintain** phase is enabled only after onboarding is complete.

    Until then, the phase is disabled. Point to it to see the message “Onboarding must be completed before maintenance”.

-   **Retire**

    The final phase in the lifecycle. The **Retire** phase is enabled only after onboarding is complete. When an AI asset is no longer needed or has been superseded, it is moved to the Retire phase. Retirement ensures the asset is formally decommissioned and removed from active use in a controlled and auditable manner.

    Until onboarding is complete, point to the phase to see the message “Onboarding must be completed before retirement”.


## Viewing the playbook for a phase

When a lifecycle phase is driven by a playbook, such as **AI Asset Onboarding V2**, the lifecycle phase shows the playbook's own phases, such as **Assess**, **Build and Test**, and **Deploy**, each with its own status, and the tasks in the current playbook phase with their assignees. For information about the playbook, see [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).

An AI steward can restart the playbook for an asset, for example when the asset's details changed after the tasks were generated. For the steps, see [Restart the playbook for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/restart-ai-asset-playbook.md).

## Playbooks and tasks

For which tasks the onboarding playbook creates, who receives them, and what happens when risk rises or you mark a playbook phase as complete, see [AI asset lifecycle playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks.md). For the tasks by risk classification, see [Lifecycle tasks by risk classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/lifecycle-tasks-by-risk-classification.md).

## Starting a lifecycle review

An AI steward starts the lifecycle review to start the onboarding playbook for a managed AI asset. For the steps, see [Start an onboarding review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/start-lifecycle-review.md). To move an unmanaged asset to managed first, see [Move an AI asset to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-asset-to-managed-from-record.md) or [Move AI assets to managed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-move-assets-to-managed.md). To learn how assets move between managed and unmanaged, see [Managed and unmanaged AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-ai-managed-unmanaged.md).

## Creating requests for AI assets

You can manage deployed AI assets effectively by creating change requests for updates to existing assets or by creating offboarding requests for retiring assets.

Control Tower supports two types of requests:

-   **Change request**

    A request to modify a managed AI asset. A change request might propose switching the AI model that backs an agent, updating an asset's version, modifying the asset's use and purpose, or changing the sub-AI systems and AI models associated with the asset.

    For details, see [Create change requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-asset-change-request-newexperience.md).

-   **Offboarding request**

    A request to retire a managed AI asset. An offboarding request initiates the offboarding lifecycle phase for the asset, which removes the asset from active use and confirms that dependencies have been resolved and any data the asset produced is handled according to policy.

    For details, see [Create offboarding requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-asset-offboarding-request-newexperience.md).


-   **[AI asset lifecycle playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks.md)**  
The onboarding playbook creates the governance tasks for an AI asset as it moves through the Onboard phase of its lifecycle, and it restarts when the risk of the asset rises.
-   **[Lifecycle tasks by risk classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/lifecycle-tasks-by-risk-classification.md)**  
Find out which tasks the onboarding playbook creates for an AI asset, based on the asset type, the playbook phase, and the risk classification.
-   **[Restart the playbook for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/restart-ai-asset-playbook.md)**  
Restart the lifecycle playbook for an AI asset when its details changed after the playbook's tasks were generated.
-   **[Start an onboarding review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/start-lifecycle-review.md)**  
Start the onboarding playbook for a managed AI asset that has no onboarding review, so that governance tasks are created for the asset.
-   **[Create change requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-asset-change-request-newexperience.md)**  
Create a change request in Super Intelligence Control Tower to modify the relationships between a deployed AI asset and its related assets.
-   **[Create offboarding requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-asset-offboarding-request-newexperience.md)**  
Create an offboarding request to retire AI assets that are no longer needed.

**Parent Topic:**[Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-managing-ai-assets.md)

