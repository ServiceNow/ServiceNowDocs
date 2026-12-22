---
title: System properties to send data
description: Control whether observables and enrichment results are sent from Security Incident Response to TISC manually, automatically, or not at all.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/tisc-integrations-system-properties.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: reference
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [system properties, send data to tisc, automatic push, threat intelligence security center, security incident response]
breadcrumb: [Send data from SIR Workspace to TISC, TISC integration within SIR Workspace, Working with Security Incident Records, Use, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# System properties to send data

Control whether observables and enrichment results are sent from Security Incident Response to TISC manually, automatically, or not at all.

## Key considerations

The system properties for TISC integrations provide advanced configuration options on how the application handles observables and enrichments.

The following system properties control sending data from SIR to TISC.

**Note:** When an automatic property is false, security analysts send that data manually with the **Send Observable To TISC** or **Send Results To TISC** actions.

|Property|Description|Default|
|--------|-----------|-------|
|`sn_ti.allow_observable_and_enrichment_records_push`|Turns sending data to TISC on or off. When false, the **Send Observable To TISC** and **Send Results To TISC** actions are hidden, and no data is sent automatically.|true|
|`sn_ti.automatic_push_observable_to_tisc`|When true, observables are sent to TISC automatically when they're associated with a security incident, and the **Send Observable To TISC** action is hidden.|false|
|`sn_ti.automatic_push_threat_lookup_results_to_tisc`|When true, threat lookup results are sent to TISC automatically, and the **Send Results To TISC** action is hidden on the threat lookup results list.|false|
|`sn_ti.automatic_push_sighting_results_to_tisc`|When true, sighting search results are sent to TISC automatically, and the **Send Results To TISC** action is hidden on the sighting search results list.|false|
|`sn_ti.automatic_push_enrichement_results_to_tisc`|When true, observable enrichment results are sent to TISC automatically, and the **Send Results To TISC** action is hidden on the observable enrichment results list.|false|

**Note:**

Even when sending is turned on, users also need the sn\_sec\_tisc.sir\_enrichment\_data\_writer role to see the **Send Observable To TISC** and **Send Results To TISC** actions.

These properties control only data pushed from SIR to TISC. To bring a TISC observable into a security incident, use the **Create and Link to SI** action instead. For more information, see [Link and unlink TISC records to a security incident](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/tisc-link-unlink-records-sir.md).

**Parent Topic:**[Send data from SIR Workspace to TISC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/send-sir-to-tisc.md)

**Related topics**  


[Add security incident to TISC case]()

[Add observables to TISC Case]()

[Send Observables to TISC]()

[Send Threat Lookup to TISC]()

[Send Sighting Search to TISC]()

[Send Observable Enrichment to TISC]()

