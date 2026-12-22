---
title: Creating DEX remedial actions
description: Create and manage your custom remedial actions from Check Definitions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/dex-remedial-actions.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: concept
last_updated: "2026-10-23"
reading_time_minutes: 1
keywords: [custom remedial actions, create remedial action, dex remedial actions, check definitions, diagnostic actions, device remediation, remediate device issues, prebuilt remedial actions, local system account]
breadcrumb: [Configure, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Creating DEX remedial actions

Create and manage your custom remedial actions from Check Definitions.

Along with the prebuilt actions, you can create custom remedial actions from Check Definitions. Custom actions enable you to extend DEX remediation capabilities to address issues that are specific to your environment.

To create and manage custom remedial actions, see:

-   [Create a remedial action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/create-remedial-action.md)
-   [Creating PowerShell script-based remedial actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/remedial-actions-ps.md)
-   [Monitor or cancel remedial actions in DEX device page Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/manage-devices-remedial-actions-playbook.md)

Many remedial actions require the Local System account on the end-user device to perform changes that the standard DEX agent account can't. Configure the Local System account requirement as part of agent policy setup before deploying remedial actions to managed devices.

