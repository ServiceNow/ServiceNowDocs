---
title: Security Posture Control use case: Detecting assets missed by vulnerability assessment tools
description: To detect assets missed by vulnerability assessment tools, the following pre-requisites are required.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/spc-use-case-2.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Security Posture Control, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Security Posture Control use case: Detecting assets missed by vulnerability assessment tools

To detect assets missed by vulnerability assessment tools, the following pre-requisites are required.

For each Service Graph Connector in the list, you can see if that connector is required for monitoring on-prem assets or cloud assets. Depending on your use case, you can choose to activate only the required connectors.

1.  Activate at least one Service Graph Connector from the Vulnerability Assessment category.
2.  Activate at least one Service Graph Connector for ONE of the following categories.
    1.  Directory Services \(Microsoft Active Directory\).
    2.  Endpoint Management: Microsoft Intune or Jamf Device and Endpoint Management.
    3.  Configuration and Patch Management: Microsoft SCCM or IBM Bigfix.
    4.  Cloud Provider: Amazon AWS Cloud, Microsoft Azure, GCP.

        **Note:** If Cloud Discovery is activated, these service graph connector products are not required.

3.  \[Optional\] You can activate Service Graph Connectors for any of the following categories to improve overall coverage, that is, the number of assets that are reported and monitored by Security Posture Control.
    1.  Network Security .
    2.  Networking.
    3.  Infrastructure Monitoring.
    4.  Application Performance Monitoring .

After you verify you have met these prerequisites, you must activate the following policy, Assets not scanned for vulnerabilities. For more information on policies, please refer to [Policies for Security Posture Control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/spc-policies-overview.md).

