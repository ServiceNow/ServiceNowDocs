---
title: Configuring the CMDB governance agentic workflow
description: Verify ServiceNow Otto for CMDB, the governance skill, AI Search, the ServiceNow Otto panel, and the sn\_cmdb\_admin and now\_assist\_panel\_user roles before you use the governance AI agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-configure.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-19"
reading_time_minutes: 2
keywords: [CMDB governance, agentic workflow, prerequisites]
breadcrumb: [CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Configuring the CMDB governance agentic workflow

Verify ServiceNow Otto for CMDB, the governance skill, AI Search, the ServiceNow Otto panel, and the sn\_cmdb\_admin and now\_assist\_panel\_user roles before you use the governance AI agents.

## Prerequisites

The following prerequisites apply to every AI agent in the agentic workflow.

-   Plugin: ServiceNow Otto for CMDB \(com.snc.cmdb.gen.ai\) must be installed. The app requires the CMDB \(com.snc.cmdb\) and CMDB page templates \(com.snc.cmdb.page.templates\) plugins. For installation steps, see [Install ServiceNow Otto for CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-install.md).
-   Skill: The Provide advice on CMDB governance skill routes requests to the agents. The skill ships inactive and isn't discoverable until the agentic workflow is activated.
-   ServiceNow Otto panel: The Provide advice on CMDB governance agentic workflow is included in the ServiceNow Otto panel - Platform \(default\) context profile.
-   AI Search: The Get similar CI Classes tool retrieves CI classes by using the sn\_cmdb\_gen\_ai\_cmdb\_ci\_class\_search\_profile search profile, which ships with the app.
-   Roles: To run the agents, you must have the sn\_cmdb\_admin role and the now\_assist\_panel\_user role.
-   Properties: No system property is required. For the optional properties, see [CMDB governance agentic workflow properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-properties.md).

## Additional prerequisites

-   Data certification and attestation manager and health metrics manager AI agents: Links in the agent responses open in CMDB Workspace. When CMDB Workspace is turned off, the links open in Service Graph Workspace.
-   Data ownership manager AI agent: To run the agent, you must also have read access to the CIs of the class that you evaluate.
-   Health metrics manager AI agent: Enable the CMDB Health Dashboard jobs that calculate health scores. For instructions, see [Enable and configure a CMDB Health Dashboard job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/configuration-management-database-cmdb/t_EnableCMDBHealthDashboardJob.md).

## Activation

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

Activate the agentic workflow from the **Agentic workflows** tab and each AI agent from the **AI agents** tab in AI Agent Studio. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

After you upgrade, the skills, agents, and workflows that you haven't modified are inactive. Assets that you modified keep their current state.

