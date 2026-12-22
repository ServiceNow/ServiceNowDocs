---
title: Architecture of the CMDB data ownership manager AI agent
description: The agent evaluates the ownership quality of a CI class, counts the CIs that have no valid owner, and returns a Poor, Average, or Healthy score.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-data-ownership-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [data ownership, CI ownership, AI agent, workflow]
breadcrumb: [Architecture, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the CMDB data ownership manager AI agent

The agent evaluates the ownership quality of a CI class, counts the CIs that have no valid owner, and returns a Poor, Average, or Healthy score.

## Stages

The agent works through the following stages. You can skip any stage or choose not to provide input.

1.  If the agent hasn't explained data ownership in the conversation, it explains first that each CI should have an owner. The agent also explains the Data Ownership health check. The check measures the percentage of CIs in a class that have a valid group in the Managed By Group attribute or another group field.
2.  The agent asks which CI class to check. You can enter any CI class, and the agent doesn't display a list of classes. If the name isn't valid or accessible, the agent uses the Get similar CI Classes tool. The tool groups similar classes by whether they contain CIs.
3.  If several similar classes contain CIs, the agent asks you to choose one. If only one class contains CIs and the name that you provided was a generic value such as cmdb\_ci\_class, the agent selects that class. If no class contains CIs, the agent indicates that the ownership evaluation can't be performed. The same applies when the one class that you provide has no CIs.
4.  The agent uses the Determine the ownership of a CI class tool to find the ownership field. The agent then asks whether the field is correct. If the field isn't correct, you enter the field to use. The field must reference the User or Group table.
5.  The agent uses the Evaluate the ownership quality of a CI class tool. The tool considers only CIs updated within the evaluation period. The response includes the health score, the percentage of healthy CIs, and the counts of CIs that fail the check.
6.  The agent asks whether to check another CI class and repeats the class selection until you indicate that you're done.
7.  If you evaluated more than one class, the agent summarizes the scores for the selected classes and confirms that the step is complete.

## Tools

The agent uses three tools. It doesn't use skills.

<table><thead><tr><th>

Tool

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Determine the ownership of a CI class

</td><td>

Returns the ownership field. The field comes from the glide.cmdb.health.ci\_ownership\_field property and is Managed By Group by default. For Managed By Group, also returns the default value set for the class.

</td></tr><tr><td>

Evaluate the ownership quality of a CI class

</td><td>

Evaluates a CI class for an ownership field that references the User or Group table. Returns a health score, the percentage of healthy CIs, and counts of CIs with no owner, an inactive owner, or an owner group with no members.

</td></tr><tr><td>

Get similar CI Classes

</td><td>

Retrieves up to five CI classes with names similar to the name that you provided. Groups the classes by whether they contain CIs and returns the CI count for each class that has CIs.

</td></tr></tbody>
</table>