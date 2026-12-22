---
title: View AI asset record details
description: View the AI asset governance details in Super Intelligence Control Tower to track the lifecycle status, phase, and the install status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-control-tower/view-ai-asset-details.html
release: australia
product: AI Control Tower
classification: ai-control-tower
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [generative AI]
breadcrumb: [AI asset inventory, AI assets, Dashboard, Explore, Super Intelligence Control Tower \(legacy\), Enable AI experiences]
---

# View AI asset record details

View the AI asset governance details in Super Intelligence Control Tower to track the lifecycle status, phase, and the install status.

## Before you begin

Role required: AI steward \[sn\_ai\_governance.ai\_steward\]

## Procedure

1.  Navigate to **Workspaces** &gt; **Super Intelligence Control Tower \(Legacy\)**.

2.  From the Control Tower, open the AI assets view.

3.  From the navigation menu of the AI assets view, under AI asset inventory, select an AI asset.

    The AI asset details page is displayed.

4.  On the page, review the AI asset details.

<table id="choicetable_pq3_wwl_ngc"><thead><tr><th align="left" id="d264763e93">

Field

</th><th align="left" id="d264763e96">

Description

</th></tr></thead><tbody><tr><td id="d264763e102">

**Asset tag**

</td><td>

The asset tag contains the unique ID assigned to every asset. Each asset tag consists of a type prefix followed by a 20-digit number.

</td></tr><tr><td id="d264763e111">

**Name**

</td><td>

The name of the AI asset. Identifies the asset in lists, searches, and records.

</td></tr><tr><td id="d264763e120">

**Description**

</td><td>

A brief summary of what the AI asset does. Explains the asset's purpose without opening the full record.

</td></tr><tr><td id="d264763e129">

**Managed status**

</td><td>

Indicates whether the asset is actively governed. Values typically include Managed and Unmanaged.

</td></tr><tr><td id="d264763e142">

**Version**

</td><td>

The Version number of the asset.

</td></tr><tr><td id="d264763e151">

**Asset type**

</td><td>

Categorizes the AI asset by its type.-   generative AI
-   agentic AI
-   Classical AI
-   AI model
-   AI system
-   AI prompts
-   AI datasets
-   MCP servers


</td></tr><tr><td id="d264763e187">

**Provider**

</td><td>

The vendor or team that built or supplies the AI asset.

</td></tr><tr><td id="d264763e196">

**Vendor**

</td><td>

Who has sold the Asset

</td></tr><tr><td id="d264763e205">

**Department**

</td><td>

Department where the asset is allocated

</td></tr><tr><td id="d264763e214">

**Managed by**

</td><td>

Managed by the user who owns the asset

</td></tr><tr><td id="d264763e224">

**License details**

</td><td>

License details of the asset

</td></tr><tr><td id="d264763e233">

**Supported locations**

</td><td>

The geographic regions or environments where the asset is approved to operate, relevant for data residency and compliance purposes.

</td></tr><tr><td id="d264763e242">

**Source system**

</td><td>

The system from which the asset record originated, such as an import script or an external discovery tool.

</td></tr><tr><td id="d264763e251">

**State**

</td><td>

The operational state of the asset.-   Deployed
-   Retired
-   Development
-   Unknown
-   N/A


</td></tr><tr><td id="d264763e277">

**Lifecycle phase**

</td><td>

The current phase of the asset-   New
-   Assess
-   Build and test
-   Deploy
-   Offboarding


</td></tr><tr><td id="d264763e303">

**Lifecycle status**

</td><td>

The current status within the lifecycle phase of the asset.-   In Review
-   Approved
-   Rejected
-   Deployed
-   AI steward review
-   Approved for development
-   Ready for deployment
-   Approved for deployment
-   Canceled


</td></tr><tr><td id="d264763e343">

**Risk classification**

</td><td>

Risk classification of the asset

</td></tr><tr><td id="d264763e352">

**Created**

</td><td>

Creation date

</td></tr><tr><td id="d264763e361">

**Updated**

</td><td>

Updated date

</td></tr><tr><td id="d264763e370">

**Documentation**

</td><td>

A free-text or rich-text field for attaching additional reference material, links, or notes about the asset.

</td></tr><tr><td id="d264763e379">

**Aggregated risk score**

</td><td>

Inherent rating — The risk level of the asset before any controls are applied. Reflects the raw risk based on the asset's nature and use.

 Control effectiveness — A measure of how well the existing controls mitigate the identified risks.

 Residual rating — The remaining risk level after controls are applied. A lower residual rating indicates effective risk mitigation.

</td></tr></tbody>
</table>
