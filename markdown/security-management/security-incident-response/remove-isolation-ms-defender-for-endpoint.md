---
title: Configure Remove Host Isolation capability in Microsoft Defender for Endpoint
description: If needed, remove the isolation of a host that was previously isolated from the network in Microsoft Defender for Endpoint. You can prevent any other malicious activities or potential attacks on other hosts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/remove-isolation-ms-defender-for-endpoint.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [Microsoft Defender for Endpoint, configuration, response actions]
breadcrumb: [Additional Configurations, Microsoft Defender for Endpoint integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure Remove Host Isolation capability in Microsoft Defender for Endpoint

If needed, remove the isolation of a host that was previously isolated from the network in Microsoft Defender for Endpoint. You can prevent any other malicious activities or potential attacks on other hosts.

## Before you begin

|Capability|Required Input|Description|
|----------|--------------|-----------|
|Remove Isolation|Comment|\(Required\) Comment to associate with the action.|

Role required: sn\_si.admin or sn\_si.analyst

## Procedure

1.  Navigate to **Security Incidents** &gt; **Show All Incidents**.

2.  Select the security incident that you want to review with the Microsoft Defender for Endpoint information.

3.  In the Related Links section, select **Run EDR Profile\(s\)**.

4.  Browse and select a profile with **Remove Isolation capability** selected from the list of available profiles, and select **Submit**.

    Alternatively, you can perform the following steps:

    1.  Select **Show All Related Lists** in the related lists section.
    2.  Select the **Configuration Item** related list.
    3.  Select **Remove Isolation** and select the corresponding capabilities.
5.  Validate the automation activity and activities section.

6.  View the data, and validate the isolate host details on the related lists.

7.  Validate the automation activities of the execution.


**Parent Topic:**[Additional Configurations in Microsoft Defender for Endpoint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/additional-configurations-in-defender.md)

**Related topics**  


[Configure Isolate Host capability in Microsoft Defender for Endpoint]()

[Configure Run Antivirus Scan capability in Microsoft Defender for Endpoint]()

[Configure Restrict App Execution capability in Microsoft Defender for Endpoint]()

[Configure Remove App Restriction capability in Microsoft Defender for Endpoint]()

[Configure Get Related Machines from Defender Capability in Microsoft Defender for Endpoint]()

[Configure Stop and Quarantine File capability in Microsoft Defender for Endpoint]()

