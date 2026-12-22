---
title: Tables used by the CMDB governance agentic workflow
description: Find the tables that each AI agent in the governance agentic workflow uses, and how each agent uses them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-tables.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 4
keywords: [tables, CMDB governance, AI agents]
breadcrumb: [Reference, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Tables used by the CMDB governance agentic workflow

Find the tables that each AI agent in the governance agentic workflow uses, and how each agent uses them.

## CMDB data certification and attestation manager AI agent

The agent reads from the following tables and doesn't write to any table. Queries on the policy, policy runtime attribute, retirement definition, and class information tables apply the access controls of the signed-in user.

<table><thead><tr><th>

Table

</th><th>

Access

</th><th>

Use

</th></tr></thead><tbody><tr><td>

CMDB Data Management Policy \[cmdb\_data\_management\_policy\]

</td><td>

Read

</td><td>

Finds the certification and attestation policies that apply to a CI class or to its parent classes.

</td></tr><tr><td>

CMDB Data Management Policy Runtime Attributes \[cmdb\_data\_management\_policy\_runtime\_attributes\]

</td><td>

Read

</td><td>

Confirms that a policy has Published status. The agent reports only published policies.

</td></tr><tr><td>

CMDB Retirement Custom Definition \[cmdb\_retirement\_custom\_definitions\]

</td><td>

Read

</td><td>

Finds an active retirement definition for a CI class that has no certification or attestation policy.

</td></tr><tr><td>

CMDB Class Information \[cmdb\_class\_info\]

</td><td>

Read

</td><td>

Identifies the principal classes when you ask to check all classes.

</td></tr><tr><td>

Table \[sys\_db\_object\]

</td><td>

Read

</td><td>

Matches the class name or label that you provide to a CI class.

</td></tr></tbody>
</table>## CMDB data ownership manager AI agent

The agent reads from the following tables and doesn't write to any table. The evaluation requires read access to the CIs of the selected class.

<table><thead><tr><th>

Table

</th><th>

Access

</th><th>

Use

</th></tr></thead><tbody><tr><td>

Configuration Item \[cmdb\_ci\] and the table of the selected CI class

</td><td>

Read

</td><td>

Counts the CIs in the class that were updated within the evaluation period, grouped by the ownership field value and by whether the owner is active. Also counts the CIs in each similar class.

</td></tr><tr><td>

Dictionary Entry \[sys\_dictionary\]

</td><td>

Read

</td><td>

Finds the ownership field and lists the fields of a class that reference the User or Group table.

</td></tr><tr><td>

Table \[sys\_db\_object\]

</td><td>

Read

</td><td>

Matches the class name or label that you provide to a CI class.

</td></tr><tr><td>

Group Member \[sys\_user\_grmember\]

</td><td>

Read

</td><td>

Checks whether an owner group has members.

</td></tr><tr><td>

CMDB Class Information \[cmdb\_class\_info\]

</td><td>

Read

</td><td>

Retrieves the default Managed By Group value that is set for a CI class.

</td></tr></tbody>
</table>## CMDB health metrics manager AI agent

The agent reads from the following tables and doesn't write to any table. Queries on the health metric, health metric status, health scorecard, and class information tables apply the access controls of the signed-in user.

<table><thead><tr><th>

Table

</th><th>

Access

</th><th>

Use

</th></tr></thead><tbody><tr><td>

Scheduled Script Execution \[sysauto\_script\]

</td><td>

Read

</td><td>

Lists the jobs whose name contains CMDB Health and whether each job is active.

</td></tr><tr><td>

CMDB Health Metric Status \[cmdb\_health\_metric\_status\]

</td><td>

Read

</td><td>

Retrieves the status and start time of each health metric.

</td></tr><tr><td>

CMDB Health Metric \[cmdb\_health\_metric\]

</td><td>

Read

</td><td>

Retrieves the name of each health metric.

</td></tr><tr><td>

CMDB Health Scorecard \[cmdb\_health\_scorecard\]

</td><td>

Read

</td><td>

Retrieves the scores of a CI class. Scores with Historic status are excluded.

</td></tr><tr><td>

CMDB Class Information \[cmdb\_class\_info\]

</td><td>

Read

</td><td>

Identifies the principal classes when you ask to check all classes.

</td></tr><tr><td>

Table \[sys\_db\_object\]

</td><td>

Read

</td><td>

Matches the class name or label that you provide to a CI class.

</td></tr></tbody>
</table>## CMDB life cycle manager AI agent

|Table|Access|Use|
|-----|------|---|
|CMDB Data Management Policy \[cmdb\_data\_management\_policy\]|Read|Finds published policies of type Retire, Archive, or Delete for the class and its parent classes.|
|CMDB Data Management Policy Runtime Attributes \[cmdb\_data\_management\_policy\_runtime\_attributes\]|Read|Confirms that the status of a policy is Published.|
|CMDB Retirement Custom Definition \[cmdb\_retirement\_custom\_definitions\]|Read|Finds an active retirement definition for the class or a parent class when no policy applies.|
|CMDB Class Information \[cmdb\_class\_info\]|Read|Identifies the principal classes when you enter `all`.|
|Table \[sys\_db\_object\]|Read|Validates class names and finds class labels and parent classes.|

## CMDB principal class manager AI agent

|Table|Access|Use|
|-----|------|---|
|CMDB Class Information \[cmdb\_class\_info\]|Read, write, create|Lists the principal classes. Sets the Principal Class field to mark or unmark a class. Creates a record for a class that has none.|
|Task \[task\]|Read|Counts incident, change request, and problem records created within the recommendation period, grouped by the class of the CI on each record.|
|Table \[sys\_db\_object\]|Read|Validates class names and finds class labels, parent classes, and the root class.|

|Governance area|Requirement for Manage wording|
|---------------|------------------------------|
|Principal classes|The itil\_admin or sn\_cmdb\_admin role|
|Life cycle policies|Write access to the CMDB Data Management Policy \[cmdb\_data\_management\_policy\] and CMDB Retirement Custom Definition \[cmdb\_retirement\_custom\_definitions\] tables|
|Data certification and attestation policies|Write access to the CMDB Data Management Policy \[cmdb\_data\_management\_policy\] table|
|Health metrics|The system\_scheduler\_admin role|
|Data ownership|Write access to the Configuration Item \[cmdb\_ci\] table|

**Parent Topic:**[CMDB governance agentic workflow reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-reference.md)

