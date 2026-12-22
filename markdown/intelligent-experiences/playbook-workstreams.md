---
title: Workstreams in the AI Asset Onboarding V2 playbook
description: Workstreams are separate contributions that the onboarding orchestrator runs in parallel for each stage of the playbook.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/playbook-workstreams.html
release: brazil
topic_type: concept
last_updated: "2026-10-22"
reading_time_minutes: 2
keywords: [workstream, orchestrator, AI Asset Onboarding V2, task creation]
breadcrumb: [Define onboarding tasks, Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Workstreams in the AI Asset Onboarding V2 playbook

Workstreams are separate contributions that the onboarding orchestrator runs in parallel for each stage of the playbook.

The orchestrator owns task creation for the stage. It runs each workstream in parallel, so one workstream doesn't wait for another to finish.

## Default workstreams

The playbook includes two workstreams:

-   The AI risk management workstream creates risk and compliance tasks for AI systems, AI models, datasets, and MCP servers.
-   The AI asset management workstream creates the Deploy Asset task when an AI system reaches the Deploy phase.

## What each workstream does

Each workstream does the following:

-   Reads a decision table, if the workstream uses one. The AI risk management workstream reads the AI risk management decision table for AI systems. The AI asset management workstream creates the Deploy Asset task without a decision table. A decision table maps conditions, such as the phase and risk classification of the asset, to task types.
-   Creates the tasks for each matching task type by using one of the creation patterns.
-   Records the status of its work by using the Update AI asset playbook status action at the workstream level and at the task level.
-   Wraps its work in its own error handling. A failure in one workstream is recorded for that workstream and doesn't stop the other workstreams in the stage.

## Keeping workstreams separate

Each workstream runs as its own subflow, which keeps its logic isolated from the other workstreams. Build any new task creation logic inside a workstream subflow rather than inside the orchestrator. Logic added directly to the orchestrator doesn't follow the error handling and status logging contract, and a mistake in that logic can affect every workstream.

Don't connect the entry or exit lifecycle status inputs of a workstream to the shared AI asset lifecycle assessment flow. That flow manages the lifecycle status of the asset for the whole stage.

-   **[Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md)**  
Three patterns control how a workstream turns decision table results into governance tasks.
-   **[Add a workstream to the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-playbook-workstream.md)**  
Add a parallel workstream that creates its own governance tasks from a decision table and records its status.

**Parent Topic:**[Define onboarding tasks and trigger conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-onboarding-lifecycle-task.md)

**Related topics**  


[Add a workstream to the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/add-playbook-workstream.md)

[Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

