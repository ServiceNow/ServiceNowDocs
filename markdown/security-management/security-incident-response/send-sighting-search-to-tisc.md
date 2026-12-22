---
title: Send Sighting Search to TISC
description: Using this feature the security analyst can push the sighting search data from SIR to TISC. Using the TISC Context, the analyst can check if the sighting search data is present in TISC, if not the security analyst can push the data whenever required.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/send-sighting-search-to-tisc.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Send data from SIR Workspace to TISC, TISC integration within SIR Workspace, Working with Security Incident Records, Use, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Send Sighting Search to TISC

Using this feature the security analyst can push the sighting search data from SIR to TISC. Using the TISC Context, the analyst can check if the sighting search data is present in TISC, if not the security analyst can push the data whenever required.

## Before you begin

Role required: sn\_si.analyst

## Procedure

1.  Navigate to the **Related Records** tab on the SIR workspace to perform the TISC integration capability action.

    **Note:**

    -   You can also navigate to the **Investigation** tab, and navigate to the **Entry Points Lists** section displayed on the left side of the page and select **Associated Observables** to perform the push operation.
    -   On the **Investigation** tab, click **View Associated Info** to view all the associated threat lookup, sighting search, and enrichment data for the selected observable. For more information, see [Explore Investigation Canvas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/explore-investigation-in-sir-workspace.md).
2.  Select **Sighting Search** &gt; **Sighting Search Results** to perform the push operation and manually push the data into TISC.

3.  Select one or more Sighting Search Results record.

    \[Omitted image "tisc-sighting-search-sir.png"\] Alt text: Sighting Search

4.  Click **Send Results to TISC**.

    **Note:**

    -   If the selected sighting search observable isn't present in TISC, then in manual mode first the observable is created as observable source and then once source observable creates TISC observable record, the observable record will be automatically associated with the newly created observable. Also, selected sighting search will also be pushed to the newly created threat lookup observable in manual mode.
    -   In an automatic mode, the observables will not be pushed if the observable is present, then the threat lookups will be pushed automatically. If the observables are not present, then the threat lookups will not be pushed.
5.  Select **TISC Context**.

    \[Omitted image "tisc-context-sighting-search.png"\] Alt text: TISC Context - Sightings

    **Note:** :

    -   You will now see the observable that is pushed to TISC from SIR application.
    -   **In a manual push operation**: The observable data can only be pushed if they are linked to the security incidents. Once the observable is pushed from SIR then that data can be identified using sources which will have reference to security incident linked to the observable.
    -   **In an automatic push operation**: The observable or enrichment data will be pushed automatically when it is associated to security incident.
    -   **TISC Context** shows all the SIR associated observable which are also present in TISC.
    -   Using TISC context, the SIR analysts can see all the TISC Enrichment data including Threat Lookups, Sighting Search, and Observable Enrichment Results.
    -   **View Associated Info** will show all the associated observable enrichment data of the selected observables.
6.  Once the record is processed, select the record and click **View Associated info**.

7.  View the results.

8.  Click on any sighting search results record to view the record in the form view, which also shows the push or **Ingestion Type** \(automatic or manual\) and **Source** will be Threat Intelligence Security Center.

    \[Omitted image "tisc-context-view-associated-sighting-search.png"\] Alt text: Sighting search - View associated info


**Parent Topic:**[Send data from SIR Workspace to TISC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/send-sir-to-tisc.md)

**Related topics**  


[System properties to send data]()

[Add security incident to TISC case]()

[Add observables to TISC Case]()

[Send Observables to TISC]()

[Send Threat Lookup to TISC]()

[Send Observable Enrichment to TISC]()

