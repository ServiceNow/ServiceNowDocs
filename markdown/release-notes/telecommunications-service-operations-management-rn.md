---
title: Telecommunications Service Operations Management \(TSOM\) release notes
description: The ServiceNow Telecommunications Service Operations Management \(TSOM\) application empowers communication service providers to proactively monitor, analyze, and resolve network and service issues before they impact customers. See the following sections for release notes by version.Report on more alarm attributes from supported alarm sources, keep exact alarm times, and load 5G inventory without import errors.Collect power and environmental metrics from colocation datacenters with new Equinix, Digital Realty, OpsInsight, and StackInfra pull connectors.Monitor Mobile Private Network \(MPN\) performance with new connectors for latency, security logs, and health status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/telecommunications-service-operations-management-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [MPN, alarm, Meraki, Equinix, Digital Realty, OpsInsight, StackInfra, data center power metrics, MPN, Mobile Private Network, latency, RAG status, security log]
breadcrumb: [Telecommunications, Media, and Technology release notes, Product release notes]
---

# Telecommunications Service Operations Management \(TSOM\) release notes

The ServiceNow® Telecommunications Service Operations Management \(TSOM\) application empowers communication service providers to proactively monitor, analyze, and resolve network and service issues before they impact customers. See the following sections for release notes by version.

## About Telecommunications Service Operations Management

-   Proactively identify and resolve network and service issues before they impact customers, reducing mean time to detect \(MTTD\) and mean time to resolve \(MTTR\).
-   Gain end-to-end visibility into how network and infrastructure issues affect customer-facing services, and prioritize remediation based on business impact.
-   Reduce operational noise and streamline resolution with event correlation, guided workflows, and automated remediation.
-   Integrate seamlessly with existing network monitoring and telemetry systems using open standards and TM Forum-aligned APIs.
-   Build and maintain a telecom-aware CMDB that links infrastructure, services, and configuration items for accurate root cause analysis.

See [Exploring Telecommunications Service Operations Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/exploring-tsom.md) for more information.

## Activation and other requirements

**Note:** Telecommunications Service Operations Management is available in the ServiceNow Store. For details, see the following activation information.

-   **Activation information**

    Request and activate the Telecommunications Service Operations Management \(com.sn\_tsom\_core\) plugin. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


## Localization

-   **Localization information**

    Telecommunications Service Operations Management does not include dedicated language packs. Language support relies on the base system language plugins active on your instance.


**Parent Topic:**[Telecommunications, Media, and Technology release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/technology-industry-rn-landing.md)

## Version 4.2

Report on more alarm attributes from supported alarm sources, keep exact alarm times, and load 5G inventory without import errors.

### What's changed

-   **Supported alarm source attributes on alerts**

    Report and analyze alarms from supported alarm sources by nine more attributes, which now appear on the alert: **Node\_type**, **businessService**, **Account\_ID**, **Customer\_Name**, **Vendor**, **Assurance\_ID**, **opCo**, **customer**, and **externalAlarmId**.

-   **Alarm time precision**

    Alarm raised, reported, and cleared times now keep their milliseconds instead of being rounded to whole seconds.

-   **MPN alarm collection**

    Mobile Private Network \(MPN\) alarm collection no longer fails and drops alarms when it checks for stale alarms.

-   **5G inventory import**

    5G session management function records now import without conflicting with existing SD-WAN service records.

-   **Meraki device firmware version**

    Meraki discovery now populates the firmware version for IP cameras and industrial sensors.


## Version 4.1

Collect power and environmental metrics from colocation datacenters with new Equinix, Digital Realty, OpsInsight, and StackInfra pull connectors.

### What's new

-   **[Equinix pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/set-up-connector-instance-equinix.md)**

    Collect power metrics at the cabinet and circuit levels, environmental metrics at the zone level, and system alerts from Equinix datacenters. Metrics bind to your existing CMDB CIs instead of creating new CIs, and the connector forwards system alerts as events. For the full list, see [Equinix connector metrics and alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/equinix-connector-metrics.md).

-   **[Digital Realty pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/set-up-connector-instance-digitalrealty.md)**

    Collect power and equipment metrics from Digital Realty datacenter sites.

-   **[OpsInsight pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/set-up-connector-instance-opsinsight.md)**

    Collect power and environmental metrics from OpsInsight datacenter facilities.

-   **[StackInfra pull connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/set-up-connector-instance-stackinfra.md)**

    Collect per-device power metrics from StackInfra datacenter devices.


### What's changed

-   **Integration Launchpad tiles for datacenter connectors**

    Find and configure the Equinix, Digital Realty, OpsInsight, and StackInfra pull connectors from the Integration Launchpad in Service Operations Workspace.

-   **MPN collection cursor**

    The Mobile Private Network \(MPN\) alarm, key performance indicator \(KPI\), and red, amber, and green \(RAG\) status connectors now track collection by the time each record reaches Elasticsearch. Records that arrive late are no longer missed, and records are no longer collected twice.

-   **[MPN binding across sites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/configure-mpn-rag-status-collection.md)**

    RAG status and KPI metrics now bind to the right CI when several sites use the same element names. KPI metric identifiers no longer include a timestamp.

-   **Meraki pull connector recovery**

    When collection fails for one customer, the connector now recovers missed time windows for that customer only, instead of for every customer in the allow list. Recovery also follows changes to the allow list and uses the full collection interval to calculate how far back to recover.

-   **Meraki network service instances**

    Network service instances with an empty description no longer fail validation during Meraki discovery.


## Version 4.0

Monitor Mobile Private Network \(MPN\) performance with new connectors for latency, security logs, and health status.

### What's new

-   **[Elastic event pull connectors for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/configure-mpn-connectors-for-events-and-metrics.md)**

    Collect metrics, including latency KPIs, from Med, Elastic, Prometheus, and Netcool KPI domains using a configurable Mobile Private Network \(MPN\) pull connector. Published metrics feed assurance monitoring and analytics.

-   **[MPN Latency Metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/mpn-latency-dashboard.md)**

    Monitor UE-to-switch latency and related KPIs across MPN-connected devices with combined and per-KPI trend views, an instance summary table, and a last-recorded-value panel.

-   **[Security log collection for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/configure-security-log-collection-for-mpn.md)**

    Collect MPN security logs with an out-of-box Health Log Analytics Elasticsearch data input. Raw logs are converted into structured log records for triage and analysis.

-   **[MPN health status collection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/configure-mpn-rag-status-collection.md)**

    Collect and aggregate red/amber/green health status from MPN Elastic index data at the tower and site level. Customize rules for calculating status based on your requirements.


### What's changed

-   **[Fortinet discovery with large port counts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecom-discovery-via-fortinet.md)**

    Fortinet devices with more than 600 ports no longer fail discovery due to memory constraints. Ports are now processed in batches to prevent out-of-memory errors.


