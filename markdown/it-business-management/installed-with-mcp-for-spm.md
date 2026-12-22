---
title: Components installed with MCP for Strategic Portfolio Management
description: Reference information to provide additional details about MCP for Strategic Portfolio Management such as the fields, user roles, and tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/installed-with-mcp-for-spm.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, MCP for Strategic Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Components installed with MCP for Strategic Portfolio Management

Reference information to provide additional details about MCP for Strategic Portfolio Management such as the fields, user roles, and tables.

## Tools installed

|Tool name \[ID\]|Description|Role required|Annotation|
|----------------|-----------|-------------|----------|
|Get Goals \(sn\_spm\_mcp.get\_goals\)|Retrieves goals and objectives, providing foundational data for analysis and planning.|sn\_gf.goal\_user\_read|readOnlyHint|
|Generate Goal Insights \(sn\_spm\_mcp.generate\_goal\_insights\)|Generates AI-powered insights for goals and targets by cross-referencing historical data and identifying trends.|sn\_apw\_advanced.spw\_goal\_user\_read|readOnlyHint|
|Get Portfolio Plans \(sn\_spm\_mcp.get\_portfolio\_plans\)|Retrieves portfolio plans, including resource allocation and timeline details, to support strategic decision-making.|sn\_align\_core.ap\_read\_only|readOnlyHint|
|Generate Portfolio insights \(sn\_spm\_mcp.generate\_portfolio\_insights\)|Generates portfolio insights, including at-risk projects, delayed starts and ends, and dependencies, to highlight potential bottlenecks.|sn\_align\_core.ap\_read\_only|readOnlyHint|
|Generate Project Insights \(sn\_spm\_mcp.generate\_project\_insights\)|Detects project risks, analyzes status trajectory using predictive modeling, and provides actionable recommendations to mitigate delays.|project\_manager|readOnlyHint|
|Get Projects \(sn\_spm\_mcp.get\_projects\)|Retrieves projects with associated metadata such as ownership, deadlines, and budgetary constraints.|project\_manager|readOnlyHint|
|Get AI Status Report \(sn\_spm\_mcp.get\_ai\_status\_report\)|Generates a RAG \(Red, Amber, Green\) status report across resources, cost, schedule, and scope, using color-coded indicators to prioritize critical issues.|project\_manager|readOnlyHint|
|Identify Project Risks \(sn\_spm\_mcp.identify\_project\_risks\)|Detects AI-identified RIDAC risks and saves them to the risk table as AI drafts.|project\_manager|readOnlyHint|
|Get Demands \(sn\_spm\_mcp.get\_demands\)|Finds demands that you can read by number, text in the title or description, your own demands, or field filters. Results are listed newest first. This tool doesn't change any records.|it\_demand\_user|readOnlyHint|
|Get Similar Demands \(sn\_spm\_mcp.get\_similar\_demands\)|Finds demands that are similar to an existing demand or to an idea that you describe, so that you can avoid creating duplicates.|it\_demand\_user|readOnlyHint|
|Get Demand Work Notes and Comments \(sn\_spm\_mcp.get\_demand\_work\_notes\_and\_comments\)|Returns the comments of a demand, newest first. Returns work notes instead when you ask for them and have access to them.|it\_demand\_user|readOnlyHint|
|Create Demand \(sn\_spm\_mcp.create\_demand\)|Creates a demand in the Draft state after showing you a preview, and returns the demand number and a link to the record.|Any user| |
|Update Demand \(sn\_spm\_mcp.update\_demand\)|Changes one or more fields on an existing demand after showing you a preview, and returns the old and new value of each changed field.|it\_demand\_user|destructiveHint|

