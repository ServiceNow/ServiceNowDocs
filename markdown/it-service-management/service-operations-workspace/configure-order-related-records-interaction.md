---
title: Configure the display of requester related records in an interaction
description: For an interaction, ensure that related records of a requester are displayed as intended for Service Operations Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/configure-order-related-records-interaction.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring Interaction Management in Service Operations Workspace, Configuring Service Operations Workspace for ITSM to improve your experience, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure the display of requester related records in an interaction

For an interaction, ensure that related records of a requester are displayed as intended for Service Operations Workspace.

## Before you begin

Role required: admin

View the order of the My Requests - Requested item predicate EVAM view config.

## About this task

The records related to a requester are displayed when an agent views the requester information in an interaction. For information about agent actions on an interaction, see [Work on an interaction in Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/work-on-interaction-sow.md).

## Procedure

1.  Navigate to **All** &gt; **Entity View Action Mapper \(EVAM\)** &gt; **View Definitions** &gt; **View Configurations**.

2.  From the list of EVAM View Configs, select **SOW Related Tasks**.

3.  Edit the order such that it is less than that of the My Requests - Requested item predicate EVAM view config.

4.  Select **Update**.


**Parent Topic:**[Configuring Interaction Management in Service Operations Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/configure-interaction-management-sow.md)

