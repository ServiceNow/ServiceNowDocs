---
title: Allow list interaction matrix
description: The allow list interaction matrix describes the system behavior based on the configured allow list options.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/allow-list-interaction-matrix.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: reference
last_updated: "2026-11-22"
reading_time_minutes: 1
breadcrumb: [ACC-F reference, Agent Client Collector reference, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Allow list interaction matrix

The allow list interaction matrix describes the system behavior based on the configured allow list options.

|allow-list|plugin list present|allow-list-combine|allow-list-global-only|Result|
|----------|-------------------|------------------|----------------------|------|
|no \(property removed or empty\)|any value|any value|any value|enforcement off|
|yes|no|any value|any value|global file only|
|yes|yes|false|false|plugin list only|
|yes|yes|true|false|combine list \(default\)|

**Parent Topic:**[Agent Client Collector Framework reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/agent-client-collector-reference.md)

