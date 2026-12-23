---
title: Configure tables and fields
description: Configure tables and fields in Identity and Access Audit to understand the changes made for a user, group, role, and ACL.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/platform-security/identity/configure-tables-and-fields.html
release: zurich
product: Identity
classification: identity
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Security auditable fields, Identity and Access Audit, Identity]
---

# Configure tables and fields

Configure tables and fields in Identity and Access Audit to understand the changes made for a user, group, role, and ACL.

## Before you begin

Role required: security\_admin

You must elevate your role to security\_admin role to configure tables and fields for Identity and Access Audit.

The following tables can be configured for auditing​:

-   Group \[sys\_user\_group\]​
-   Role \[sys\_user\_role\]​
-   Access Control \[sys\_security\_acl\]​
-   User \[sys\_user\]​
-   Group Role \[sys\_group\_has\_role\]​
-   User Role \[sys\_user\_has\_role\]​
-   Access Roles \[sys\_security\_acl\_role\]​
-   Contained Role \[sys\_user\_role\_contains\]​
-   Group Member \[sys\_user\_grmember\]​

**Note:** To understand which fields can be configured for the tables, see [Supported and unsupported fields in Identity and Access Audit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/platform-security/identity/allowed-fields-for-audit.md).

## About this task

By default, Identity and Access Audit audits the following fields for each table. All nine configurations are active, and audit records are stored in the database.

|Table|Field list|Create|Update|Delete|
|-----|----------|------|------|------|
|`sys_user_group`|`name, active`|No|Yes|Yes|
|`sys_group_has_role`|`group, role`|Yes|No|Yes|
|`sys_user_has_role`|`user, role`|Yes|No|Yes|
|`sys_user_role`|`name, suffix, grantable, elevated_privilege`|No|Yes|Yes|
|`sys_security_acl`|`name, active, operation`|No|Yes|Yes|
|`sys_security_acl_role`|`sys_security_acl, sys_user_role`|Yes|No|Yes|
|`sys_user_role_contains`|`role, contains`|Yes|No|Yes|
|`sys_user`|`user_name, active`|No|Yes|Yes|
|`sys_user_grmember`|`group, user`|Yes|No|Yes|

## Procedure

1.  Navigate to **All** &gt; **System Security** &gt; **Identity and Access Audit** &gt; **Configure Tables &amp; Fields**.

2.  Select the table that contains the field that you need to audit.

    For example, **sys\_user**.

    \[Omitted image "configure-fields.png"\] Alt text: Sys user table

3.  Add the field to be audited.

    For example, **Password**.

    \[Omitted image "configure-tfield-password.png"\] Alt text: Adding password field

    **Note:** The following modifications for the security auditable fields result in more processing time when doing bulk import:

    -   Adding more fields from the available field list for audit.
    -   Enabling additional operations such as create, update, or delete.
4.  Update the record.

    Any changes to the password field add a new record to the Security Table Audits. In this example, the audit shows a changed password field for the user **Abel Tuter**.

    \[Omitted image "conf-password-fields.png"\] Alt text: New Audit

    Selecting the created record displays the details of the changes.

    \[Omitted image "confi-fields-result.png"\] Alt text: Detail of the audit


