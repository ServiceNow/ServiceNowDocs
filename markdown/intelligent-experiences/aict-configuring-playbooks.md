---
title: Playbook configuration
description: Playbooks guide AI assets through onboarding, offboarding, and approval. Configure and customize playbooks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configuring-playbooks.html
release: brazil
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 7
keywords: [configure, playbook]
breadcrumb: [Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Playbook configuration

Playbooks guide AI assets through onboarding, offboarding, and approval. Configure and customize playbooks.

Configuring playbooks confirms each AI asset gets the governance tasks that your process needs, that the right people receive them, and that assignees are notified as required by your organization. Until you configure them, AI assets run the default playbooks.

## Configuration overview

-   [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

    Switch from the V1 AI Asset Onboarding playbook to AI Asset Onboarding V2. This task applies only if your instance is on V1. If the migration utility lists customized V1 playbooks or flows, complete [Migrate customized playbooks and flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-customized-playbook-flows.md) before you switch.

-   [Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)

    Review which tasks onboarding creates for each phase and risk classification, and who receives them.


This section covers the shipped AI Asset Onboarding V2 playbook and the documented offboarding behavior. The AI steward approval setting is the only approval playbook configuration documented here.

For more information, see [Require AI steward approval for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-ai-steward-approval.md).

The default AI Asset Onboarding V2 playbook might not meet every governance use case. If it doesn't, customize it. Customizing changes the V2 playbook and is separate from migrating, which moves an instance from V1 to V2. Start by identifying the components that you duplicate \([Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)\). Then complete the tasks that your change needs, in the order they're listed.

1.  [Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md)

    Copy a protected subflow to change how onboarding handles AI models, datasets, or MCP servers, or to add logic that a decision table row can't express. AI systems don't need a copy.

2.  [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md)

    Run your own automation, or run a copied subflow, in a duplicate playbook, or track a new group of tasks in a playbook phase.

3.  [Add a workstream to the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-playbook-workstream.md)

    Create tasks for a new team in parallel with the existing workstreams. For how workstreams work, see [Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md).

4.  [Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md)

    Run your duplicate of the onboarding playbook for new AI assets.


Add an activity or add a workstream depending on what you need to run. For how the default playbook creates tasks, see [Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md).

-   **[Default playbooks and customizable components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md)**  
Describes the playbooks that guide AI assets through onboarding, offboarding, and approval in Super Intelligence Control Tower.
-   **[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)**  
AI Asset Onboarding V2 creates governance tasks from automation in each playbook phase, selects them with a decision table, and records their status.
-   **[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)**  
Most default playbook components are protected, so you change their behavior by duplicating each component in a chain. The AI risk management decision table isn't protected.
-   **[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)**  
Switch the AI Asset Onboarding playbook from V1 to V2 to use risk-based task selection and centralized task creation for new AI assets.
-   **[Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)**  
Configure the AI Asset Onboarding V2 playbook to control which governance tasks are created when an AI asset is onboarded in Super Intelligence Control Tower.
-   **[AI risk management decision table reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-decision-table-reference.md)**  
Describes how the AI risk management decision table creates tasks in the AI Asset Onboarding V2 playbook, its conditions and result columns, the predefined rows, and the limits that apply when you edit the table.

**Parent Topic:**[Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring.md)

**Related topics**  


[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

[Default playbooks and customizable components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-reference.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[AI Asset Onboarding V1 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v1-reference.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

[Lifecycle tasks by risk classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/lifecycle-tasks-by-risk-classification.md)

[Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md)

[AI asset lifecycle playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks.md)

[Restart the playbook for an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/restart-ai-asset-playbook.md)

[Start an onboarding review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/start-lifecycle-review.md)

[Create change requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-asset-change-request-newexperience.md)

[Create offboarding requests for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-asset-offboarding-request-newexperience.md)

