---
title: Automated creation of zero day vulnerability
description: A zero day vulnerability scenario demonstrates how TISC detects and manages vulnerabilities that have not yet received CVE assignments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/tisc-zero-day-vuln-scenario.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [zero day vulnerability, vulnerability scenario, automated vulnerability creation]
breadcrumb: [Configure Tagging Rules in TISC, About Rules Engine in TISC, Administer, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Automated creation of zero day vulnerability

A zero day vulnerability scenario demonstrates how TISC detects and manages vulnerabilities that have not yet received CVE assignments.

Role required: sn\_sec\_tisc.admin

This feature enables automatic detection and processing of zero day vulnerabilities through configurable tagging rules. For more information, see [Configure Tagging Rules in TISC](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-tag-rules.md).

**Prerequisite**:

Verify that the **RSS Feeds with Zero Day mentions** tagging rule is enabled. This ensures automatic association of the RSS Feeds with the **Vulnerability Intelligence: ZERODAY** taxonomy.

## Zero Day Vulnerability Processing - Vulnerability Source Record Creation

Zero Day Vulnerability Processing - Vulnerability Source Record Creation.

A Vulnerability Source record is automatically created when:

-   an RSS feed record is associated with a specific Zero Day taxonomy value.
-   an RSS feed which is associated with the zero day taxonomy is updated and contains new entities such as CWE IDs, CVE IDs, CPEs, or Product IDs.

**Record identification**: Each Vulnerability Source record is uniquely identified using the RSS feed GUID, ensuring traceability to the original source.

The processing layer creates a zero day vulnerability record for the corresponding vulnerability source record, only when the vulnerability record doesn’t exists.

TISC automatically populates the following fields of Vulnerability Source and Vulnerability record:

|Field|Description|
|-----|-----------|
|Name|Combination of RSS feed GUID and timestamp.|
|Description|Indicates the record is created from the RSS feed, including the GUID reference.|
|Zero day flag|Set to **True**.|
|CVE ID|Populated when exactly one CVE is identified.|
|Additional Context|Includes extracted CVE IDs and Product IDs.|

The following entities are extracted from RSS feeds:

-   CVE IDs \(vulnerabilities\)
-   CWE IDs \(weaknesses\)
-   CPEs and Product IDs \(affected products\)

For more information about the extraction and correlation mechanism, see [KB2936701](https://support.servicenow.com/kb?sys_kb_id=ef0c61718348c3d0cdbbc430feaad32e&id=kb_article_view) article.

