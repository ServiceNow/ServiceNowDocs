---
title: Architecture of the Impact Analysis AI Agent
description: The agent validates the record, splits the topology into chunks, assesses each chunk, and builds an impact card.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [Impact Analysis AI Agent, workflow, topology, AI agent tools]
breadcrumb: [Assess CMDB Impact agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the Impact Analysis AI Agent

The agent validates the record, splits the topology into chunks, assesses each chunk, and builds an impact card.

## Stages

1.  The agent identifies the change request or incident number in the request. If the request has no number, the agent asks for one.

2.  The agent validates the number with the Input Validation tool. The record must exist, must be a change request or an incident, and must have a configuration item set. If validation fails, the agent returns the validation message and stops.

3.  The agent resolves the input with the Resolve Input tool. The tool returns the CI of the record and a description of the change. The description comes from an AI summary of the record: the objective for a change request and the issue for an incident. If no summary is available, the tool uses the short description and the description of the record. For a change request in the New state, the tool skips the AI summary and uses those fields.

    The agent doesn't analyze canceled change requests or canceled incidents.

4.  The agent starts the analysis with the Impact Analysis Chunk tool. The tool splits the upstream relationships of the CI into chunks and starts the analysis in the background.

    If an analysis already exists for the record, the agent reuses it unless you ask to run the analysis again. The tool reads relationships of all types from the CI Relationship \[cmdb\_rel\_ci\] table, so Service Mapping associations in the svc\_ci\_assoc table aren't included. The tool keeps each level of the topology together in one chunk.

    When the topology reaches a limit, the agent analyzes part of the topology and indicates that some impacted CIs might be missing. For the limits, see [Properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-properties.md).

5.  The agent tells you that the analysis started and that the impacted items will be available shortly.

6.  The agent waits for the background analysis with the WaitingForChunkProcessing subflow. The wait can last several minutes.

    The agent assesses the chunks in order and passes the impacted CIs from earlier chunks forward as context. The agent retries a failed chunk twice. If a chunk fails a third time, the analysis stops and the result is partial. Running the analysis again resumes from that chunk.

7.  The agent displays the impact card with the Impact Analysis Skill Tool Formatter. The card shows the number of CIs at each impact level and, for each CI, its impact type, confidence, and reasoning.

8.  The agent displays the topology of the related CIs with the Get Full Topology tool.


## Tools

The Impact Analysis AI Agent uses the following tools.

|Tool|Description|
|----|-----------|
|Input Validation|Checks that the number belongs to an existing change request or incident that has a configuration item.|
|Resolve Input|Returns the CI and the change description for the record.|
|Impact Analysis Chunk|Splits the topology into chunks and starts the analysis in the background.|
|WaitingForChunkProcessing|Runs as a subflow that waits until the background analysis finishes.|
|Impact Analysis Skill Tool Formatter|Builds the impact card from the stored results.|
|Get Full Topology|Identifies the analysis run so that the topology can be displayed.|

