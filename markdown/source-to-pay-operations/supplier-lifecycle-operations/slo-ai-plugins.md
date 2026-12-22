---
title: Application plugins for AI capabilities in SLO
description: View the consolidated list of plugins required to use AI capabilities for supplier case management in Supplier Lifecycle Operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/slo-ai-plugins.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Application plugin, Installation sequence, Plugin dependencies, Supplier Case Management, Supplier Operations, Advanced Work Assignment]
breadcrumb: [Install Supplier Case Management, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Application plugins for AI capabilities in SLO

View the consolidated list of plugins required to use AI capabilities for supplier case management in Supplier Lifecycle Operations.

**Important:** Before installing a plugin listed in the Plugin name column, ensure that you install all corresponding dependencies listed in the Plugin dependencies column from the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home).

<table id="table_b5p_bs1_rwb"><thead><tr><th>

Bundle

</th><th>

Application

</th><th>

Plugin dependencies

</th></tr></thead><tbody><tr><td>

Prime

</td><td>

SLO - Prime \(app-supplier-gen-ai-prime\)Scope name: sn\_ai\_slo\_prime

</td><td>

-   Supplier Operations \(scope name: sn\_so\)
-   SLO - Foundation \(scope name: sn\_ai\_slo\_fdn\)
-   Finance and Procurement - Prime \(scope name: sn\_ai\_fsc\_prime\)

</td></tr><tr><td>

Foundation

</td><td>

SLO - Foundation \(app-supplier-gen-ai-foundation\)Scope name: sn\_ai\_slo\_fdn

</td><td>

-   ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) \(scope name: sn\_supplier\_gen\_ai\)
-   Finance and Procurement - Foundation \(scope name: sn\_ai\_fsc\_fdn\)

</td></tr><tr><td>

 

</td><td>

ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) \(app-supplier-gen-ai\)Scope name: sn\_supplier\_gen\_ai

</td><td>

-   ServiceNow Otto for Platform \(scope name: sn\_genai\_platform\)
-   ServiceNow Otto for Finance and Procurement \(scope name: sn\_fsc\_genai\)
-   Supplier Case Management \(scope name: sn\_supplier\)

</td></tr></tbody>
</table>**Parent Topic:**[Install Supplier Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/install-supp-mgmt.md)

