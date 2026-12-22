---
title: Microsoft Sentinel integration
description: Threat Intelligence Security Center for Microsoft Sentinel offers several capabilities, including importing observables from TISC to Sentinel, enriching Sentinel incidents with details of related observables, and also allow exporting observables from Sentinel to TISC.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/tisc-sentinel-integration.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Microsoft Sentinel integration, import observables, Sentinel incidents, entity enrichment]
breadcrumb: [TISC Security Tools integrations, TISC Integrations, Integrate, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Microsoft Sentinel integration

Threat Intelligence Security Center for Microsoft Sentinel offers several capabilities, including importing observables from TISC to Sentinel, enriching Sentinel incidents with details of related observables, and also allow exporting observables from Sentinel to TISC.

**Note:** On Microsoft Sentinel, observables are referred as entities.

## Prerequisites

**Dependencies**

The **Threat Intelligence** solution from Microsoft Sentinel Content Hub must be installed.

<table id="table_yg1_hpw_c2c"><thead><tr><th>

Application

</th><th>

Roles and Permissions

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Microsoft Sentinel-specific roles

</td><td>

1.  Logic App Contributor
2.  Microsoft Sentinel Contributor

</td><td>

1.  To install the required playbooks on a Resource Group level.
2.  Interact with Microsoft Sentinel playbooks.

 For more information, see [Roles and Permissions](https://learn.microsoft.com/en-us/azure/sentinel/roles#roles-and-permissions-for-working-in-microsoft-sentinel) in Microsoft Sentinel.

</td></tr><tr><td>

Threat Intelligence Security Center

</td><td>

sn\_sec\_tisc.api\_azure\_sentinel\_solution

</td><td>

User configured in the TISC Custom Connector should have this role to allow access to TISC APIs.

</td></tr></tbody>
</table>-   **[TISC playbook templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-playbook-templates.md)**  
This section describes the playbook templates that are shipped with TISC Sentinel solution.

**Parent Topic:**[TISC Security Tools integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-edr-integrations.md)

