---
title: Configure access through the responsibility access configuration
description: Streamline how you create and update your responsibility definitions and access configurations by using the declarative responsibility framework in the Customer Service Management \(CSM\) application. This framework enables you to select the level of access for each responsibility by leveraging low-code or no-code capabilities, which reduces the time required for scripting.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/declarative-resposibility-framework.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 3
breadcrumb: [Configuring customer access management, User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure access through the responsibility access configuration

Streamline how you create and update your responsibility definitions and access configurations by using the declarative responsibility framework in the Customer Service Management \(CSM\) application. This framework enables you to select the level of access for each responsibility by leveraging low-code or no-code capabilities, which reduces the time required for scripting.

## Before you begin

Role required: One of the following roles:

-   sn\_crm\_customer\_access\_management\_admin
-   sn\_crm\_foundation\_admin
-   admin

## About this task

The Responsibility Access Configuration \[sn\_customerservice\_responsibility\_access\_config\] table is used to store the metadata of the responsibility access configuration. With this configuration, you can enable different levels of access for related party users across different records of the same entity. For example, a user with a location manager role might serve as a fulfiller at one business location and as an agent at another.

For more information about creating a responsibility definition, see [Create a responsibility definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/t_CreateAResponsibilityDefinition.md). The need for domain separation in configuring access records is determined by the domain of the referenced responsibility.

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Responsibility Definitions**.

2.  Select a responsibility definition record.

3.  From the Responsibility Access Configuration related list, select **New**.

4.  On the form, fill in the fields.

<table id="table_xqp_24b_1yb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Responsibility

</td><td>

Responsibility applicable to this configuration, for example, account manager or authorized representative.

</td></tr><tr><td>

Active

</td><td>

Status of the configuration. By using this functionality, you can enable or disable a responsibility access configuration.The default value is **True**.

</td></tr><tr><td>

Roles required

</td><td>

Roles that the user must have, in addition to the responsibility, to get the access. The user needs at least one of the listed roles. Enter each role by its full name, for example, sn\_customerservice.relationship\_agent. A role entered without its scope doesn't match, and no error is shown.

</td></tr><tr><td>

Description

</td><td>

Provides a description of the purpose or function of the responsibility access configuration.

</td></tr><tr><td>

Access levels

</td><td>

Levels of access for the accessible entities: Read, Write, Create, and Full. **Note:** Full is equivalent to Read, Write, and Create. Delete isn't supported.

</td></tr><tr><td>

Accessible table

</td><td>

Entities or records accessible through this configuration, like cases or sold products.

</td></tr><tr><td>

Accessible table filter

</td><td>

Additional conditions to filter the accessible table.

</td></tr><tr><td>

Relationship table

</td><td>

Relationship table where this configuration is applied, for example account team member \[sn\_customerservice\_team\_member\] table.

</td></tr><tr><td>

Relationship filter

</td><td>

Additional conditions to filter the relationship record applicable to the user.

</td></tr><tr><td>

Type

</td><td>

Type of association between the accessible and relationship table. Listed are three types of association:

-   Simple
-   Dependent \(stored as M2M\)
-   Advanced


</td></tr><tr><td>

Relationship field

</td><td>

Field on the relationship table to be used for association.

</td></tr><tr><td>

Accessible table field

</td><td>

Field on the accessible table to be used for association.

</td></tr><tr><td>

Dependent table

</td><td>

Table that contains the mapping between the relationship field and accessible table field.

</td></tr><tr><td>

Dependent relationship field

</td><td>

Field on the dependent table that maps to the selected relationship field.

</td></tr><tr><td>

Dependent accessible table field

</td><td>

Field on the dependent table that maps to the selected accessible table field.

</td></tr><tr><td>

Field values script

</td><td>

Script that returns the values used to join the relationship table and the accessible table for an Advanced association. The script doesn't check access.

</td></tr></tbody>
</table>5.  Select **Submit**.


