---
title: High privilege roles in Identity Center
description: The high privilege roles on your instance, as listed in Identity Center Role Configs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/identity/identity-center-high-privilege-roles.html
release: australia
product: Identity
classification: identity
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [high privilege roles, Identity Center, Identity Center Role Configs]
breadcrumb: [Identity Center, Identity]
---

# High privilege roles in Identity Center

The high privilege roles on your instance, as listed in Identity Center Role Configs.

The following roles are listed in **Identity Center Role Configs** on your instance. The `privileged_role_config_admin` role manages role configurations in Identity Center, in the **sys\_icenter\_role\_config** table.

|Role|Description|
|----|-----------|
|`adaptive_auth_admin`|Role required to configure adaptive authentication policies.|
|`role_admin`|Role required to manage roles within the system.|
|`user_admin`|Role required to administer users.|
|`va_auth_admin`|Role required to configure and manage virtual agent authentication, including authentication-specific settings and controls. This is the Virtual Agent Administrator role.|
|`security_admin`|Role required to create and change access control rules \(ACLs\) and High Security Settings, and to configure the identity and access audit retention period and the tables and fields that are audited. This is an elevated privilege role provided with High Security Settings. Users must elevate to this role.|
|`auth_factors_admin`|Role required to access and modify authentication factor configurations.|
|`import_admin`|Role required to manage all aspects of Import Sets and imports.|
|`agent_admin`|Role required to download and administer the system's built-in agent.|
|`web_service_admin`|Role required to administer Scripted REST and GraphQL operations, including creating them.|
|`stream_connect_api`|Role required to invoke Stream Connect scriptable APIs. It gives full access to them.|
|`admin`|Role required to access all system features, functions, and data, regardless of security constraints. Grant this role carefully. If you have sensitive information, such as HR records, that you need to protect, create a custom admin role for that area and train a person authorized to see those records to act as the administrator.|
|`api_service_admin`|Role required to configure and manage REST API access policies, SOAP API access policies, API keys, authentication profiles, processor access policies, and REST API auth scopes.|
|`password_reset_admin`|Role required to configure Password Reset features and system properties.|
|`cloud_admin`|Role required to set up and administer the cloud management environment. The scoped `sn_cmp.cloud_admin` role is documented separately.|
|`client_script_admin`|Role required to manage Client Scripts.|
|`ui_script_admin`|Role required to manage UI Scripts.|
|`ai_user_admin`|Role required to manage AI user identities within the instance, including creating, editing, and deleting AI users, and assigning or removing roles for them.|
|`role_delegator_admin`|Role required to administer the Role delegation feature.|
|`oauth_admin`|Role required to configure all OAuth-related functionality. The `admin` role is also needed for non-default properties, and the `script_include_admin` role is needed to change existing scripts, such as JWT scripts.|
|`script_include_admin`|Role required to get granular access to `sys_script_include`.|
|`user_authn_admin`|Role required to access and modify all user login-specific configurations, such as Single Sign-On \(SSO\), Account Recovery, Adaptive Authentication, MFA, and Password Policy.|
|`business_rule_admin`|Role required to manage Business Rules.|
|`script_fix_admin`|Role required to manage Fix Scripts.|
|`ui_action_admin`|Role required to manage UI Actions.|
|`privileged_role_config_admin`|Role required to grant full access to manage role configurations in Identity Center, including adding, deleting, creating, reading, and viewing reports in the **sys\_icenter\_role\_config** table. It also configures which roles are designated as privileged in the system.|
|`ais_high_security_admin`|Role required to perform high security tasks for AI Search.|
|`credential_admin`|Role required to access the Credentials \[discovery\_credentials\] table.|
|`impersonator`|Role required to impersonate other users. It doesn't allow impersonation of admin users.|
|`stream_connect_admin`|Role required to manage Stream Connect-related settings for subscriptions, topics, and other configurations.|

