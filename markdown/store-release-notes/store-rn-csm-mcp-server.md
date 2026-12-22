---
title: CSM MCP Server release notes
description: Version history for the ServiceNow CSM MCP Server application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-mcp-server.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# CSM MCP Server release notes

Version history for the ServiceNow® CSM MCP Server application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.5.0 - December 2026**

    For the December release, we fixed functional defects to improve error messaging and response outputs. These fixes clarify error messages and make response outputs more consistent and more informative for users.

-   **Version 1.4.6 - October 2026**
    -   New
        -   6 new GenAI tools for CSM MCP Server, featuring full enterprise security and intelligent plugin gating. These tools deploy only on instances where the com.sn.csm.gen.ai plugin is active—no setup dependencies.
        -   The tool names are:
            -   get\_customer\_service\_cases
            -   get\_case\_tasks
            -   case\_summarization
            -   resolution\_notes\_generation
            -   sentiment\_analysis
            -   activity\_response
-   **Version 1.2.0 - August 2026**

    New: Sentiment Analysis &amp; Activity Response Generation: Two new GenAI skills for CSM MCP Server, with full enterprise security and intelligent plugin gating. Tools deploy only on instances where the com.sn.csm.gen.ai plugin is active—no setup errors, no unnecessary dependencies.

-   **Version 1.0.4 - July 2026**
    -   Use the CSM MCP \(Model Context Protocol\) Server to expose Customer Service Management capabilities as standardized tools that AI systems can consume.
    -   The MCP server contains no business logic or implementation. All underlying logic is delegated to existing ServiceNow APIs, script includes, flow actions, subflows, and Now Assist skills across apps.

**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

