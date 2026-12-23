---
title: Deactivate Agent Affinity
description: Deactivate Agent Affinity if you do not want Agent Affinity to assign work assignments to agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/advanced-work-assignment/awa-deactivate-agent-affinity.html
release: zurich
product: Advanced Work Assignment
classification: advanced-work-assignment
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Configure, Advanced Work Assignment, Manage people and work, Conversational Interfaces]
category: translation-type:source
---

# Deactivate Agent Affinity

Deactivate Agent Affinity if you do not want Agent Affinity to assign work assignments to agents.

## Before you begin

Role required: awa\_admin or admin

## Procedure

1.  In the navigation filter, enter `sys_properties.list`.

    The entire list of properties in the System Properties \[sys\_properties\] table appears.

2.  In the **Search** field, enter `glide.awa.agent_affinity.enabled`.

3.  Click **glide.awa.agent\_affinity.enabled**.

4.  On the system property screen, change **Value** from **true** to **false** and click **Update**.

    Agent Affinity is now deactivated.


**Parent Topic:**[Configuring Advanced Work Assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/advanced-work-assignment/installing-awa.md)

