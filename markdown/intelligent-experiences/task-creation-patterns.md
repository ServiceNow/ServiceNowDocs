---
title: Task creation patterns in the V2 onboarding playbook
description: Three patterns control how a workstream turns decision table results into governance tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/task-creation-patterns.html
release: brazil
topic_type: concept
last_updated: "2026-10-22"
reading_time_minutes: 2
keywords: [task creation, decision table, workstream, AI Asset Onboarding V2]
breadcrumb: [Workstreams in the AI Asset Onboarding V2 playbook, Define onboarding tasks, Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Task creation patterns in the V2 onboarding playbook

Three patterns control how a workstream turns decision table results into governance tasks.

The AI risk management workstream in the AI Asset Onboarding V2 playbook reads a decision table for AI systems. The AI asset management workstream doesn't read a decision table. A decision table returns the task types that apply to an AI asset in the current phase. The workstream then creates those tasks by using one of the patterns in the following table. Each workstream uses a pattern independently of the others.

|Pattern|How it works|When to use it|
|-------|------------|--------------|
|A: Branch per task type|Each task type that the decision table returns has its own branch in the workstream subflow. Several branches can run for the same asset. Each branch calls the shared creation action, calls its own handler, or runs its own logic inline.|The workstream has a small, stable set of task types that need different handling. All task logic is visible in one subflow.|
|B1: Loop with generic creation|The decision table returns every matching row. A loop runs the duplicate check once for each row, and then the shared record creation action creates the task. Adding a task type means adding a decision table row. The subflow doesn't change.|Every task type is created the same way, with the same fields. The number of task types is large or is expected to grow.|
|B2: Loop with handler mapping|The decision table returns every matching row. A loop runs the duplicate check once for each row. A scripted action then routes each task type to its own handler, such as a subflow, an action, or a script.|Task types need custom handling, but they share a common check. The decision table has many rows, and a branch per type would make the subflow hard to read.|

## Common requirements

Each pattern runs the duplicate check, Check for duplicate asset approval task, before it creates a task. Each pattern also records the status of every task attempt by using the Update AI asset playbook status action. For Pattern B1, the decision table must return all matching rows. A table that returns only the first match creates only one task per asset.

## Choosing a pattern

Start with the number of task types and how each one is created. If every task type is created the same way, use Pattern B1. If task types need different handling but share a common check, use Pattern B2. If the workstream has a few task types that need bespoke logic, use Pattern A. Pattern B2 is preferred when a branch per type would make the subflow difficult to maintain.

**Parent Topic:**[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

**Related topics**  


[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

[Protected components of the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/protected-playbook-components.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[Use decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/use-decision-tables.md)

