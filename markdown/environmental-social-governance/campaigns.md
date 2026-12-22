---
title: Campaigns
description: A campaign groups related metrics into one unit for collection and approval, centralizing shared properties such as due dates and entities so you can manage and track them together.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/environmental-social-governance/campaigns.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 4
breadcrumb: [Exploring GRC: Metrics, GRC: Metrics, Operational Sustainability Management]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Campaigns

A campaign groups related metrics into one unit for collection and approval, centralizing shared properties such as due dates and entities so you can manage and track them together.

A campaign brings together metrics that share a group, frequency, and calendar type. These three values define the campaign's metric set and lock once the campaign is published. Entities are added to the campaign separately, as part of its scope, and remain editable even after the campaign is published. An entity already assigned to another campaign with the same group, frequency, and calendar can't be added again. Each entity's scope must be unique across campaigns that share those three values. Shared properties, such as the due date offset, live on the campaign instead of being duplicated across each metric.

Campaigns support manual, calculated, and automated metric types together. Most filters for reviewing a campaign use dropdowns instead of free-text entry, reducing the number of selections approvers must make when reviewing a large campaign. A campaign moves through In progress, Pending publication, and Published states, from setup to release. Each measurement period, the published campaign generates a campaign cycle that carries the actual data collection workflow. The system doesn't create the cycle when you publish. It generates the cycle when the Execute Metrics scheduled job next runs, or when you run **Execute** on a metric. A cycle moves through Data collection, Approval, and Closed states, tracking every metric in the cycle together. When bulk actions are enabled, tasks within a cycle are submitted or approved together. This advances the cycle to its next state as a single unit instead of task by task.

Data owners and approvers are configured separately. A data owner, a single user or group, receives all metric data tasks for the campaign. A campaign supports one or more approver levels that approve in sequence through the GRC: Approver Configurator application. Campaigns support both small, site-level collections and larger, global collections spanning many entities and metrics. When a metric belongs to an active, published campaign, its data tasks inherit the campaign's due date offset and link to the campaign cycle instead of generating independently. If you run a metric before you publish the campaign, the system creates its data and task without linking them to a campaign cycle. After you publish, cycles aren't generated for that period. This doesn't apply to ad hoc data collection tasks, which generate independently of the campaign cycle, even for metrics in an active campaign.

## How campaigns set a metric's run dates

When a metric is part of a published campaign, the campaign controls its schedule. The metric's first run date, next run date, and period date all follow the campaign's dates on the Details tab. If you change the campaign's Next run date, the metric's dates update to match. A metric that hasn't run yet shows its first run date and period date. It gets those dates from the campaign when you add it.

The next run date and the period date do different jobs. The next run date decides when the metric runs. The period date decides which period the collected data covers. The system uses the period date and the metric's frequency to set the start and end of that period. For example, a monthly metric with a period date of January 10 collects data for January 1 to January 31. A metric that isn't in a campaign lets you change the period date before its first run.

**Related topics**  


[Enable campaigns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/enable-campaigns.md)

[Create a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/create-a-campaign.md)

[Add or remove entities and metrics from a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/add-or-remove-entities-and-metrics-from-a-campaign.md)

[Configure data owner and approver assignments for a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/configure-data-owner-and-approver-assignments-for-a-campaign.md)

[Schedule a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/schedule-a-campaign.md)

[Publish a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/publish-a-campaign.md)

[Submit metric data tasks for a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/submit-metric-data-tasks-for-a-campaign.md)

[Manage metric data tasks for a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/manage-metric-data-tasks-for-a-campaign.md)

[Campaign fields and states](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/campaign-fields-and-states.md)

