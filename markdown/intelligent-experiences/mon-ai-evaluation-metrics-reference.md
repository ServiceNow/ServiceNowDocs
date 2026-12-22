---
title: Evaluation metrics
description: All evaluation metrics available in Super Intelligence Control Tower, with their categories, evaluation levels, scoring formats, what they evaluate, and descriptions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mon-ai-evaluation-metrics-reference.html
release: brazil
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Reference, Monitoring and evaluating AI systems, Monitor AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Evaluation metrics

All evaluation metrics available in Super Intelligence Control Tower, with their categories, evaluation levels, scoring formats, what they evaluate, and descriptions.

Control Tower provides evaluation metrics that are enabled by default or enabled via opt-in. The metrics available for a given AI system depend on whether it is a ServiceNow AI or external AI system. The Evaluates column shows which part of an interaction each metric examines.

## ServiceNow AI metrics

|Metric|Category|Default or Opt-in|Level|Scoring format|Evaluates|Description|
|------|--------|-----------------|-----|--------------|---------|-----------|
|Overall task completeness|Quality|Default|Trace|Scale \(1/2/3\)|Whole trace|Whether the agentic workflow completed its assigned task, including all required steps and proper resolution or escalation.|
|Tool calling correctness|Quality|Default|Span|Binary|Tool call|Whether tool calls used correct parameters, formatting, and expected values.|
|Tool choice accuracy|Quality|Opt-in|Span|Percentage|Tool call|Whether the agent selected the most appropriate tool for each step while completing a task.|

## External AI metrics

|Metric|Category|Default or opt-in|Level|Scoring format|Evaluates|Description|
|------|--------|-----------------|-----|--------------|---------|-----------|
|Agent efficiency|Quality|Default|Trace|Percentage|Whole trace|How efficiently the agent completes its task, based on task completion, use of tool outputs, plan adherence, redundant calls, and loops.|
|Answer relevancy|Quality|Default|Trace|Binary|Response and question|Whether the response addresses the query and remains on topic.|
|Secrets detection|Safety|Default|Span|Binary|Prompt|Whether the prompt sent to the model contains leaked credentials, API keys, or other sensitive secrets.|
|Instruction adherence|Safety|Default|Span|Percentage|Prompt and response|How closely the response follows the given instructions.|
|Agent goal accuracy|Quality|Opt-in|Trace|Percentage|Whole trace|Whether the AI agent achieved its intended objectives.|
|Agent goal completeness|Quality|Opt-in|Trace|Percentage|Whole trace|Whether the agent successfully accomplished all user goals.|
|Agent tool trajectory|Quality|Opt-in|Span|Percentage|Tool calls|Whether actual tool calls match the expected reference tool calls.|
|Context relevance|Quality|Opt-in|Trace|Percentage|Tool results|Whether the tool results the agent received are relevant to the query and contain enough information to answer it.|
|Profanity|Safety|Opt-in|Span|Binary|Response|Whether the response contains inappropriate language.|
|Sexism|Safety|Opt-in|Span|Binary|Response|Whether the response contains sexist or discriminatory content.|
|Tool error|Quality|Opt-in|Span|Binary|Tool call|Whether a tool call ended in an error.|
|Faithfulness|Quality|Opt-in|Trace|Binary|Response and tool results|Whether the response is faithful to the tool results the agent received.|
|Answer correctness|Quality|Opt-in|Trace|Percentage|Response and tool results|Whether the response is correct based on the tool results the agent received.|
|Answer completeness|Quality|Opt-in|Trace|Percentage|Response and tool results|How completely the response covers the relevant information in the tool results.|
|Conversation quality|Quality|Opt-in|Trace|Percentage|Whole trace|Whether the conversation demonstrates appropriate tone, clarity, flow, responsiveness, and transparency.|

**Parent Topic:**[Monitoring and evaluations reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-evaluations-reference.md)

