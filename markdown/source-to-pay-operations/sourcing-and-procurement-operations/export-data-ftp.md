---
title: Export data to the FTP server
description: Export a file from a local source, a remote network server, or another instance by providing a path and authentication information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/export-data-ftp.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [Perform export steps, Procurement File Transfer Framework, Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Export data to the FTP server

Export a file from a local source, a remote network server, or another instance by providing a path and authentication information.

## Before you begin

You can use Data Source to pull the data from an FTP server. However, you can't use Data Source to post the data to the FTP server.

Role required: sn\_spend\_intg.procurement\_integrator or sn\_shop.procurement\_administrator

The Workflow Studio steps in this task require the admin role.

## About this task

Integrate your FTP Server to export all the confirmed orders using Flow Designer.

The application includes the following subflows in the **FTP Based Integration** category:

-   **Process Purchase Order Queue**
-   **Process Catalog Error Queue**
-   **Process Price Error Queue**
-   **Process Availability Error Queue**
-   **Process Shipment Error Queue**
-   **Process Invoice Error Queue**

The **Push To FTP Server** action transfers the file over SFTP. You cannot select FTP.

## Procedure

1.  Navigate to **All** &gt; **Procurement Integration** &gt; **Ordering** &gt; **Outbound Orders**.

    A list of outbound orders appears.

    Use the Flow Designer to automate processes of data movement from ServiceNow to third-party applications. Flow Designer lets you move the procurement data between a ServiceNow instance and external applications, data sources, and services.


## Example

You can use Flow Designer subflows to move the data into a mid server and then to external resources. Here is a quick example for processing the **Purchase Order Queue**.

-   Look up the active **FTP Integration Configuration** for the supplier and operation.
-   Generate the payload.
-   Push the file to the MID Server with the **Push To MID Server** action. The action runs over SSH on the MID Server host.
-   Push the file to the SFTP server with the **Push To FTP Server** action.
-   Assign subflow outputs.
-   Add an action, flow logic, or subflow as required.

    **Note:** Based on your business requirements, add additional actions, triggers, or subflows.


**Parent Topic:**[Perform export steps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/validate-errors.md)

**Related topics**  


[MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/mid-server-landing.md)

[Introduction to credentials, connections, and aliases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/credentials-connections-alias.md)

