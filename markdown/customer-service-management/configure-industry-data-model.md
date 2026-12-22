---
title: Configure Service Model Foundation
description: Configure the Service Model Foundation feature to create structured data models for your customer service operations. You can use this framework to create structured and flexible data models that represent your business needs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/configure-industry-data-model.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 3
breadcrumb: [Service Model Foundation overview, Data models, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Service Model Foundation

Configure the Service Model Foundation feature to create structured data models for your customer service operations. You can use this framework to create structured and flexible data models that represent your business needs.

## Before you begin

Role required: csm\_guided\_setup\_user or admin

## About this task

Service Model Foundation provides the core framework and guidance for building and modeling the entities that are involved in the customer service value chain. This framework introduces new entities, such as service organizations, internal and external organizations \(formerly business locations\), and households. It also introduces roles and relationships that provide both flexibility and control in granting access to customer cases and information.

With the Service Model Foundation plugins, you can support:

-   Internal organizations and staff members
-   External organizations and staff members
-   Households and household members

For more information about this feature, see [Service Model Foundation overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-industry-data-model.md).

**Important:** Some table and field labels have been changed across recent releases. For a mapping of former labels to current labels, see [Service Model Foundation renamed Entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/renamed-entities.md).

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Guided Setup**.

2.  Select **Get Started** on the Getting Started page.

3.  In the Service Model Foundation category, view the list of tasks to configure the feature.

<table id="table_pz1_qqv_llb"><thead><tr><th>

Task

</th><th>

Description

</th></tr></thead><tbody><tr><td>

[Activating plugins for Service Model Foundation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/activate-plugins.md)

</td><td>

Activate the plugins:-   Business Location \(com.snc.business\_location\)
-   CRM Household Entities \(com.snc.household\), installed from the ServiceNow Store. For more information, see [Install CRM Household Entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/activate-customer-service-household.md).


</td></tr><tr><td>

[Activate query rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-activate-query-rules.md)

</td><td>

Activate the query rules by setting the system property \[sn\_cs\_queryrules.use\_query\_rules\] value to **true**.

</td></tr><tr><td>

[Configure forms and lists](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-data-model-forms.md)

</td><td>

Configure forms to add the fields and related lists that support the business organization and household models.

</td></tr><tr><td>

[Assign responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-assign-responsibilities.md)

</td><td>

Assign responsibilities to the service organization \(SO\) member using the responsibility data model.

</td></tr><tr><td>

[Assign roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-data-model-roles.md)

</td><td>

Roles control access to features, capabilities, and data. The Service Model Foundation plugins add roles that you can assign to internal and external users in your organization.

</td></tr><tr><td>

[Create relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-data-model-relationships.md)

</td><td>

Use relationships to provide internal and external users with additional access to customer data. Relationships are based on responsibility definitions. When you create a relationship, you select the users involved in the relationship and the responsibility that one user performs on behalf of another.

 The Service Model Foundation plugins provide both relationships and responsibility definitions that you can use to create relationships between users.

</td></tr></tbody>
</table>4.  To perform a task, select **Configure**.

    This button opens the page in your instance where the configuration is completed.


