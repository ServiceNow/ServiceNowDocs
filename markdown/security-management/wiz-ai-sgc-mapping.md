---
title: Wiz to ServiceNow data mapping
description: This section shows how Wiz GraphQL API fields map to ServiceNow fields for AI assets and AI security findings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/wiz-ai-sgc-mapping.html
release: australia
topic_type: reference
last_updated: "2026-08-06"
reading_time_minutes: 4
keywords: [Wiz, mapping, data mapping, AI Service Graph Connector]
breadcrumb: [AI Service Graph Connector for Wiz, Integrate, Unified Security Exposure Management, Security Operations]
---

# Wiz to ServiceNow data mapping

This section shows how Wiz GraphQL API fields map to ServiceNow fields for AI assets and AI security findings.

## View imported data

|Data|Table name|Where to view|
|----|----------|-------------|
|AI models|cmdb\_ai\_model\_product\_model|AI Discovery and AI Control Tower asset inventory|
|AI agents|cmdb\_ai\_system\_component\_product\_model, cmdb\_ci\_function\_ai|AI Discovery and AI Control Tower asset inventory|
|AI datasets|cmdb\_ai\_dataset\_product\_model|AI Discovery and AI Control Tower asset inventory|
|MCP servers|cmdb\_mcp\_product\_model, cmdb\_ci\_function\_mcp|AI Discovery and AI Control Tower asset inventory|
|AI tools|sn\_ent\_ai\_tool|**Filter navigator** &gt; **Table name**|
|AI deployments, extensions, guardrails, pipelines, services, security finding resources, IDEs, and cloud organizations|cmdb\_ci\_function\_ai|**Filter navigator** &gt; **Table name**|
|Digital ssets \(models, agents, datasets\)|Digital asset \(ALM\) tables|AI Control Tower asset inventory|
|AI security findings|sn\_ai\_disc\_wiz\_finding|**Filter navigator** &gt; **Table name**|

Summarized AI security finding metrics also appear on the AI Security Operations dashboard in AI Control Tower.

All CMDB records created by this connector use the discovery source **SG-Wiz**.

## Staging tables

Each import first writes the raw Wiz response into a staging \(import set\) table. Each table has one JSON column, u\_data.

|Data source|Staging table|
|-----------|-------------|
|SG-AI-Wiz Organization|sn\_ai\_disc\_wiz\_organization|
|SG-AI-Wiz AI Agent|sn\_ai\_disc\_wiz\_ai\_agent|
|SG-AI-Wiz AI Dataset|sn\_ai\_disc\_wiz\_ai\_dataset|
|SG-AI-Wiz AI Deployment|sn\_ai\_disc\_wiz\_ai\_deployment|
|SG-AI-Wiz AI Extension|sn\_ai\_disc\_wiz\_ai\_extension|
|SG-AI-Wiz AI Guardrail|sn\_ai\_disc\_wiz\_ai\_guardrail|
|SG-AI-Wiz AI Model|sn\_ai\_disc\_wiz\_ai\_model|
|SG-AI-Wiz AI Pipeline|sn\_ai\_disc\_wiz\_ai\_pipeline|
|SG-AI-Wiz AI Security Finding|sn\_ai\_disc\_wiz\_ai\_security\_finding|
|SG-AI-Wiz AI Service|sn\_ai\_disc\_wiz\_ai\_service|
|SG-AI-Wiz AI Tool|sn\_ai\_disc\_wiz\_ai\_tool|
|SG-AI-Wiz MCP Server|sn\_ai\_disc\_wiz\_mcp\_server|
|SG-AI-Wiz IDE|sn\_ai\_disc\_wiz\_ide|
|SG-AI-Wiz AI Security Metric Findings|sn\_ai\_disc\_wiz\_security\_metric\_findings|

## Mapping overview

Different asset types go through different processing paths, so the fields that get populated depend on the kind of resource.

## AI product models

These apply to AI\_MODEL, AI\_AGENT, AI\_DATASET, and MCP\_SERVER.

|Wiz field|Target field|
|---------|------------|
|name \(version token removed\)|name|
|name \(version token extracted, for example claude-3.5-sonnet = 3.5; 1.0 if none is found\)|version|
|graphEntity.properties.description|description|
|graphEntity.properties.status \(Active = In Production, Inactive = Retired\)|status|
|graphEntity.properties.cloudPlatform + name \(&lt;cloudPlatform&gt; - &lt;name&gt;\)|full\_name|
|\(derived from resource type: model, agent, dataset, or MCP server\)|cmdb\_model\_category|
|\(constant: SG-Wiz\)|source|

## Digital assets

Applies to AI\_MODEL \(asset type: model\), AI\_AGENT \(asset type: system\), and AI\_DATASET \(asset type: dataset\).

Each digital asset is linked to the product model created for the same resource.

|Wiz field|Target field|
|---------|------------|
|name \(version token removed\)|name|
|graphEntity.properties.externalId|external\_ref\_id|
|\(product model created for the same resource\)|model|
|\(derived from resource type\)|model\_category|
|\(constant: SG-Wiz\)|source\_system|

## AI function CIs \(Configuration items\)

CIs are created or updated through the Identification and Reconciliation Engine \(IRE\). MCP\_SERVER resources create cmdb\_ci\_function\_mcp CIs. All other types create cmdb\_ci\_function\_ai CIs.

Applies to AI\_AGENT, MCP\_SERVER, AI\_DEPLOYMENT, AI\_EXTENSION, AI\_GUARDRAIL, AI\_PIPELINE, AI\_SECURITY\_FINDING, AI\_SERVICE, IDE, and CLOUD\_ORGANIZATION.

Agents, MCP servers, and all AI infrastructure types \(deployments, extensions, guardrails, pipelines, services, IDEs\) and security findings get a configuration item record in the CMDB with these fields.

|Wiz field|Target field|
|---------|------------|
|name \(version token removed\)|name|
|id|object\_id|
|graphEntity.properties.externalId \(falls back to id\)|correlation\_id|
|graphEntity.properties.description|short\_description|
|graphEntity.firstSeen|first\_discovered|
|graphEntity.lastSeen|last\_discovered|
|\(product model created for the same resource, if any\)|model\_id|
|\(digital asset created for the same resource, if any\)|asset|
|\(constant: 1 – Operational\)|operational\_status|
|\(constant: 1 – Installed\)|install\_status|

## AI Tools

AI tools are handled separately and get a tool record. The source is set to SG-Wiz automatically.

Applies to AI\_TOOL.

|Wiz field|ServiceNow field|
|---------|----------------|
|name|name|
|name|title|
|\(constant: SG-Wiz\)|source\_information|

## AI security findings

The connector fetches the Wiz MODEL\_RISK, AGENT\_RISK, and RED\_TEAMING AI security finding types and stores them in sn\_ai\_disc\_wiz\_finding. Records are matched on the finding ID: existing findings are updated and new ones are inserted.

|Wiz field|Target field|
|---------|------------|
|id|finding\_id|
|type \(MODEL\_RISK = Scan; AGENT\_RISK, MCP\_RISK = Posture\)|finding\_category|
|type|finding\_type|
|name|name|
|severity|severity|
|status|status|
|reource.id|resource\_id|
|resource.name|resource\_name|
|resource.type|resource\_type|
|rule.id|rule\_id|
|rule.name|rule\_name|

|Wiz severity|ServiceNow severity|
|------------|-------------------|
|CRITICAL|Critical|
|HIGH|High|
|MEDIUM|Medium|
|LOW|Low|
|INFORMATIONAL|Informational|

|Wiz status|ServiceNow status|
|----------|-----------------|
|OPEN|Open|
|IN\_PROGRESS|In Progress|
|RESOLVED|Resolved|
|REJECTED|Rejected|

## AI Control Tower metrics

When the **SG-AI-Wiz AI Security Metric Findings** import finishes, the connector publishes summary metrics from open findings \(any status except Resolved or Rejected\) to the AI Security Operations dashboard, with the source **WIZ**.

Metrics are published only when AI Control Tower \(com.snc.ai\_securityandprivacy\) is active and Security Operations AI \(com.sn.sec.ai\) is not. If Security Operations AI is active, it publishes these dashboard metrics itself.

|Dashboard widget|Value|
|----------------|-----|
|Models with vulnerabilities \(model\_vulnerability\_num\_models\)|Number of distinct Wiz resources with open Scan findings|
|Vulnerabilities by category \(model\_vulnerability\_category\)|Open Scan findings counted by rule name|
|Vulnerabilities by severity \(model\_vulnerability\_severity\)|Open Scan findings counted by severity|

|Dashboard widget|Value|
|----------------|-----|
|Posture findings by severity \(ai\_posture\_by\_severity\)|Open Posture findings counted by severity|
|Agents with critical findings \(ai\_posture\_total\_number\_of\_agents\_evaluated\)|Number of distinct AI\_AGENT resources with open critical Posture findings|
|MCP servers with critical findings \(ai\_posture\_mcp\_servers\_with\_critical\_findings\)|Number of distinct MCP\_SERVER resources with open critical Posture findings|
|Tools with critical findings \(ai\_posture\_tools\_with\_critical\_findings\)|Number of distinct AI\_TOOL resources with open critical Posture findings|

Every severity is always reported with 0 when there are no findings. A severity bucket that becomes empty is reset on the dashboard instead of keeping its last value.

**Parent Topic:**[Wiz AI Service Graph Connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/wiz-ai-sgc.md)

