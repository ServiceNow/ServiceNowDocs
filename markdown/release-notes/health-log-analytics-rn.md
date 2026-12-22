---
title: Health Log Analytics release notes
description: The ServiceNow Health Log Analytics application predicts IT issues before they affect users by ingesting, analyzing, and correlating machine-generated log data in real time. When Health Log Analytics detects a deviation from a normal pattern, it alerts you to a possible business-impacting issue. See the following sections for release notes by version.This release gives operators more flexibility in configuring sustained duration for alerts, automates ITOM Gateway prerequisite configuration through Modern Context Protocol \(MCP\), and adds proactive notifications for missing metrics and token issues, reducing manual configuration and helping teams catch data gaps before they affect alerting.This release enables operators to suppress noisy short-lived anomaly spikes and focus only on continuous issues, and includes enhancements to Smart Parser Gen AI reliability and testing. In addition, admins with access to the ITOM MCP Server Console can use an AI-enabled MCP Client to set up MID-less integrations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/health-log-analytics-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [Health Log Analytics, HLA, release notes, Health Log Analytics, HLA, September 2026, release notes, Sustained Alert, Smart Parser]
breadcrumb: [ITOM AIOps release notes, IT Operations Management release notes, Product release notes]
---

# Health Log Analytics release notes

The ServiceNow® Health Log Analytics application predicts IT issues before they affect users by ingesting, analyzing, and correlating machine-generated log data in real time. When Health Log Analytics detects a deviation from a normal pattern, it alerts you to a possible business-impacting issue. See the following sections for release notes by version.

## About Health Log Analytics

-   Stay ahead of issues with predictive alerts based on anomaly detection.
-   Detect anomalous behavior automatically with log analytics alert rules.
-   Reduce mean time to resolution by accelerating root cause analysis with contextual log data.
-   Simplify log ingestion by processing high-volume log data at scale.
-   Uncover patterns in log data using built-in AI and ML.

See [Health Log Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/hla-landing-page.md) for more information.

## Activation and other requirements

**Note:** Health Log Analytics is available in the ServiceNow Store. For details, see the following activation information.

-   **Activation information**

    Install Health Log Analytics by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


## Accessibility and localization

-   **Localization information**

    The current available languages for Health Log Analytics are US English, UK English, French, German, Italian, Japanese, and Spanish. The default language is US English.


**Parent Topic:**[ITOM AIOps release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/itom-aiops-rn.md)

## Version 41.0.13

This release gives operators more flexibility in configuring sustained duration for alerts, automates ITOM Gateway prerequisite configuration through Modern Context Protocol \(MCP\), and adds proactive notifications for missing metrics and token issues, reducing manual configuration and helping teams catch data gaps before they affect alerting.

### What's new

-   **[Configurable sustain duration for alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/hla-sustained-alert-apply.md)**

    Operators can configure a sustain duration between 15 and 60 minutes, in 5-minute increments, when providing Sustained Alert feedback. The selected duration is displayed on the alert and can be edited.


-   **[Automated ITOM Gateway](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/hla-midless-streaming-setup.md)**

    Health Log Analytics \(HLA\) MCP tools now automate ITOM Gateway prerequisite configuration, replacing the manual setup.


-   **Notification for missing streaming metrics**

    The system displays a warning banner when log streaming metrics aren't being collected, informing users of the issue and recommended actions.

-   **Operator notifications on MID-less token status**

    Expiration dates for OpenTelemetry \(OTEL\) ingest integration tokens now map to status indicators. If a token is expired, activation is blocked and an error message is displayed. Users who have the Event Management admin role can now read ICS token alias records for MID-less data inputs.


### What's changed

-   **Enhanced alert creation validation**

    The alert creation process now validates the existence of related incidents and checks alert content for accuracy, improving reliability and grouping logic.


-   **Improved MCP tool annotations**

    OTEL ingest MCP tools now include annotations and usage hints for improved clarity.


## Version 40.4.0

This release enables operators to suppress noisy short-lived anomaly spikes and focus only on continuous issues, and includes enhancements to Smart Parser Gen AI reliability and testing. In addition, admins with access to the ITOM MCP Server Console can use an AI-enabled MCP Client to set up MID-less integrations.

### What's new

-   **[Sustained Alert feedback](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/hla-sustained-alert-apply.md)**

    Suppress alerts on short-lived anomaly spikes and receive notifications only when an issue persists continuously. Apply Sustained Alert feedback per metric from the Alert Card or Express List \(single or bulk\), setting a fixed duration threshold to define what counts as sustained.

-   **[Smart Parser Gen AI enhancements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/hla-source-type-structure-adjustment.md)**

    Increase confidence in Smart Parser Gen AI alerts by viewing the full parsing and alert generation flow, now backed by expanded automated testing.

-   **[MID-less integration setup through an MCP Client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/hla-mid-less-integrations-concept.md)**

    Admins with access to the ITOM MCP Server Console can use an AI-enabled MCP Client to set up MID-less integrations. You can use any MCP Client, such as AWS Claude, to create MID-less integrations through natural-language prompts, without navigating to the Integrations Launchpad.


### What's changed

-   **ServiceNow Otto®**

    ServiceNow Otto® is the new AI experience brand. This change is reflected in the name of ServiceNow products, including Health Log Analytics. Your product entitlements remain unchanged. Check your entitlements to determine whether you have access to specific features.

-   **Health Log Analytics migration to LogDB for log storage**

    Health Log Analytics stores short-term troubleshooting logs in LogDB instead of Elasticsearch for significantly better compression and faster ingestion. No action is required from your organization. Alerts generated before the transition still appear, but their surrounding logs aren't available because existing log data remains in Elasticsearch. New logs generated after the switch populate normally. If you notice anything unexpected, contact ServiceNow support.


