---
title: Configure Remove App Restriction capability in Microsoft Defender for Endpoint
description: If needed, remove the restrictions of any application on the device.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/remove-app-restriction-capability-ms-defender.html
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

# Configure Remove App Restriction capability in Microsoft Defender for Endpoint

If needed, remove the restrictions of any application on the device.

## Before you begin

Role required: sn\_si.admin or sn\_si.analyst

|Input|Description|
|-----|-----------|
|Comment|\(Required: Comment to associate with the action\)|

## Procedure

1.  Navigate to **Security Incidents** &gt; **Show All Incidents**.

2.  Select the security incident that you want to review with the Microsoft Defender for Endpoint information.

    1.  In the related links section, select **Run Additional Actions on Endpoint**.

    2.  Browse and select the **Remove App Restriction** capability.

    Alternatively, you can perform the following steps:

    1.  In the related lists section, select **Show All Related Lists**.
    2.  Select the **Configuration Item** related list.
    3.  Select the added configuration items.
    4.  Select **Run Additional Actions on Endpoint**.
    The Additional Comment input field is displayed.

3.  To remove app restriction, select **Run Additional Action**.

4.  View the automation activities of the execution, and validate them.

5.  Validate the status of the action on the Additional Actions on Endpoint related lists.


**Parent Topic:**[Additional Configurations in Microsoft Defender for Endpoint](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/additional-configurations-in-defender.md)

**Related topics**  


[Configure Isolate Host capability in Microsoft Defender for Endpoint]()

[Configure Remove Host Isolation capability in Microsoft Defender for Endpoint]()

[Configure Run Antivirus Scan capability in Microsoft Defender for Endpoint]()

[Configure Restrict App Execution capability in Microsoft Defender for Endpoint]()

[Configure Get Related Machines from Defender Capability in Microsoft Defender for Endpoint]()

[Configure Stop and Quarantine File capability in Microsoft Defender for Endpoint]()

