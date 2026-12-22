---
title: Get Running Services - WMI Enrichment
description: The Security Incident Response - Get Running Services workflow gathers running services on a configuration item added to a security incident.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/get-running-services-via-pwrshell-activity.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Get Running Services workflow, Security Incident Response Orchestration workflows and activities, Understand Security Incident Response Orchestration workflows and workflow templates, Security Incident Response Orchestration, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Get Running Services - WMI Enrichment

The **Security Incident Response - Get Running Services** workflow gathers running services on a configuration item added to a security incident.

The **Get Running Services - WMI Enrichment** activity is launched automatically to retrieve running services information for a Windows host.

## Input variables

Input variables determine the initial behavior of the activity.

|Variable|Description|
|--------|-----------|
|target \[string\]|The fully qualified domain name \(FQDN\) of the target system.|

## Output variables

The output variables contain data that can be used in subsequent activities.

<table id="table_bnj_jfy_jr"><thead><tr><th>

Variable

</th><th>

Description

</th></tr></thead><tbody><tr><td>

response \[string\]

</td><td>

A JSON string representing the current running services on the target system.

 JSON data includes:

 -   **name**

The name of the service

-   **pid**

The process identifier of the running service

-   **service\_type**

\(Optional\) The type of running service.

-   **start\_name**

The system name for the service

-   **path**

The file path of the running service executable

-   **start\_mode**

The start mode of the running service.

-   **display\_name**

The name of the running service as it appears to the user


</td></tr></tbody>
</table>## Restrictions

The MID Server must support **PowerShell**.

SHA-256 hash requires PowerShell V4.

**Parent Topic:**[Security Incident Response - Get Running Services workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/get-running-services-workflow.md)

