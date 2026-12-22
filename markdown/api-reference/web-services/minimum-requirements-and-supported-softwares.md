---
title: Minimum requirements and supported software for Live Connect
description: This section lists the minimum supported versions for ServiceNow server releases, client drivers \(ODBC and JDBC\), and Java Development Kit required for Live Connect.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/minimum-requirements-and-supported-softwares.html
release: australia
product: Web Services
classification: web-services
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# Minimum requirements and supported software for Live Connect

This section lists the minimum supported versions for ServiceNow server releases, client drivers \(ODBC and JDBC\), and Java Development Kit required for Live Connect.

## Minimum supported versions

<table id="table_tq2_pw3_m3c"><thead><tr><th>

Type

</th><th>

Supported version

</th></tr></thead><tbody><tr><td rowspan="2">

Server

</td><td>

Australia patch2

</td></tr><tr><td>

Zurich patch8

</td></tr><tr><td rowspan="2">

Client driver

</td><td>

ODBC v4.0.0 for basic authentication. OAuth \(JWT bearer grant\) and JDK 21 require ODBC v4.2.0 or later. In the ServiceNow Store, driver v4.2.0 is listed as Live Connect app version 3.0.

</td></tr><tr><td>

JDBC v4.0.0 for basic authentication. OAuth \(JWT bearer grant\) and JDK 21 require JDBC v4.2.0 or later. In the ServiceNow Store, driver v4.2.0 is listed as Live Connect app version 3.0.

</td></tr><tr><td>

Java Development Kit \(JDK\)

</td><td>

JDK 21 \(recommended\). Driver versions earlier than v4.2.0 support only JDK 17.

</td></tr><tr><td>

OAuth 2.0 authentication

</td><td>

Zurich patch13, Australia patch6

</td></tr><tr><td>

Windows operating system

</td><td>

The ServiceNow ODBC driver supports installation on the following operating systems:

 -   Windows XP
-   Windows Server 2003
-   Windows Server 2008
-   Windows Server 2012
-   Windows Server 2016
-   Windows Server 2019
-   Windows Server 2022
-   Windows Vista
-   Windows 7
-   Windows 8
-   Windows 10
-   Windows 11

</td></tr><tr><td>

JDBC driver operating system

</td><td>

The JDBC driver runs on Windows, macOS, and Linux.

</td></tr></tbody>
</table>## Supported environments

You can install Live Connect and connect the ODBC and JDBC drivers in GCC, GCC \(IL4\), SPP-AU, SPP-SG, and hyperscaler environments.

In GCC DoD and NSC environments, Live Connect installs correctly, but client connectivity hasn't been tested because these environments don't allow network connectivity. You can request an exception for client connectivity through your environment's approval process.

**Parent Topic:**[Live Connect reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/troubleshooting.md)

