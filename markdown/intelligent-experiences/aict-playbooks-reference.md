---
title: Default playbooks and customizable components
description: Describes the playbooks that guide AI assets through onboarding, offboarding, and approval in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-playbooks-reference.html
release: brazil
topic_type: concept
last_updated: "2026-10-21"
reading_time_minutes: 5
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Playbooks, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Default playbooks and customizable components

Describes the playbooks that guide AI assets through onboarding, offboarding, and approval in Super Intelligence Control Tower.

Control Tower uses playbooks to guide each AI asset through its lifecycle. A playbook is a set of stages and activities that creates the governance tasks an asset needs, assigns them to the right people, and records their status. Control Tower includes playbooks for onboarding, offboarding, and approval of AI assets.

Knowing which playbook runs for an AI asset, and which parts of it you can change, helps you decide where to adjust governance tasks, assignees, and notifications to fit your process.

You can't edit the protected playbooks and subflows from within Control Tower. To change how a playbook works, duplicate the protected component in Workflow Studio first. To change or add a task for an AI system, edit the AI risk management decision table instead. For more information, see [Duplicate a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/duplicate-process.md) and [AI risk management decision table reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-decision-table-reference.md).

**Important:**

The V1 AI asset onboarding playbook no longer receives updates. New customers use the V2 AI asset onboarding playbook. Existing customers can continue to use V1 or migrate to V2.

For more information about the deprecation process, see [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184).

The following table and section describe the default playbooks and which parts you can change. To set up and customize playbooks, see [Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md).

## Default playbooks

|Playbook|Summary and reference|Active by default|
|--------|---------------------|-----------------|
|V1 AI Asset Onboarding|Guides an AI asset through the Assess, Build and test, and Deploy stages. Starts when an AI steward starts the lifecycle review of the asset. For details, see [AI Asset Onboarding V1 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v1-reference.md).|Yes, for existing customers until V2 replaces it. Not active for new customers.|
|AI Asset Onboarding V2|Runs the same three stages, with tasks created by automation and selected by a decision table. Creates tasks for AI systems, AI models, and datasets. For the MCP server approval steps, see [MCP server approval playbook workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-mcp-server-approval-playbook-workflow.md). For details, see [AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md) and [AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md).|Yes, for new customers. On upgrade, V2 also activates automatically for existing customers whose V1 playbook is active, isn't customized, has no customized V1 flows, and has no run in progress. Other existing customers can switch to V2. See [Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md).|
|AI Asset Offboarding|Guides an AI asset through the offboarding stages. Starts when an AI asset change request of type Offboarding reaches In progress. The asset moves to Retired only after the required assessment is approved.|Yes|
|Now Assist approval|Coordinates AI steward approval before a Now Assist AI asset is deployed. Automatically triggers an approval request whenever an AI asset is added, if the **Automatically trigger playbooks** setting is on in **Builder controls**. The setting is off by default. If it is off, the asset manager can still start approvals manually. For configuration, see [Require AI steward approval for AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-ai-steward-approval.md).|Yes|

**Parent Topic:**[Playbook configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)

**Related topics**  


[AI Asset Onboarding V1 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v1-reference.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

[AI Asset Onboarding V2 playbook behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks-v2.md)

[Migrate to V2 playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/migrate-new-playbook-govern.md)

[Edit the AI risk management decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/update-playbook-task-type.md)

[MCP server approval playbook workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-mcp-server-approval-playbook-workflow.md)

[Add and configure a stage in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-stage.md)

[Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/add-configure-activity.md)

[Copy a flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/copy-flow.md)

[Edit decision tables using draft authoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/edit-decision-tables-using-draft-authoring.md)

[Use decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/use-decision-tables.md)

