---
title: Validate your instance connection
description: Validate the connection between registered instances to confirm that authentication and My SN Instances configuration are correct before enabling integrations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/validate-instance-connection.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Register your instance in My SN Instances, Scan Engine integrations, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Validate your instance connection

Validate the connection between registered instances to confirm that authentication and My SN Instances configuration are correct before enabling integrations.

## Before you begin

My SN Instances registration and authentication must be complete before validating. See [Register your instance in My SN Instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/register-your-instance.md) and either [Configure the Basic authentication method](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-basic-auth-method.md) or [Configure the OAuth authentication method](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-oauth-auth-method.md).

Role required: `sn_se.scan_engine_admin`

## Procedure

1.  Navigate to **All** &gt; **Impact** &gt; **Configuration** &gt; **Scan Engine Properties** &gt; **My SN Instances**.

2.  Open the instance record to validate.

3.  Select **Validate Connection**.

    Connection Status updates to `Connection Valid`, and the **Validated** checkbox is selected.


## What to do next

After you select **Validate Connection**, the **Connection Status** field shows one of the following values.

|Status|Cause|Resolution|
|------|-----|----------|
|`API User is missing role`|The integration user on the target instance does not have the required roles.|Assign `sn_se.scan_engine_admin` and `sn_se.internal_rest_integration` to the integration user on the target instance.|
|`Approvals not configured in production`|The Exception Reason property **Enable Approvals in Production** is not turned on.|Turn on the property on the production instance.|
|`Authentication method is not configured`|The My SN Instances record has no authentication method.|Configure either [Configure the Basic authentication method](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-basic-auth-method.md) or [Configure the OAuth authentication method](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-oauth-auth-method.md).|
|`Connection Invalid`|The source instance could not complete validation against the target instance.|Complete the troubleshooting checks that follow this table, in order, and then validate again.|
|`Connection Valid`|Validation succeeded.|No action is required.|
|`Error: SE is inactive`|The target instance returned an HTTP 400 response. The Scan Engine is not installed or active, the Validate Instance scripted REST API is inactive, or the request did not reach the target.|Confirm that the Scan Engine is installed and active on the target instance, and that the Validate Instance scripted REST API and its Validate operation are active. Also confirm the instance URL on the record, and check whether a proxy or gateway returns the 400 response.|
|`Error: Unable to locate the instance`|The instance URL is incorrect, or a firewall, proxy, or DNS setting blocks the connection.|Confirm that the instance URL is exactly `https://instancename.service-now.com` with no `www.`, trailing slash, or path, and that network rules allow the connection to the target instance.|
|`User not setup on target instance`|Key Management Framework access is not complete on the target instance.|Complete [Grant Key Management Framework access on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/complete-kmf-access.md) on the target instance.|

Use the following troubleshooting checks if validation fails. Resolve the root cause before retrying. Retrying without fixing the root cause can trigger the account lockout policy. Work through the following troubleshooting checks in order:

1.  The integration user password is set to a known value on this instance. The Set Password feature does not let you type a password, so use one of the following options:
    -   Select **Generate** to create a random password, and use that password wherever the integration accounts need a password or client secret.
    -   Navigate to `sys_user.list`, locate the integration user, add the **Password** field to the list view, and double-click the field to set the password. You need an administrative role.
    -   Navigate to `sys_properties.list`, open the `glide.user.show.password.field` property, set **Value** to `true` in the Global application scope, and save. Set the password on the user form, and then set the property back to `false`.
2.  The authentication record password was re-entered in the UI on this instance.
3.  Both roles: `sn_se.scan_engine_admin` and `sn_se.internal_rest_integration`, are explicitly assigned to the integration user on this instance.
4.  The instance URL is exactly `https://instancename.service-now.com` with no `www.`, trailing slash, or path.
5.  Any pending Scan Engine scripting scope request in Key Management Framework access policies has been approved, and you have logged out and back in before retrying. Complete [Grant Key Management Framework access on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/complete-kmf-access.md) on this instance first.

If the account has been locked out, see [Recover from account lockout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/recover-from-account-lockout.md).

**Parent Topic:**[Register your instance in My SN Instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/register-your-instance.md)

