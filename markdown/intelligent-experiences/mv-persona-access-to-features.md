---
title: Value roles and feature access
description: Roles control access to Measure features including value templates, cost configuration, default template rules, value controls, scheduled value jobs, and Value dashboards. Use this reference to identify which roles to assign to each persona — Control Tower admin, AI steward, AI executive, or product owner.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mv-persona-access-to-features.html
release: brazil
topic_type: reference
last_updated: "2026-12-08"
reading_time_minutes: 2
keywords: [Measure, Value, roles, personas, AI steward, product owner]
breadcrumb: [Reference, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Value roles and feature access

Roles control access to Measure features including value templates, cost configuration, default template rules, value controls, scheduled value jobs, and Value dashboards. Use this reference to identify which roles to assign to each persona — Control Tower admin, AI steward, AI executive, or product owner.

## Roles and feature access

The following table lists Value features, the roles that grant access to them, and the access level for each persona. Product owners can access features only for AI systems that list them in the **Managed by** field.

<table id="table-value-roles-by-persona"><thead><tr><th>

Feature and Description

</th><th>

Control Tower Admin

</th><th>

AI Steward

</th><th>

AI Executive

</th><th>

Product owner

</th></tr></thead><tbody><tr><td>

Feature: Value templates

 Description: Create, view, and update value templates, map them to your AI assets, and schedule or rerun value calculation jobs to keep each AI asset's value data accurate.

 Roles:

 `sn_value_engine.value_setup_write`

 `sn_value_engine.value_setup_read`

</td><td>

Yes

</td><td>

Yes

</td><td>

No

</td><td>

Yes, for the AI systems they manage

</td></tr><tr><td>

Feature: Cost configuration

 Description: Create, view, and update vendor rates, other vendor costs, and savings rates that determine the cost and savings calculated for your AI assets.

 Roles:

 `sn_value_engine.value_cost_write`

 `sn_value_engine.value_cost_read`

</td><td>

Yes

</td><td>

Yes

</td><td>

No

</td><td>

No

</td></tr><tr><td>

Feature: Cost configuration viewing

 Description: View vendor rates, other vendor costs, and savings rates that determine the cost and savings calculated for your AI assets.

 Roles:

 `sn_value_engine.value_cost_read`

</td><td>

Yes

</td><td>

Yes

</td><td>

No

</td><td>

View only, for the AI systems they manage

</td></tr><tr><td>

Feature: Value dashboards

 Description: View Value dashboards and drill-downs to track the usage, cost, and value your AI assets deliver.

 Roles:

 `sn_value_engine.value_dashboard_read`

</td><td>

Yes

</td><td>

Yes

</td><td>

Yes

</td><td>

Yes, for the AI systems they manage

</td></tr><tr><td>

Feature: Default template rules

 Description: Create, view and update default template rules that automatically assign value templates to matching AI assets. The read-only role allows view only.

 Roles:

 `sn_value_engine.value_default_rule_write`

 `sn_value_engine.value_default_rule_read`

</td><td>

Yes

</td><td>

View only

</td><td>

No

</td><td>

No

</td></tr><tr><td>

Feature: Value controls

 Description: View and update Value system properties to control how the Value engine calculates and processes data for your AI assets.

 Roles:

 `sn_value_engine.value_controls_write`

</td><td>

Yes

</td><td>

No

</td><td>

No

</td><td>

No

</td></tr><tr><td>

Feature: Scheduled value jobs

 Description: View, schedule, and rerun Value calculation jobs for your AI assets to keep their value and cost data up to date.

 Roles:

 `sn_value_engine.value_setup_write`

</td><td>

Yes

</td><td>

Yes

</td><td>

No

</td><td>

Yes, for the AI systems they manage

</td></tr></tbody>
</table>**Related topics**  


[Feature access by role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-feature-access-by-role.md)

[Components installed with Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-installed-with.md)

[Super Intelligence Control Tower roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-roles.md)

