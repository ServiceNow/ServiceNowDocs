---
title: Manage Matrices
description: Manage the matrices that are imported from the MITRE TAXII collections. Matrices are a collection of tactics and techniques. You can view the matrices to review if your collections are available in the MITRE-ATT&amp;CK repository.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/tisc-manage-matrices.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [manage matrices, MITRE ATT&amp;CK matrix, tactics and techniques]
breadcrumb: [MITRE-ATT&amp;CK repository, TISC Library Repository, Threat Intel Library, Use, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Manage Matrices

Manage the matrices that are imported from the MITRE TAXII collections. Matrices are a collection of tactics and techniques. You can view the matrices to review if your collections are available in the MITRE-ATT&amp;CK repository.

## Before you begin

Role required: sn\_sec\_tisc.analyst

## Procedure

1.  After you enable the MITRE ATT&amp;CK related feed data sources which are available in the base system, click **Execute Now** to run the integrations and fetch the MITRE related information.

    For more information on enabling the integrations

2.  To view the MITRE ATT&amp;CK Repository data, navigate to **Workspaces** &gt; **Threat Intelligence Security Center** &gt; **Threat Intel Library** &gt; **MITRE ATT&amp;CK**.

    The MITRE ATT&amp;CK related records are displayed. By default all the records are in enabled state.

    **Note:** You can enable only those matrices that are relevant to your organization.

    **Note:**

    A matrix name includes the MITRE ATT&amp;CK collection version that the matrix was ingested from, so that you can tell which MITRE release the data reflects. For example, Enterprise ATT&amp;CK \(v18.0\).

3.  Select any Matrix record and click **Disable** if you want to disable any specific record.

4.  Alternatively, you can create new matrices record by clicking **New** to manually to create the MITRE ATT&amp;CK matrices.

5.  Fill in the fields appropriately.

    |Field|Description|
    |-----|-----------|
    |Name|Enter the name of the matrix.|
    |Source|Specifies the threat source from which this record is created.|
    |MITRE Collection Version|Version of the MITRE ATT&amp;CK collection that this matrix was ingested from. The value is set during ingestion and appears in the matrix name.|
    |Active|Select this check box to active the matrix record.|
    |Created Time In Source|Specifies the time the object is created in the source.|
    |Modified Time In Source|Specifies the time the object is modified in the source.|
    |Description|A description that provides more details and context about the intrusion set, potentially including its purpose and its key characteristics.|
    |**Insights**|
    |Notes|Any additional information related to the mitigation.|
    |**Additional Information**|
    |Additional Context|Add any additional context for this object type.|
    |Comments|Add any comments that you might have in addition.|


**Parent Topic:**[MITRE-ATT&amp;CK repository](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-mitre-att-ck-framework-overview.md)

