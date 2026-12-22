---
title: View extracted MITRE ATT&amp;CK Techniques
description: MITRE ATT&amp;CK Technique Extraction method describes how the extraction methods are performed and associated techniques are verified for observables, objects, and RSS feeds.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/mitre-extraction-method.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [MITRE ATT&amp;CK extraction, MITRE techniques, RSS feed extraction, threat lookup enrichment]
breadcrumb: [MITRE ATT&amp;CK Technique Extraction Rules, About Rules Engine in TISC, Administer, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# View extracted MITRE ATT&amp;CK Techniques

MITRE ATT&amp;CK Technique Extraction method describes how the extraction methods are performed and associated techniques are verified for observables, objects, and RSS feeds.

## View MITRE ATT&amp;CK techniques for Observables/ Objects

-   The extraction rules for data sources \(threat lookups are not applicable\) are processed whenever an entity \(for example, observable source or object source\) source record gets created.
-   The rules are applicable for any fields within the entity source record \(except date, number fields, and Usage category and Attack phases\).
-   The extracted MITRE techniques are associated to the corresponding entity record and you view the records in the MITRE techniques related list in the **Related Records** tab.

    **Note:** The MITRE techniques are first extracted and associated to the entity source record then the techniques associations are de-duplicated and aggregated to the parent entity record.


To view the techniques for observables and objects:

1.  Navigate to **Workspaces** &gt; **Threat Intelligence Security Center** &gt; **Threat Intel Library** &gt; **Observables**
2.  Select any Observable record.
3.  Go to **Related Records** tab.
4.  Select **MITRE Techniques** section to view the extracted MITRE ATT&amp;CK techniques.
5.  Click on the MITRE technique ID to view the MITRE technique association record. The **Sources** column displays all the sources \(separated by a comma if there are one or more sources\) which are associated to the entity source record on which the MITRE extraction is performed.

    **Note:** If the same tactic and technique IDs are extracted from multiple sources then only one tactic and technique association record is displayed and the **Sources** column displays all the extracted sources.

6.  For troubleshooting, you can view the MITRE Extraction rule which was responsible for extraction of the tactic and technique associations by navigating to the **Technique Source Relations**.

    **Note:** Make sure to add the **Extraction Rule** column using the **List Actions** icon in case if you don't see the Extraction Rule column.


The extraction rules for threat lookups or observable enrichment are processed whenever the threat lookup observable enrichment result or observable enrichment record is record is created for any observable for which **Run threat lookup** or **Run observable enrichment** action is triggered and the extraction is performed only on the raw data \(raw\_data field\) payload which is available in the threat lookup result or observable enrichment record.

## View MITRE ATT&amp;CK techniques for RSS feeds

-   Whenever an RSS feed record is created or updated, the MITRE ATT&amp;CK technique extraction rules are processed.
-   The rules are applicable for any fields within the RSS feed record \(except date, number fields, and Attack phases\).
-   The extracted MITRE techniques are associated to the corresponding RSS feed record and you can view these records in the **MITRE techniques** related records list in the **Related Records** section.
-   The extracted techniques are stored as entity-level MITRE technique associations rather than source-level associations. When you upgrade, the technique associations that already exist on your RSS feed records are moved to the entity-level records.

1.  Navigate to **Workspaces** &gt; **Threat Intelligence Security Center** &gt; **Threat Intel Library** &gt; **RSS Feeds** &gt; **All RSS Feeds**
2.  Select any RSS feed record.
3.  Go to **Related Records** tab.
4.  Select **MITRE Techniques** to view the extracted MITRE ATT&amp;CK techniques.
5.  Click on the **MITRE technique ID** to view the MITRE technique association record.
6.  For troubleshooting, you can view the MITRE Extraction rule which was responsible for extraction of the tactic and technique associations.

**Note:**

-   If there is no tactic ID present in the extracted entity \(observable or object\) source or threat lookup result for any MITRE ATT&amp;CK technique, then the technique associations are created for all the tactics that are associated to the corresponding technique in the MITRE repository.
-   If there is any tactic ID present in the extracted entity \(observable or object\) source or threat lookup result for any MITRE ATT&amp;CK technique, then the technique associations is specifically created only for all that extracted tactic\(s\) that are associated to the corresponding technique in the MITRE repository.

**Note:**

Technique associations are created only for the tactic and technique pairs that MITRE currently maps. A pair that MITRE has stopped mapping is excluded from the extraction results and from the counts on the MITRE ATT&amp;CK framework. For more information, see [Review revoked MITRE tactic and technique associations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-review-revoked-mitre-associations.md).

