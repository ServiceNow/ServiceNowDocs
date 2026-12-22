---
title: Protected components of the AI Asset Onboarding V2 playbook
description: Most default playbook components are protected, so you change their behavior by duplicating each component in a chain. The AI risk management decision table isn't protected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/protected-playbook-components.html
release: brazil
topic_type: concept
last_updated: "2026-10-22"
reading_time_minutes: 3
keywords: [protected, duplicate, customization, AI Asset Onboarding V2]
breadcrumb: [Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Protected components of the AI Asset Onboarding V2 playbook

Most default playbook components are protected, so you change their behavior by duplicating each component in a chain. The AI risk management decision table isn't protected.

The AI Asset Onboarding V2 playbook is made of several components that call each other in a chain. You can't edit the playbook, the orchestrator, or the workstream subflows in place. To change the behavior of one of them, you duplicate it and repoint the component that calls it to your duplicate. The AI risk management decision table isn't protected, so you edit it in place.

|Component|Protection|How to customize|
|---------|----------|----------------|
|Playbook|Protected|Duplicate the playbook. Don't edit the default playbook in place.|
|AI asset onboarding orchestrator|Protected|Copy the orchestrator, and point the duplicate playbook activity at the copy.|
|Workstream subflows|Protected|Copy the workstream subflow, and point the copied orchestrator at the copy.|
|AI risk management decision table|Not protected|Edit the table in place to change when a task is created, or who receives it and how it is set up, to change a task that the playbook already creates. For the steps, see [Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md). To add a task for an AI system, add a row to the table. You don't copy a subflow.|
|Playbook configuration record|Not protected|Set the **Playbook record** field to your duplicate playbook. For the steps, see [Point the playbook configuration to a duplicate playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/point-ai-control-tower-to-duplicate-playbook.md). This setting makes the duplicate the playbook that runs.|

## Order of the chain

Build the chain from the bottom up. Start with the component to change, and then duplicate each component that calls it, up to the playbook. The default playbook keeps calling the default orchestrator until every component that calls your changed component is duplicated and repointed. A duplicate that isn't in the chain doesn't run.

1.  The AI risk management decision table, with any rows that your copied subflow needs. You edit it in place. You don't duplicate it. For an AI system task, a row is enough and you don't need the rest of the chain.
2.  A copy of the risk management subflow for the asset class that you change, with your changes to its fixed conditions or logic.
3.  A copy of the orchestrator that points at your workstream subflow.
4.  A duplicate of the playbook whose activity points at your orchestrator copy.
5.  The playbook configuration record, with the **Playbook record** field set to your duplicate playbook.

## Notes on the chain

Changes to a duplicated chain apply to new AI assets only. An asset that is already in a playbook keeps running the playbook that it started in. A duplicated playbook doesn't start on its own. Add a Record Create trigger to the duplicate for onboarding requests, or create a business rule based on the shipped launcher. Don't use both. After each change, review each layer of the chain and test it on an asset that matches the change.

**Parent Topic:**[Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)

**Related topics**  


[Task creation patterns in the V2 onboarding playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/task-creation-patterns.md)

[Workstreams in the AI Asset Onboarding V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/playbook-workstreams.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md)

[Copy a subflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-subflow.md)

