---
title: Register a custom relationship table with CSM framework
description: Implement the CSMRelationshipRespConfigEP extension point to provide responsibility configuration for a custom relationship table. This enables the CSM relationship framework to resolve access for records in that table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/register-custom-relationship-table-cam.html
release: brazil
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 3
breadcrumb: [Configuring customer access management, User management, Set up your environment, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Register a custom relationship table with CSM framework

Implement the CSMRelationshipRespConfigEP extension point to provide responsibility configuration for a custom relationship table. This enables the CSM relationship framework to resolve access for records in that table.

## Before you begin

Role required: admin

## About this task

The CSM relationship framework resolves access for related records, for example, account team members and case related parties, through extension points. To add the responsibility configuration for a custom relationship table, provide an implementation of the CSMRelationshipRespConfigEP extension point \(`global.CSMRelationshipRespConfigEP`\).

An implementation is a script include that can define the following methods.

|Method|Description|
|------|-----------|
|`getRelationshipEntity()`|Returns the name of the relationship table that the implementation applies to.|
|`getRespConfig()`|Returns the responsibility configuration for the relationship, as lists of responsibility sys\_ids for the READ, WRITE, CREATE, and FULL access levels.|
|`getRolesAndRespConfig()`|Returns the roles that grant each responsibility. Roles are evaluated with OR, so one role is enough to grant the responsibility.|

The base system provides implementations such as `CSMRelationshipRespConfig_AccountTeamMember`, which returns the account team member table from `getRelationshipEntity()`.

The framework evaluates only registered relationship tables; a table that isn't registered is skipped without an error. Depending on the application, a table is registered through CSMRelationshipRespConfigEP, CSMRelationshipServiceEP, or both. The base system registers the following relationship tables:

-   Account Team Member and Case Related Party \(Case Management Core\), through both extension points.
-   Install base related parties and sold product related parties \(Customer Service Install Base Management\), through both extension points.
-   Service Organization members \(Service Organization\), through both extension points.
-   Billing Account related parties \(Billing Account Core\), through CSMRelationshipRespConfigEP only.

## Procedure

1.  Create a script include in your application scope that implements the methods in the table.

2.  Navigate to **All** &gt; **System Extension Points** &gt; **Extension Instances**.

3.  Select **New**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Extension point|`global.CSMRelationshipRespConfigEP`|
    |Script include|The script include that you created in step 1.|
    |Order|Order in which the implementation is evaluated.|
    |Active|Option to use the implementation. Select the check box.|

5.  Select **Submit**.

6.  If you registered the table by script or by importing XML, clear the cached configurations: open a responsibility definition and, under **Related Links**, select **Clear cached configurations**.

    Saving a responsibility definition or a responsibility access configuration clears the cache automatically.

7.  Create the responsibility access configuration records for the custom relationship table.

    For more information, see [Creating a responsibility access configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/creating-responsibility-access-configuration.md).


## Result

The CSM relationship framework uses your configuration to resolve access for records in the custom relationship table.

**Note:** If the extension instance isn't registered or isn't active, the framework doesn't use your configuration, and no error is reported.

**Related topics**  


[Customer relationships and access management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/customer-relationships-and-access-management.md)

[Configure access through the responsibility access configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

[Creating a responsibility access configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/creating-responsibility-access-configuration.md)

