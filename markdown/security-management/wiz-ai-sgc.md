---
title: Wiz AI Service Graph Connector
description: The AI Service Graph Connector \(SGC\) for Wiz connects ServiceNow to Wiz. It discovers the AI assets that Wiz finds across your cloud environments and imports metrics about AI security findings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/wiz-ai-sgc.html
release: australia
topic_type: concept
last_updated: "2026-08-06"
reading_time_minutes: 2
keywords: [Wiz, AI Service Graph Connector, AI assets, security findings]
breadcrumb: [Integrate, Unified Security Exposure Management, Security Operations]
---

# Wiz AI Service Graph Connector

The AI Service Graph Connector \(SGC\) for Wiz connects ServiceNow to Wiz. It discovers the AI assets that Wiz finds across your cloud environments and imports metrics about AI security findings.

The AI Service Graph Connector for Wiz brings AI assets and security findings from your cloud environments into your ServiceNow instance. After you connect to Wiz, a synchronized view of your AI estate is maintained. You can manage AI models, agents, and related resources alongside other configuration items in your CMDB.

## Imported data

The connector imports two types of data:

-   AI asset inventory — AI models, agents, datasets, tools, MCP servers, and other AI resources that Wiz discovers, along with the cloud organizations they belong to.
-   AI security findings — model vulnerability \(scan\) findings and AI posture \(configuration\) findings that Wiz reports for those AI assets.

Each type of data is stored in the appropriate location:

-   AI assets are stored in the CMDB as AI product models, digital assets, AI tools, and AI function configuration items \(CIs\). They appear in the AI Discovery and AI Control Tower asset inventory views. AI models, agents, and datasets also get a linked digital asset record for application lifecycle management \(ALM\) tracking.
-   AI security findings are stored in a dedicated table. They are summarized as metrics on the AI Security Operations dashboard in AI Control Tower.

With this connector, AI stewards can see the vulnerability and posture metrics for their AI assets in AI Control Tower.

To view individual security finding records for investigation or workflow management, these must be installed and configured:

-   AI Security Exposure Management
-   Wiz AI Security Findings integration \(part of the Vulnerability Response Integration with Wiz\)

## Imported data tables

Imported records are stored as configuration items in the following CMDB tables:

<table id="table_tx5_lpv_dkc"><thead><tr><th>

Wiz resource type

</th><th>

ServiceNow records created

</th></tr></thead><tbody><tr><td>

AI\_MODEL

</td><td>

AI product model, digital asset \(model\)Table: `cmdb_ai_model_product_model`

</td></tr><tr><td>

AI\_AGENT

</td><td>

AI product model, digital asset \(system\), AI function CITable: `cmdb_ai_system_component_product_model`

</td></tr><tr><td>

AI\_DATASET

</td><td>

AI product model, digital asset \(dataset\)Table: `cmdb_ai_dataset_product_model`

</td></tr><tr><td>

MCP\_SERVER

</td><td>

MCP product model, MCP function CI Table: `cmdb_mcp_product_model`

</td></tr><tr><td>

AI\_TOOL

</td><td>

AI toolTable: `sn_ent_ai_tool`

</td></tr><tr><td>

AI\_DEPLOYMENT

</td><td>

AI function CI

</td></tr><tr><td>

AI\_EXTENSION

</td><td>

AI function CI

</td></tr><tr><td>

AI\_GUARDRAIL

</td><td>

AI function CI

</td></tr><tr><td>

AI\_PIPELINE

</td><td>

AI function CI

</td></tr><tr><td>

AI\_SECURITY FINDING

</td><td>

AI function CI

</td></tr><tr><td>

AI\_SERVICE

</td><td>

AI function CI

</td></tr><tr><td>

IDE

</td><td>

AI function CI

</td></tr><tr><td>

CLOUD\_ORGANIZATION

</td><td>

AI function CI

</td></tr></tbody>
</table>-   **[Install the Wiz AI Service Graph Connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/wiz-ai-sgc-install-configure.md)**  
Configure the AI Service Graph Connector to connect ServiceNow to Wiz and import AI asset inventory and AI security finding metrics. Set the API URL and enter OAuth credentials.
-   **[Wiz to ServiceNow data mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/wiz-ai-sgc-mapping.md)**  
This section shows how Wiz GraphQL API fields map to ServiceNow fields for AI assets and AI security findings.

**Parent Topic:**[Unified Security Exposure Management integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/integrating-usem.md)

