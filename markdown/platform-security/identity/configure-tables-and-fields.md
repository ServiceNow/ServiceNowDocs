---
title: Configure tables and fields
description: Configure tables and fields for Identity and Access Audit.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/identity/configure-tables-and-fields.html
release: australia
product: Identity
classification: identity
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Security auditable fields, Identity and Access Audit, Identity]
---

# Configure tables and fields

Configure tables and fields for Identity and Access Audit.

## Before you begin

Role required: security\_admin

Your role must be elevated to Security Admin to configure tables and fields for Identity and Access Audit.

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

**Note:** To understand which fields can be configured for the tables, see [Supported and unsupported fields in Identity and Access Audit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/identity/allowed-fields-for-audit.md).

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

2.  Select the table that you want to audit.

    For example, **sys\_user**.

    \[Omitted image "configure-fields.png"\] Alt text: Sys user table

3.  Add one or more fields to be audited.

    For example, **Password**.

    \[Omitted image "configure-tfield-password.png"\] Alt text: Adding password field

    **Note:** The following modifications for the security auditable fields result in more processing time when doing bulk import:

    -   Adding more fields from the available field list for audit.
    -   Enabling additional operations such as create, update, or delete.
4.  Select **Update**.

    Any changes to the password field add a new record to the Security Table Audits. In this example, the audit shows a changed password field for the user **Abel Tuter**.

    \[Omitted image "conf-password-fields.png"\] Alt text: New Audit

    Selecting the created record displays the details of the changes.

    \[Omitted image "confi-fields-result.png"\] Alt text: Detail of the audit


