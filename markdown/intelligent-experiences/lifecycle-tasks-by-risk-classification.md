---
title: Lifecycle tasks by risk classification
description: Find out which tasks the onboarding playbook creates for an AI asset, based on the asset type, the playbook phase, and the risk classification.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/lifecycle-tasks-by-risk-classification.html
release: brazil
topic_type: reference
last_updated: "2026-12-01"
reading_time_minutes: 4
keywords: [lifecycle tasks, risk classification, AI Asset Onboarding V2]
breadcrumb: [Managing your AI asset lifecycle, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Lifecycle tasks by risk classification

Find out which tasks the onboarding playbook creates for an AI asset, based on the asset type, the playbook phase, and the risk classification.

## Tasks by playbook phase

The AI Asset Onboarding V2 playbook creates these tasks. Your administrator can change the tasks in your instance.

|Task|Playbook phase|Risk classifications|Asset types|
|----|--------------|--------------------|-----------|
|Impact assessment|Assess|All|AI systems, AI models, and datasets|
|Perform risk assessment|Assess|All except Low|AI systems. For AI models and datasets, the playbook creates it in the Assess phase.|
|Create control attestations|Build and Test|All|AI systems|
|Perform control attestation|Build and Test|All. The playbook creates it after the Create control attestations task closes, and only if the AI system has control attestations.|AI systems|
|Conformity assessment|Build and Test, as a pre-deployment assessment|Unacceptable, High, Critical, or To be determined|AI systems|
|Deploy Asset|Deploy|All|AI systems|

## Tasks for an AI system by risk classification

|Risk classification|Tasks|
|-------------------|-----|
|Low|Impact assessment, Create control attestations, Perform control attestation \(only if the AI system has control attestations\), Deploy Asset|
|Medium|The Low tasks, plus Perform risk assessment|
|High, Critical, Unacceptable, or To be determined|The Medium tasks, plus Conformity assessment|

An AI model or dataset gets the Impact assessment and Perform risk assessment tasks in the Assess phase only. The playbook doesn't create tasks for them in later phases. For an MCP server, the default playbook creates no assessment tasks.

If the risk classification of an AI asset rises to a higher tier, the playbook restarts and creates the tasks for the new classification. See [AI asset lifecycle playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks.md).

**Parent Topic:**[Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md)

**Related topics**  


[AI asset lifecycle playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-asset-lifecycle-playbooks.md)

[AI Asset Onboarding V2 playbook components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-playbooks-v2-reference.md)

