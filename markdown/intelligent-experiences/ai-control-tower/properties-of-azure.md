---
title: Properties of Azure Foundry
description: System properties for AI Service Graph Connector for Azure AI Foundry.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/intelligent-experiences/ai-control-tower/properties-of-azure.html
release: zurich
product: AI Control Tower
classification: ai-control-tower
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Microsoft, Service Graph Connectors for AI Control Tower, AI connections, Explore, Super Intelligence Control Tower \(legacy\), Enable AI experiences]
---

# Properties of Azure Foundry

System properties for AI Service Graph Connector for Azure AI Foundry.

<table id="table_fzn_bjj_m3c"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ai\_msft\_integ.usage\_data\_lookback

</td><td>

Number of days to look back for fetching threads before the run collection window starts time.Type: Integer

Default value: 3

Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_ai\_msft\_integ.usage\_first\_run\_lookback\_days

</td><td>

Number of days to look back for usage data on first run \(when no last\_success\_import\_time exists\).Type: Integer

Default value: 30

Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_ai\_msft\_integ.microsoft\_partition\_size

</td><td>

When we want to discover in large number of resources.Type: Integer

Default value: 10

</td></tr></tbody>
</table>