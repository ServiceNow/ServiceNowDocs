---
title: Add observables to TISC Case
description: Use this section to add security incidents or observables to a TISC case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/tisc-si-case.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Working with TISC Context, TISC integration within SIR Workspace, Working with Security Incident Records, Use, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add observables to TISC Case

Use this section to add security incidents or observables to a TISC case.

## Before you begin

Role required: sn\_si.analyst, sn\_sec\_tisc.case\_write

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Incident Response Workspace** &gt; **Security Incidents** &gt; **All**.

2.  Locate and open any specific security incident that you're investigating.

    This can also be done by searching for the incident ID or filtering using **Quick Filters** section or browsing through an incident state.

3.  Select **TISC Context** tab.

    **Note:**

    The list of TISC cases is labeled **TISC Cases**. In earlier releases this list was labeled **Cases**.

4.  Select **Add to TISC Case** button.

    Add to TISC Case dialog box displays and this only shows the TISC cases where the record is not already associated.

5.  Select the observables.

6.  Select case\(s\) and select **Add** to add the cases to the observables and associate them to the security incident.

    \[Omitted image "tisc-sirw-add-to-tisc-case.png"\] Alt text: Add to TISC Case from SIR Workspace.

    **Note:** If you don't have an existing case, select **Create new TISC Case** to create one.

    The following confirmation messages are displayed:

    -   The following observables are added as artifacts successfully.
    -   The following observables are sent to TISC and will be subsequently be added to the selected TISC case\(s\) records.
    **Note:** The processing and association of the observables activities are posted in the activity stream as and when the association is completed.

7.  View the associated case records by logging into Threat Intelligence Security Center workspace for further steps.

    For more information see, [TISC integration with SIR Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-integration-with-sir-workspace.md).

    **Note:**

    From the Security Incident Response Workspace, you can also associate observables to case records from the **Investigation** and **Related Records** tabs.

    **Note:** To associate observables from **Investigation**, follow the following procedure and to associate from **Related Records** explained here [Add observables to TISC Case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/observables-to-case.md).You can also navigate to the **Investigation** tab, and navigate to the **Entry Points Lists** section displayed on the left side of the page and select **Associated Observables** to add observables to TISC case.


**Parent Topic:**[Working with TISC Context](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/working-with-tisc-context.md)

**Related topics**  


[Enable security incidents for vulnerabilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/tisc-view-security-context.md)

