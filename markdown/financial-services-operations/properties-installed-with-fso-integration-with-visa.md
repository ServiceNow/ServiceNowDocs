---
title: Properties installed with Financial Services Operations Integration with Visa
description: Customize the properties that are available with the Financial Services Operations Integration with Visa application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/properties-installed-with-fso-integration-with-visa.html
release: brazil
topic_type: reference
last_updated: "2026-11-05"
reading_time_minutes: 1
breadcrumb: [Visa disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Properties installed with Financial Services Operations Integration with Visa

Customize the properties that are available with the Financial Services Operations Integration with Visa application.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

You can submit your changes by selecting **Save**.

<table id="table_cyf_s4j_dhc"><thead><tr><th>

Properties

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Enable Visa integration

</td><td>

Enables or disables Financial Services Operations Integration with Visa. While this property is false, the Visa card dispute playbook doesn't call Visa APIs, and agents work Visa disputes without the integration. Set this property to true after you install and set up the integration.-   **Type**: true \| false
-   **Default value**: False
-   **Location**: **All** &gt; **Card Operations** &gt; **Administration** &gt; **Properties**
-   **Role required**: sn\_bom\_credit\_card.admin

</td></tr><tr><td>

Enable cardholder purchase inquiry

</td><td>

Enables or disables integration with the Cardholder Purchase Inquiry API in the Visa card dispute playbook.-   **Type**: true \| false
-   **Default value**: False
-   **Location**: **All** &gt; **Financial Services Operations Integration with Visa** &gt; **Administration** &gt; **Properties**
-   **Role required**: sn\_bom\_credit\_card.admin

</td></tr></tbody>
</table>**Parent Topic:**[Visa disputes reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/visa-disputes-reference.md)

