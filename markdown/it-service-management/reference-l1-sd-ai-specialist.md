---
title: Reference for L1 IT Service Desk AI Specialist
description: Reference for L1 IT Service Desk AI Specialist provides additional information about related properties and roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/reference-l1-sd-ai-specialist.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [reference]
breadcrumb: [L1 IT Service Desk AI Specialist, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Reference for L1 IT Service Desk AI Specialist

Reference for L1 IT Service Desk AI Specialist provides additional information about related properties and roles.

These properties are associated with the L1 IT Service Desk AI Specialist.

## System properties

<table><thead><tr><th>

Property name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_itsm\_l1\_ais.advanced\_search\_config.enable

</td><td>

Enable for Advanced Search Params. Default is true.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.attachment\_lookup\_limit

</td><td>

Maximum number of attachment sys\_ids the DARE agent collects for a single case. Falls back to 10 when unset or invalid. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.awaiting\_info.enabled

</td><td>

When true, the AI Specialist may park a task in Awaiting Info and ask the requester a clarifying question. When false, the task is escalated to a human engineer instead. Default is false.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.confidence\_parameters

</td><td>

The threshold parameters used after the resolution process to determine whether to route to a human agent or post a solution. Default is \{ "final\_confidence\_threshold" : "70", "raw\_score\_formula" : "0.35\*ES + 0.35\*AP + 0.30\*SE", "fds\_formula" : "clamp\( raw\_score - 0.6\*UC\_penalty , 0 , 100 \)" \}.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.docintel.max\_polls

</td><td>

Maximum number of 2-second polls for completed Doc Intel attachment summaries before the callback handler gives up. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.docintel.wait\_timeout\_seconds

</td><td>

Seconds to wait for the Doc Intel task to be processed before the callback handler gives up. Default is 120.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.enable\_procedural\_memory

</td><td>

Controls whether the AI Specialist stores and retrieves learned patterns from past executions \(procedural memory\). Default is false.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.enforce\_caller\_kb\_access

</td><td>

When true, before a proposed solution is shown to the caller, the AI Specialist verifies the caller has access to every KB or catalog article cited in it. If the caller lacks access, the proposal is posted to work notes and the task is reassigned to a human agent instead. Default is true.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.filter\_tse.classification

</td><td>

Comma-separated classification values, for example cannot\_perform, used to filter the active action criteria records when Filter TSE is enabled. Leave empty to include all classifications. Default is empty.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.filter\_tse.enabled

</td><td>

Master on/off switch for the Filter TSE step. When false, no action criteria are applied. Default is false.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.filter\_tse.severity

</td><td>

Comma-separated severity values, for example critical,high, used to filter the active action criteria records when Filter TSE is enabled. Leave empty to include all severities. Default is empty.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.glide.ui.autoresolve.time

</td><td>

Number of days after which incidents the AI specialist placed On Hold \(awaiting the requester, or with a proposed solution\) are resolved automatically. Default is 2.

 Zero \(0\) deactivates this feature.

 Requires both Awaiting info and Closed to be mapped in Map AI specialist states to record states.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_cmdb\_assigned\_limit

</td><td>

Maximum number of configuration items fetched for the caller during ZTSD field prediction. Default is 25.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_cmdb\_loc\_dept\_limit

</td><td>

Maximum number of configuration items fetched by location or department during ZTSD field prediction. Default is 100.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_diverse\_offering\_limit

</td><td>

Maximum number of offerings queried when building a diverse offering set during ZTSD field prediction. Default is 100.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_max\_candidates

</td><td>

Maximum number of service, offering and CI candidates returned by ZTSD field prediction. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_max\_cis\_per\_offering

</td><td>

Maximum number of configuration items retained per offering during ZTSD field prediction. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_max\_offerings\_per\_service

</td><td>

Maximum number of offerings retained per service during ZTSD field prediction. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_offering\_fetch\_limit

</td><td>

Maximum number of service offerings fetched per query during ZTSD field prediction. Default is 25.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_rag\_similar\_limit

</td><td>

Maximum number of similar incidents retrieved by AI Search during ZTSD field prediction. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.incident\_assist\_related\_ci\_limit

</td><td>

Maximum number of related child or parent configuration items fetched per offering during ZTSD field prediction. Default is 20.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.internal\_knowledge\_base\_id

</td><td>

An array of Knowledge Base sys\_ids that are internal. Default is an empty array.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.invoke\_router

</td><td>

JSON configuration for routing invocation decisions, including the default routing decision. Default is \{ "invoke\_router": false, "default\_routing\_decision": "attempt\_resolution" \}.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.l1sd\_ais.kft.dedup.lookback.days

</td><td>

Number of days to look back when checking for duplicate Knowledge Feedback Tasks. Set to 0 to disable deduplication. Default is 7.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.mms.max\_polls

</td><td>

Maximum number of 2-second polls the MMS Attachment Extraction subflow waits for MMS results before returning status polls\_exhausted. Default is 10.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.post\_reassignment\_template

</td><td>

When true, posts the reassignment template to the customer before routing to TSE. When false, skips template posting. Default is true.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.redact\_structured\_pii

</td><td>

Controls whether structured PII \(emails, phone numbers, SSNs\) is redacted from text before saving to the incident record. Default is true.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.reopen\_rate.thresholds

</td><td>

JSON thresholds for reopen rate coloring on the KB usage dashboard. Values are percentages. Reopen rates at or above critical show red, at or above warning show amber. Default is \{"warning": 10, "critical": 21\}.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.routing.min\_evidence\_count

</td><td>

Minimum number of corroborating evidence incidents required before a cross-group routing recommendation fires. Default is 2.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.search\_config

</td><td>

JSON object defining the complete RAG search configuration: embedding models, chunking, reranking, bucket configs, search profile. Default is a JSON object defining the E5FT and EMBGEMMAFT models and their sources.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.telemetry.metrics.enabled

</td><td>

Master switch for this app's OpenTelemetry metric publishing \(IncidentL1AISMetricsCollectorSNC\). Set to false to stop the run-lifecycle counters without uninstalling or deactivating the sn\_telemetry\_conf\_metric records. Independent of the platform-wide glide.telemetry.metrics.enabled. Default is true.

</td></tr><tr><td>

sn\_itsm\_l1\_ais.user\_access\_criteria\_enabled

</td><td>

If this is enabled, the AI Specialist filters out user-restricted KB article content in its resolution phase. Default is true.

</td></tr><tr><td>

com.glide.agentic\_processes\_view.enabled

</td><td>

Controls whether the agentic processes sidebar appears on Service Operations Workspace and UI16 views. Set to false to hide the sidebar. Default is true.

</td></tr></tbody>
</table>