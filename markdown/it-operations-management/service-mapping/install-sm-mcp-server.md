---
title: Install the CMDB MCP Server for Service Mapping tools
description: Install the required applications in order so that the Service Mapping MCP tools are added to the CMDB MCP Server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/install-sm-mcp-server.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-11-04"
reading_time_minutes: 1
keywords: [MCP Server, Service Mapping, install, sn\_cmdb\_mcp\_server]
breadcrumb: [Service Mapping MCP tools, AI in Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Install the CMDB MCP Server for Service Mapping tools

Install the required applications in order so that the Service Mapping MCP tools are added to the CMDB MCP Server.

## Before you begin

-   MCP Platform Manager \[sn\_mcp\_server\], listed as Model Context Protocol Server in the application list, version 1.4 or later must be installed. Version 1.3 prevents AI clients from discovering the tools.
-   ServiceNow Otto for CMDB \[sn\_cmdb\_gen\_ai\] must be installed.

Role required: admin

## About this task

The Service Mapping MCP tools are added to the CMDB MCP Server only if ITOM AI Agents for Service Mapping \[sn\_sm\_gen\_ai\] is installed first.

**Important:** If ITOM AI Agents for Service Mapping is installed after the CMDB MCP Server, the Service Mapping tool records aren't created.

## Procedure

1.  Navigate to **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Install ITOM AI Agents for Service Mapping.

    If the application is already installed, skip this step.

    1.  Find the **ITOM AI Agents for Service Mapping** application using the filter criteria and search bar.

    2.  Select **Install**.

    3.  In the Application installation dialog box, review the application dependencies, and then select **Install**.

3.  Install the CMDB MCP Server, version 1.1.1 or later.

    1.  Find the **CMDB MCP Server** application using the filter criteria and search bar.

    2.  Select **Install**.

    3.  In the Application installation dialog box, review the application dependencies, and then select **Install**.


## Result

The six Service Mapping MCP tools are added to the CMDB MCP Server.

If the Service Mapping tools are missing because ITOM AI Agents for Service Mapping was installed after the CMDB MCP Server, reinstall the CMDB MCP Server \[sn\_cmdb\_mcp\_server\] application.

## What to do next

[Configure roles for the Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/sm-mcp-config-role-hierarchy.md)

**Parent Topic:**[Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/service-mapping-mcp-server.md)

