---
title: Legal basis fields in Privacy Management
description: Complete the entires for each data element in the Legal basis section of a privacy impact assessment. Mark the lawful basis for processing a data element, the operations performed on it, and the nodes that it moves between.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/legal-basis-asmt.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 1
keywords: [legal basis, lawful basis for processing, information object, privacy impact assessment]
breadcrumb: [Respond to an impact assessment, Use smart assessments, Use, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Legal basis fields in Privacy Management

Complete the entires for each data element in the Legal basis section of a privacy impact assessment. Mark the lawful basis for processing a data element, the operations performed on it, and the nodes that it moves between.

The **Legal basis** section lists one row for each data element that you selected in the **Data elements** section.

<table id="table_legal_basis_fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Data element

</td><td>

Personal data element that the row applies to. This field is automatically populated from your selection in the **Data elements** section and cannot be changed.

</td></tr><tr><td>

Date element categories

</td><td>

Categories that the data element belongs to. This field is automatically populated and cannot be changed.

</td></tr><tr><td>

Lawful basis for processing

</td><td>

Lawful basis under which your organization processes the data element in this processing activity \(PA\). The choices are:-   Legal Obligation
-   Legitimate Interests
-   Consent
-   Contract
-   Vital Interests
-   Public Task

This field is set to **None** until you select a basis.

</td></tr><tr><td>

CRUD operations

</td><td>

Operations performed on the information object. The choices are:-   Create
-   Read
-   Update
-   Delete

Select every operation that applies. For example, for an employee onboarding activity that captures bank account details, makes them available to payroll, and deletes them when the employee leaves, select **Create**, **Read**, and **Delete**.

</td></tr><tr><td>

Data coming from

</td><td>

Nodes that send this data element to your processing activity.

</td></tr><tr><td>

Data sent to

</td><td>

Nodes that receive this information object from your processing activity.

</td></tr></tbody>
</table>**Note:** The **Data coming from** and **Data sent to** columns list only the nodes that the **Hierarchy** section identifies as upstream and downstream of this processing activity. If a node is missing from either column, check its relationships in the **Hierarchy** section.

**Parent Topic:**[Respond to privacy impact assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/respond-to-a-privacy-smart-assessment.md)

