---
title: CSM Query Rules
description: Query rules are used to filter the records in CSM related tables that are accessible by users with CSM roles. These filters, which are applied in query business rules and READ ACLs on CSM related tables, are stored in a metadata table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/csm-query-rules.html
release: brazil
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 5
breadcrumb: [Reference, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# CSM Query Rules

Query rules are used to filter the records in CSM related tables that are accessible by users with CSM roles. These filters, which are applied in query business rules and READ ACLs on CSM related tables, are stored in a metadata table.

Starting with the London release, query rules and filters were defined in the CSQueryBRUtilOOBConstants script include. In the Quebec release, these filters have been moved to the Query Rule \(sn\_query\_rule\) table.

This change applies to Query business rules \(QBRs\) and read ACLs on CSM related tables. Each data table that used QBRs before Quebec now has a new QBR that uses the new logic. Tables with read ACLs that used filters from the CSQueryBRUtilOOBConstants script include now have one more read ACL that uses the filters from the Query Rule table.

As a user with the sn\_queryrules.admin role, you can create, update, view, and delete a query rule. As a user with the sn\_queryrules.viewer role, you can view the Query Rule table and run reports on it. The sn\_queryrules.admin role contains the sn\_queryrules.viewer role.

## Availability

The CSM query filters feature is active on zBoot instances. The CSM Query Rules plugin \(com.snc.csm\_query\_rules\), and the Query Rules framework plugin \(com.snc.query\_rules\) that it brings in, are installed with Customer Service Management, so you don’t install them separately. Whether query rules are used depends on the sn\_cs\_queryrules.use\_query\_rules property. If the property is false on your instance, set it to true. For more information, see [Activate query rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-activate-query-rules.md).

## Query rules property

The **sn\_cs\_queryrules.use\_query\_rules** property determines whether to use the Query Rule table or the CSQueryBRUtilOOBConstants script include. This property is set to true by default on new instances starting with the Zurich release, and on upgraded instances.

-   If true, the instance uses rules and filters from the Query Rule table to determine read access to the CSM tables for the logged-in user.
-   If false, the instance uses rules and filters from the CSQueryBRUtilOOBConstants and its extensions to determine read access to the CSM tables for the logged-in user.

## When query rules are skipped

Query rules aren't added to a list query in the following cases:

-   The query contains a term listed in the **sn\_query\_rules.terms\_to\_skip\_queryrules\_for** property. By default, this term is ^NQ.
-   The query is a keyword search, the user matches more query rules than the value of the **sn\_query\_rules.number\_of\_nq\_ops\_zing\_search\_supports** property plus 1 \(12 or more by default\), and the query contains a term listed in the **sn\_query\_rules.terms\_to\_skip\_queryrules\_when\_multiple\_rules\_match** property.

When query rules are skipped, the rows are limited only by the read ACLs. The read ACL check is never skipped.

For more information about these properties, see [Properties installed with Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/r_PropInstallWcustServ.md).

## When the query business rules run

Query rules filter a list only when the query business rule on that table runs. Each business rule checks the user and the session before it adds the query rules:

-   Case \[sn\_customerservice\_case\]: the business rule doesn't run for users with the sn\_customerservice.case\_admin role or for non-interactive sessions, such as scheduled jobs and integrations.
-   Account \[customer\_account\] and Contact \[customer\_contact\]: the business rules run only for users with the sn\_customerservice.customer role or the sales restricted agent \(sn\_sales\_common.sales\_restricted\_agent\) role. They don't run for users with a bypass role for the table, such as sn\_crm\_account\_viewer, or for non-interactive sessions.

The roles that a business rule applies query rules to are its allow-list. A bypass role is a role that the business rule never filters. A user with a bypass role, or a scheduled job or integration, gets no list filtering from these business rules; access is then limited only by the read ACLs.

## Query Rule table

The Query Rule \(sn\_query\_rule\) table extends the sys\_metadata table and stores filters for the following tables:

-   Case \(sn\_customerservice\_case\)
-   Affected Install Bases \(sn\_install\_base\_m2m\_affected\_install\_base\)
-   Install Base Items \(sn\_install\_base\_item\)
-   Install Base Related Party \(sn\_install\_base\_related\_party\)
-   Installed Products \(sn\_install\_base\_m2m\_installed\_product\)
-   Sold Products \(sn\_install\_base\_sold\_product\)
-   Sold Product Related Party \(sn\_install\_base\_sold\_product\_related\_party\)
-   Order Case \(csm\_order\_case\)
-   Sold Product Covered \(sn\_install\_base\_m2m\_contract\_sold\_product\)
-   Orders \(csm\_order\)
-   Asset \(alm\_asset\)
-   Entitlement \(service\_entitlement\)
-   Account \(customer\_account\)
-   Work Order \(wm\_order\)

    **Note:** Query rules for Work Order are turned on by the **sn\_fsm.use\_query\_rules** property, not by **sn\_cs\_queryrules.use\_query\_rules**.

-   Contact \(customer\_contact\)
-   Contract \(ast\_contract\)

**Related topics**  


[Activate query rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-activate-query-rules.md)

[Properties installed with Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/r_PropInstallWcustServ.md)

[Granular roles and entities for responsibility framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/granular-roles-and-supported-entities-CAM.md)

