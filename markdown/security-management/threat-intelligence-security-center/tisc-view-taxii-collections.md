---
title: Viewing TAXII Collections
description: Use this section to view the TAXII collections that are configured as part of TAXII Outbound Server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/tisc-view-taxii-collections.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [TAXII collections, TAXII outbound server, TAXII collection records, remove records]
breadcrumb: [Viewing Threat Intelligence External Sharing, Administer, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Viewing TAXII Collections

Use this section to view the TAXII collections that are configured as part of TAXII Outbound Server.

## Before you begin

Role required: sn\_sec\_tisc.analyst

## Procedure

1.  Navigate to **Workspaces** &gt; **Threat Intelligence Security Center** &gt; **Threat Intelligence Sharing**.

2.  Select **TAXII Outbound Server** &gt; **TAXII Collections**.

3.  Select any desired TAXII collection record to view the records added to the TAXII collections.

4.  Go to **TAXII Collection Records** section.

    All the records added to the TAXII collection are displayed under TAXII Collection Records section.

5.  Select **Remove** button to remove any records from TAXII collection.

    A user with sn\_sec\_tisc.analyst role can only remove records from TAXII collection.

6.  Select the records to be removed and select **Remove**.

    When initiating the removal of TAXII collection records, a confirmation message is displayed prompting you to confirm if one or more records can be removed from intelligence sharing. On confirmation the records are removed and a work notes activity is automatically posted in the Activity Stream providing the details of the removed record\(s\).


**Parent Topic:**[Viewing Threat Intelligence External Sharing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-intel-sharing-module.md)

**Related topics**  


[Viewing Outbound Intelligence]()

[Viewing Inbound Intelligence]()

