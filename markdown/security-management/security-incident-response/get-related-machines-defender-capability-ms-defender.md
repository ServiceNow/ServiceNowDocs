---
title: Configure Get Related Machines from Defender Capability in Microsoft Defender for Endpoint
description: Get the list of related machines of specific observables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/get-related-machines-defender-capability-ms-defender.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [Microsoft Defender for Endpoint, configuration, security incident response]
breadcrumb: [Additional Configurations, Microsoft Defender for Endpoint integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure Get Related Machines from Defender Capability in Microsoft Defender for Endpoint

Get the list of related machines of specific observables.

## Before you begin

**Note:** Supported Observable Types are Domain name, SHA1 hash, and Username.

Role required: sn\_si.admin or sn\_si.analyst

## About this task

You can retrieve the list of machines that have accessed the particular observables. You can store the list on the Microsoft Defender for Endpoint Related Machines Details table. You can trigger the Get Related Machines from Defender capability from the Associated Observables related list.

## Procedure

1.  Navigate to **Security Incidents** &gt; **Show All Incidents**.

2.  Select the security incident that you want to review with the Microsoft Defender for Endpoint information.

3.  In the Related links section, select **Show IoC**.

4.  Select the Associated Observables related list.

5.  Select the associated observables.

6.  From the Actions list, select the **Get Related Machines from Defender** capability.

7.  Validate the automation activity and activities section.

8.  View the data, and validate the Microsoft Defender for Endpoint Related Machines details on the related lists.

9.  View the automation activities of the execution, and validate them.


**Parent Topic:**[Additional Configurations in Microsoft Defender for Endpoint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/additional-configurations-in-defender.md)

**Related topics**  


[Configure Isolate Host capability in Microsoft Defender for Endpoint]()

[Configure Remove Host Isolation capability in Microsoft Defender for Endpoint]()

[Configure Run Antivirus Scan capability in Microsoft Defender for Endpoint]()

[Configure Restrict App Execution capability in Microsoft Defender for Endpoint]()

[Configure Remove App Restriction capability in Microsoft Defender for Endpoint]()

[Configure Stop and Quarantine File capability in Microsoft Defender for Endpoint]()

