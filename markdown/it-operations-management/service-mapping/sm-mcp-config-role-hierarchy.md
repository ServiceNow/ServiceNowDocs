---
title: Configure roles for the Service Mapping MCP tools
description: Assign the required roles to users so they can connect to the CMDB MCP Server and call the Service Mapping MCP tools.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/sm-mcp-config-role-hierarchy.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-05-27"
reading_time_minutes: 2
keywords: [MCP Server, Service Mapping, role hierarchy, sn\_sm\_gen\_ai.sm\_mcp\_user, service\_mapping\_user, access control, Now Assist, CMDB]
breadcrumb: [Service Mapping MCP tools, AI in Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Configure roles for the Service Mapping MCP tools

Assign the required roles to users so they can connect to the CMDB MCP Server and call the Service Mapping MCP tools.

## Before you begin

Before assigning roles, confirm the following requirements are met.

-   MCP Platform Manager version 1.4 or later must be installed.
-   The CMDB MCP Server \[sn\_cmdb\_mcp\_server\] application, version 1.1.1 or later, must be installed. For installation steps, see [Install the CMDB MCP Server for Service Mapping tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/install-sm-mcp-server.md).

Role required: admin

## About this task

For information about the Service Mapping tools, see [Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-mcp-server.md).

In ITOM AI Agents for Service Mapping \[sn\_sm\_gen\_ai\] version 1.4.2 or later, the sn\_sm\_gen\_ai.sm\_mcp\_user role grants access to the five read-only Service Mapping MCP tools. The create\_top\_down\_application\_service write tool requires the sn\_sm\_gen\_ai.sm\_mcp\_admin role.

sn\_sm\_gen\_ai.sm\_mcp\_user automatically includes service\_mapping\_user and the MCP platform role sn\_mcp\_server.viewer. No manual role containment configuration is needed.

**Note:** If you configured role containment manually in a previous release, no action is needed. The shipped containment does not conflict with existing records.

The following table describes the roles involved and the access each one grants.

|Role|Type|Granted rights|
|----|----|--------------|
|sn\_sm\_gen\_ai.sm\_mcp\_admin|MCP admin role|Grants access to all six Service Mapping MCP tools, including create\_top\_down\_application\_service. Includes sn\_sm\_gen\_ai.sm\_mcp\_user and service\_mapping\_admin.|
|sn\_sm\_gen\_ai.sm\_mcp\_user|MCP access role|Grants access to the five read-only Service Mapping MCP tools. Includes service\_mapping\_user and sn\_mcp\_server.viewer.|
|service\_mapping\_admin|Standard Service Mapping role|Grants administrative access to Service Mapping configuration. Included automatically in sn\_sm\_gen\_ai.sm\_mcp\_admin.|
|service\_mapping\_user|Standard Service Mapping role|Grants read access to service maps and topology data. Included automatically in sn\_sm\_gen\_ai.sm\_mcp\_user.|
|sn\_mcp\_server.viewer|MCP platform role|Grants access to discover and invoke tools on an MCP server. Included automatically in sn\_sm\_gen\_ai.sm\_mcp\_user.|

**Note:** Role checks for Service Mapping tools and CMDB tools are independent, even though both tool groups run under the same MCP server. A user with only a Service Mapping role gets an authorization error on every CMDB tool, and a user with only a CMDB role gets an authorization error on every Service Mapping tool.

\[Omitted image "sm-mcp-roles-sep26.png"\] Alt text: sn\_sm\_gen\_ai.sm\_mcp\_admin contains sn\_sm\_gen\_ai.sm\_mcp\_user and service\_mapping\_admin. sn\_sm\_gen\_ai.sm\_mcp\_user contains service\_mapping\_user and sn\_mcp\_server.viewer.

## Procedure

1.  Navigate to **All** &gt; **User Administration** &gt; **Users** and open the record of a user who needs access to the Service Mapping MCP tools.

2.  Scroll to the **Roles** related list and select **Edit**.

3.  Add the **sn\_sm\_gen\_ai.sm\_mcp\_user** role.

    This role grants access to the five read-only Service Mapping MCP tools. It automatically includes service\_mapping\_user and the MCP platform role sn\_mcp\_server.viewer.

4.  To let the user create service instances, add the sn\_sm\_gen\_ai.sm\_mcp\_admin role.

    This role includes sn\_sm\_gen\_ai.sm\_mcp\_user and is required to call create\_top\_down\_application\_service.

5.  Select **Save**.


## Result

The user is assigned the sn\_sm\_gen\_ai.sm\_mcp\_user role and can call the five read-only Service Mapping MCP tools. A user who is also assigned the sn\_sm\_gen\_ai.sm\_mcp\_admin role can call create\_top\_down\_application\_service.

## What to do next

[Activate the CMDB MCP Server for Service Mapping tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/activate-sm-mcp-server.md)

**Parent Topic:**[Service Mapping MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-mcp-server.md)

