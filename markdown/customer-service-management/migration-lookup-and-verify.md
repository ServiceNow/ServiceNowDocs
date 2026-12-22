---
title: Lookup and Verify
description: Lookup and Verify helps agents identify and authenticate a caller at the start of an interaction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-lookup-and-verify.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Lookup and Verify

Lookup and Verify helps agents identify and authenticate a caller at the start of an interaction.

## Before you begin

Role required: workspace\_admin or admin

-   Confirm that CRM Workspace Lookup and Verify is active. It's installed with the Customer Service plugin. For more information, see [Install CSM/FSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migration-install-csm-config-ws.md).
-   Determine whether caller verification already happens earlier in your process, for example in an IVR system. Where possible, use an automated authentication method to select the **Verified** check box on the interaction record, because it's the most reliable way to verify callers.
-   Decide which users the feature applies to: contacts, consumers, or both.

## About this task

Lookup and Verify gives agents a guided way to find a caller's record and confirm their identity, for example on a phone interaction. It records that verification took place.

**Procedure**

## Procedure

1.  Navigate to **All** &gt; **Workspace Experience** &gt; **Lookup and Verify** &gt; **Configuration**.

2.  Open the configuration for the users that the feature applies to: **Contact lookup**, **Consumer lookup**, or both.

    Both configurations are inactive in the base system.

3.  Select the **Active** check box, and then select **Update**.

    The verification screens for contacts and consumers are provided in the base system for CSM Configurable Workspace, so you don't need to build them.

4.  Open an interaction record in CSM Configurable Workspace as an agent and confirm that you can find and verify the caller.

    Agents open Lookup and Verify from the **Verify Contact** or **Verify Consumer** icon in the contextual side panel. On some interaction record pages, such as chat, voice, and email, the Lookup card on the record page replaces the side panel option.


## What to do next

For full configuration details, see [Lookup and verify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/lookup-and-verify-overview.md).

