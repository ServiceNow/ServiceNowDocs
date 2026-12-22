---
title: Properties for ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)
description: Use the system properties for ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) to set which states of a supplier case are considered completed or pending in the summary of a supplier case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/config-prop-now-assist-slo.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: reference
last_updated: "2026-11-27"
reading_time_minutes: 1
keywords: [generative AI, Now Assist for SLO properties, approval states, supplier case summarization skill, sn\_supplier\_gen\_ai.sn\_slm.completed.approvalstates, sn\_supplier\_gen\_ai.sn\_slm.inprogress.approvalstates]
breadcrumb: [Configure, ServiceNow Otto for SLO, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Properties for ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)

Use the system properties for ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) to set which states of a supplier case are considered completed or pending in the summary of a supplier case.

Enter `sys_properties.list` in the navigation filter and open the **sn\_supplier\_gen\_ai.sn\_slm.completed.approvalstates** property.

**Note:** These properties are available only if you have installed the ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) \(com.snc.sn\_supplier\_gen\_ai\) plugin.

<table id="table_na_slo_properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**sn\_supplier\_gen\_ai.sn\_slm.completed.approvalstates**

</td><td>

Approval states that are considered completed for the approvals of a supplier case. The case summary shows the approvals in these states as completed approvals. Enter the approval states, separated by commas.-   Type: String
-   Default value: Approved,Rejected

</td></tr><tr><td>

**sn\_supplier\_gen\_ai.sn\_slm.inprogress.approvalstates**

</td><td>

Approval states that are considered pending for the approvals of a supplier case. The case summary shows the approvals in these states as pending approvals. Enter the approval states, separated by commas.-   Type: String
-   Default value: Requested

</td></tr></tbody>
</table>**Related topics**  


[Summarize a case by using ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) in Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/now-assist-slo-summarize-case.md)

