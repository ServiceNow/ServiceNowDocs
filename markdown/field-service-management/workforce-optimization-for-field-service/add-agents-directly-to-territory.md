---
title: Add agents to a territory
description: Add agents directly to a territory without adding them to the assignment groups. Enables agents to start working on tasks right away.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/add-agents-directly-to-territory.html
release: brazil
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure resources, Territory Planning, Set up workforce, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add agents to a territory

Add agents directly to a territory without adding them to the assignment groups. Enables agents to start working on tasks right away.

## Before you begin

Role required: sn\_fsm\_tp.territory\_resource\_manager, sn\_fsm\_tp.territory\_edit\_resource\_allocation

## About this task

-   You can add agents to the territory even though its assignment group isn’t added to the territory.
-   Agents can work in a territory for the specified duration.
-   You can define multiple memberships for the same agent if they aren’t overlapping with the same start and end dates.

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Territory Planning** &gt; **Territory**.

2.  From the territories list, open the territory for which you want to assign agents.

3.  In the **Agent Memberships** related list, select **New**.

4.  On the form, fill in the fields.

<table id="table_olb_tzs_stb"><thead><tr><th>

Fields

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Territory

</td><td>

Name of the territory.

</td></tr><tr><td>

Membership type

</td><td>

Agent type for territory, either as primary or secondary agent.

</td></tr><tr><td>

User

</td><td>

Name of agent.

</td></tr><tr><td>

Crew

</td><td>

Name of crew.**Note:** This field appears when the Field Service Crew Operations plugin \(com.snc.fsm\_crew\_scheduling\) plugin is activated.

</td></tr><tr><td>

From

</td><td>

Effective from the date for the agent to start work in the territory.

</td></tr><tr><td>

To

</td><td>

Effective to date for an agent to end work in territory.

</td></tr></tbody>
</table>5.  Select **Submit**.

    The agent is added directly to a territory for the specified duration.


## Result

The agents appear in the **Agent Memberships** related list when you open the territory record. Dispatchers can then assign tasks manually or automatically to agents associated with the territory.

