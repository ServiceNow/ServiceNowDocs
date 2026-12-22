---
title: Enable MID audit log
description: The MID Server command audit log records details such as the command name, command hash, name of credential used, and execution status.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enable-mid-audit-log-plugin-applicability-mid-server.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Error handling and logging, Hardening settings, Platform Security]
---

# Enable MID audit log

The MID Server command audit log records details such as the command name, command hash, name of credential used, and execution status.

The MID Server command audit log tracks details such as the command name, command hash, name of credential used, and execution status. When command audit logging is enabled, users with the **agent\_security\_admin** role can view these logs in the MID Server Command Audit Logs \[ecc\_agent\_command\_audit\_log\] table. To view this table, navigate to **All** &gt; **MID Server** &gt; **Audit Logs** &gt; **Command Audit Logs**.

To enable MID Server command audit logging:

1.  In the Management, Instrumentation, and Discovery \(MID\) Server Properties \[ecc\_agent\_property\] table, set the **mid.log.command\_audit.enable** property to `true`.
    -   To apply the setting to all MID Servers, leave the **MID Server** field blank on the property record.
    -   To apply the setting to an individual MID Server, select that MID Server in the **MID Server** field.
2.  If any individual MID Server has its own **mid.log.command\_audit.enable** property record, confirm that it isn't set to `false`. A MID Server-specific value takes precedence over the global setting.

For more details on setting this property, see [MID Server command audit log](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-audit-log.md).

For information about MID Servers and how they work, see [MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-landing.md).

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**mid.log.command\_audit.enable**

</td></tr><tr><td>

Configuration type

</td><td>

MID Server Property \[ecc\_agent\_property\] record

</td></tr><tr><td>

Data type

</td><td>

Boolean

</td></tr><tr><td>

Recommended value

</td><td>

true

</td></tr><tr><td>

Default value

</td><td>

false

</td></tr><tr><td>

Fallback value

</td><td>

false

</td></tr><tr><td>

Category

</td><td>

[Error handling and logging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-error-handling-logging.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 4.4
-   CVSS rating: Medium
-   Security risk details: During a security investigation, incident response teams can use this table to audit the commands that were run on the MID Server. Without this log, there might not be enough detail to respond to situations such as unauthorized account use.

</td></tr><tr><td>

Functional impact

</td><td>

None

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

This setting only applies to instances using a Management, Instrumentation, and Discovery \(MID\) Server. A MID Server enables communication and movement of data between a ServiceNow instance and external applications, data sources, and services.

 To set up a MID Server, you download the MID Server package on a Linux or Windows host, set up the connection with the given ServiceNow instance, and configure additional settings. For more information, see [MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-landing.md).

 To confirm that your instance uses a MID Server, check the MID Servers \[ecc\_agent\] table.

</td></tr></tbody>
</table>**Parent Topic:**[Error handling and logging](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-error-handling-logging.md)

