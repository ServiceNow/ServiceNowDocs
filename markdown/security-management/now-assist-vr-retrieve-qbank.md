---
title: Sample queries for the Retrieve Vulnerability Response data agentic workflow
description: The following sample prompts might help you become familiar with the Retrieve Vulnerability Response data agentic workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/now-assist-vr-retrieve-qbank.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [References for generative AI, Reference, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Sample queries for the Retrieve Vulnerability Response data agentic workflow

The following sample prompts might help you become familiar with the Retrieve Vulnerability Response data agentic workflow.

## Notes on queries and prompts

You can enter prompts or queries in natural language. Based on your role, suggestion questions or prompts for a topic are also provided dynamically by the AI agent.

For Application Vulnerability Response findings, substitute application vulnerable items \(AVITs\) for \(VITs\) in your queries.

-   This AI agent is designed to help you answer query-related questions about data for Vulnerability Response and Application Vulnerability Response findings.
-   Prompts that involve any sort of data analysis of the vulnerability data that might match your questions are not supported by this AI agent.
-   The AI agent searches for the vulnerability data that matches your question, retrieves it, and creates responses for you based on the data available.
-   You might prefer to provide as much detail as you can for your questions to help the AI agent.

    For example, as a remediation owner, if you ask the agent a general question such as, **Retrieve all the vulnerable items with scores 5 or greater**, the AI agent's response might be, `No vulnerable items with scores 5 or greater were found. You may want to rephrase your question or adjust your criteria.`

    On findings records, there are multiple fields that might be populated by numeric values such as Risk rating, Risk score, Common Vulnerability Scoring System \(CVSS\), and Exploit Prediction Scoring System \(EPSS\). Given this request, the AI agent won't know which field you want unless you specify it or provide more details. You can help the AI agent by being specific and rephrasing your question to something like, **Show me all the open VITs with Risk rating 1 - Critical**.

-   As long as you do not close the conversation, the AI agent uses the context of the conversation for its next response. Select the plus icon \(\[Omitted image "dlp-plus-icon.png"\] Alt text: Icon that indicates you can start a new chat\) to start a new chat.
-   Be sure to check the answers for accuracy.

## IT Remediation owner

**Note:** These tables are not exhaustive lists. Your results for the following sample prompts may vary. The AI agent searches for the vulnerability data that matches your question, retrieves it, and creates responses for you based on the data that is available.

|Samples|
|-------|
|Show me all the open VITs with a remediation target within the next 7 days.|
|Show me all the open critical VITs that are internet-facing and assigned to me.|
|Show me all the open VITs that are currently assigned to me.|
|Show me all the deferred VITs assigned to me that will expire within the next 30 days.|

## Vulnerability analyst or admin

|Samples|
|-------|
|Show me all open VITs with active exploits in the wild.|
|Show me all the open critical VITs that have a remediation target within 7 days.|
|Show me all the open VITs that are internet-facing.|
|Show me all the deferred VITs that are about to expire in 7 days.|
|Show me all the VITs that are currently unassigned.|

**Parent Topic:**[ServiceNow Otto for Unified Security Exposure Management reference information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/now-assist-vulnerability-response-reference.md)

