---
title: Architecture of the CMDB data certification and attestation manager AI agent
description: The agent checks the CI classes that you specify, or all principal classes, and reports the policy or retirement definition that applies to each.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-cert-attestation-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [data certification, data attestation, AI agent, workflow]
breadcrumb: [Architecture, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB data certification and attestation manager AI agent

The agent checks the CI classes that you specify, or all principal classes, and reports the policy or retirement definition that applies to each.

## Stages

The agent works through the following stages. You can skip any stage or choose not to provide input.

1.  If the agent hasn't explained certification and attestation policies in the conversation, it explains them first.
2.  The agent asks whether to check all principal classes or specific classes. You can enter any CI class, and the agent doesn't display a list of classes. If the name doesn't match a CI class, the agent uses the Get similar CI Classes tool and asks you to confirm which class you mean.
3.  The agent uses the Check life cycle policies tool to look for a published certification policy and a published attestation policy for each selected class. Policies defined on a parent class also apply. If a class has neither policy, the agent looks for a retirement definition.
4.  The response reports the policies or the retirement definition that apply to each class, with a link to each record. The response also links to the Data Manager page, where you can create a policy.
5.  If you check more than one class, the agent summarizes which classes have policies and which don't. The agent then confirms that the step is complete.

## Tools

The agent uses two tools. It doesn't use skills.

<table><thead><tr><th>

Tool

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Check life cycle policies

</td><td>

Checks the CI classes that you specify, or all principal classes. Reports the published certification policy and attestation policy for each class, or the retirement definition if neither policy exists. Links to the Data Manager page.

</td></tr><tr><td>

Get similar CI Classes

</td><td>

Retrieves up to five CI classes with names similar to the name that you provided.

</td></tr></tbody>
</table>