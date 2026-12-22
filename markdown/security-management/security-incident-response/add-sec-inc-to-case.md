---
title: Add a security incident to a security case
description: If you determine that a security incident requires a higher level of analysis, add it to a new or existing case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/add-sec-inc-to-case.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Record creation from security incidents, Security incident creation, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add a security incident to a security case

If you determine that a security incident requires a higher level of analysis, add it to a new or existing case.

## Before you begin

The Threat Intelligence plugin must be activated to use Security Case Management.

Role required: sn\_ti.case\_user\_write

## Procedure

1.  Navigate to the security incident that requires escalation by selecting **Security Incident** &gt; **Incidents** &gt; **Assigned to Me**, and open the security incident.

2.  Select the more actions icon \(\[Omitted image "more-actions-icon.png"\] Alt text: and select **Add to Security Case**.

    The **Add to Security Case** dialog box opens.

3.  If you have a case assigned to you that you want to add this security incident to, select the case in the list, then select **Add**.

4.  If you have one or more cases assigned to you, but want to create a case and assign the security incident to it, select **Create New Case**.

5.  Fill in the fields in the Add to Security Case form.

    |Field|Description|
    |-----|-----------|
    |Case Name|Enter the name of the new security case.|
    |Description|Enter a description for the case.|

6.  Select **Create**.

    A message appears at the top of the security incident, along with a link to the new case.


**Related topics**  


[Security Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/case-mgmt.md)

