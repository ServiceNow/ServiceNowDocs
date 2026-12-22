---
title: Reconfigure the Live Connect ODBC driver for JDK 21
description: Update the JVM path in an existing ODBC driver installation to use JDK 21.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/australia/api-reference/web-services/reconfigure-odbc-driver-for-jdk-21.html
release: australia
product: Web Services
classification: web-services
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [JDK 21, ODBC driver, ServiceJVMLocation]
breadcrumb: [Configure, Access your ServiceNow data using Live Connect, Additional integration resources, Web services, API implementation, API implementation and reference]
---

# Reconfigure the Live Connect ODBC driver for JDK 21

Update the JVM path in an existing ODBC driver installation to use JDK 21.

## Before you begin

-   JDK 21 is installed on the client machine.
-   The ODBC driver v4.2.0 or later is installed. In the ServiceNow Store, driver v4.2.0 is listed as Live Connect app version 3.0. Install the new driver before you switch the JVM, because earlier driver versions stop working after the JVM is switched to JDK 21. See [Install the ServiceNow Live Connect ODBC driver on a client machine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/install-odbc-driver.md).
-   You have local administrator rights on the client machine.

Role required: none

## About this task

The ODBC driver loads the Java Virtual Machine \(JVM\) from a path that you set when you installed it. To use JDK 21, update that path. The BCFIPS JAR files don't change.

## Procedure

1.  From the Start menu, select and hold \(or right-click\) **ServiceNow Live Connect - ODBC Manager** &gt; **Management Console** and select **Run as administrator**.

2.  Navigate to **Services** &gt; **ServiceNow\_ODBC** &gt; **Service Settings** &gt; **IP Parameters**.

3.  In the **ServiceJVMLocation** parameter, enter the folder where the `jvm.dll` file is located in your JDK 21 installation.

    Enter the folder path, not the path to the `jvm.dll` file itself. The folder is usually `C:\Program Files\Java\jre<version>\bin\server`, where `<version>` is your installed Java version.

4.  Test the connection.

    See [Test Live Connect ODBC driver connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/test-sql-api-odbc-driver-connection-using-interactive-sql.md).


**Parent Topic:**[Configuring Live Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/api-reference/web-services/configuring-sql-api.md)

