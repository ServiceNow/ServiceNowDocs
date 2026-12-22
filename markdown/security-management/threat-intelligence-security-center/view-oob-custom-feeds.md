---
title: View Custom Feed
description: View the custom feed that are shipped within the base system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/view-oob-custom-feeds.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [custom feed, CrowdStrike feed, threat feed]
breadcrumb: [View Threat Intel Feeds, Threat Intelligence Feeds, Integrate, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# View Custom Feed

View the custom feed that are shipped within the base system.

## Before you begin

Role required: sn\_sec\_tisc.admin

## Procedure

1.  Navigate to **Workspaces** &gt; **Threat Intelligence Security Center**.

2.  Select **Integrations**.

3.  Select **Custom**.

    The following table lists the default Custom feeds.

    |ThreatFeed|Description|URL|
    |----------|-----------|---|
    |CrowdStrike Feed|Source for getting CrowdStrike Actor, Observable and Reports data.|[https://api.crowdstrike.com](https://api.crowdstrike.com)|

4.  Select **Edit** to edit the feed.


-   **[Configure Premium Threat Feed for CrowdStrike](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/premium-threat-feed-for-crowdstrike.md)**  
The CrowdStrike feed enables users to ingest indicators, actors, reports, malware, vulnerabilities, and their associated context from the CrowdStrike Falcon Intelligence feed into TISC.
-   **[Configure custom MISP API feed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-premium-misp.md)**  
The Malware Information Sharing Platform \(MISP\) API feed enables you to import events from the MISP server, along with their associated attributes and objects, into the TISC library.

**Parent Topic:**[View Threat Intel Feeds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/base-system-threat-intel-feeds.md)

