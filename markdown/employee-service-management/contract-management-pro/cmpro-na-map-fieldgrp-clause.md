---
title: Map a field group to a clause
description: Map field groups of a use case to clauses of a clause library. AI uses the mapped clause content to display suggestions for a missing or non-standard clause.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cmpro-na-map-fieldgrp-clause.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
keywords: [Contract analysis, Contract analysis clause mapping, Clause mapping, Now Assist in contract management pro, ServiceNow Otto for Contract Management Pro, AI for contract management pro]
breadcrumb: [Configure contract analysis, Configure AI capabilities, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Map a field group to a clause

Map field groups of a use case to clauses of a clause library. AI uses the mapped clause content to display suggestions for a missing or non-standard clause.

## Before you begin

Ensure that you have active clauses in the clause library.

Role required: sn\_cm\_gen\_ai.ai\_contract\_config, sn\_cm\_core.contract\_config

## Procedure

1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Hub** to access the **AI Skills** tab of the AI Admin Hub console.

2.  Navigate to **Employee** &gt; **CM Pro**.

3.  Select **Activate skill** on the skill you want to activate.

    \[Omitted image "cmpro-NA-skills.png"\] Alt text: AI skills available for Contract Management Pro.

4.  In the General details page, view the skill details and select **Save and continue**.

5.  In the Use case page, select **Save and continue**.

    For more information on creating a use case, see [Create use cases for contract analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-usecase-ca.md).

6.  In the Clause mappings page, select **New clause mapping**.

7.  On the form, fill in the fields.

<table id="table_pkv_1qg_zcc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Use case

</td><td>

Use case that you want to map a clause with.**Note:** Only active use cases for contract analysis are displayed in the list.

</td></tr><tr><td>

Request table

</td><td>

Request table that contains the clauses that you want to map.**Note:**

-   The Contract Request table \[sn\_cm\_core\_contract\_request\] is selected by default to centralize the configuration on a single table and improve reusability across product lines. You can choose a different table for the mapping.
-   For standalone requests the configurations should be done on the Contract Request table \[sn\_cm\_core\_contract\_request\].


</td></tr><tr><td>

Field group

</td><td>

Field group that you want to map a clause with.**Note:** Only active field groups are displayed.

</td></tr><tr><td>

Clause

</td><td>

Clause that you want to map the field group to.**Note:** Only active clauses are displayed in the list.

</td></tr></tbody>
</table>8.  Add another field group to a clause variation by selecting **New mapping**.

    \[Omitted image "cmpro-na-clause-map.png"\] Alt text: Clause mapping for contract analysis with the option of adding multiple mappings.

9.  Select **Save**.


## Result

The field groups are mapped to clauses of the clause library. AI uses the mapped clause content to display suggestions for a missing or non-standard clause.

## What to do next

[Map a field to an expected response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-exp-res-mapping.md)

**Parent Topic:**[Configuring contract analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-contract-analysis.md)

**Related topics**  


[Activate the Contract Analysis skill]()

[Create use cases for contract analysis]()

[Map a field to an expected response]()

[Map a use case for contract analysis]()

[Create use cases for contract analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-usecase-ca.md)

