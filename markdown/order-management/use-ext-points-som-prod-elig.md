---
title: Use extension points in product eligibility
description: Use extension points to call custom scripts from external sources that control product eligibility logic used in the Sales Customer Relationship Management \(Sales CRM\) applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/use-ext-points-som-prod-elig.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring product offer eligibility, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Use extension points in product eligibility

Use extension points to call custom scripts from external sources that control product eligibility logic used in the Sales Customer Relationship Management \(Sales CRM\) applications.

To access the available extension points, navigate to **All** &gt; **Scripted Extension Points** and in the Extension Points list, select the desired extension point to view it.

|Extension point|Description|
|---------------|-----------|
|sn\_prd\_pm.EligibilityRulesExtensionPoint|Extension point for defining eligibility methods for product catalogs, categories, and offerings.|

Product eligibility filtering runs only through implementations of the sn\_prd\_pm.EligibilityRulesExtensionPoint extension point. The following default implementations are available:

-   **SalesAgreementEligibilityImplementationOOB**

    Part of Product Catalog Management and installed with Sales Agreement. Applies only when the transaction header has a sales agreement.

-   **RuleMatrixEligibilityImplementationOOB**

    Installed with the Product and Pricing Rules plugin \(com.sn\_csm\_price\_mtrx\). Applies the rules in the product eligibility matrices.


**Parent Topic:**[Configuring product offer eligibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configuring-sales-eligibility.md)

**Related topics**  


[Using product catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-product-catalog.md)

[Exploring Product Catalog Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-managment.md)

