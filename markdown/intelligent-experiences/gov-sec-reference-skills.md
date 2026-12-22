---
title: Security skills
description: Review the AI skills that support security metrics in Super Intelligence Control Tower, the metrics each skill supports, and where to turn each skill on or off.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-sec-reference-skills.html
release: brazil
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Reference, Managing AI asset security, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Security skills

Review the AI skills that support security metrics in Super Intelligence Control Tower, the metrics each skill supports, and where to turn each skill on or off.

## Skills and the metrics they support

|Skill|Supports|Description|
|-----|--------|-----------|
|Agent System Prompt Leakage|System prompt leakage|Detects when AI agents potentially disclose their system prompts or internal instructions.|
|AiSP AWS IAM Privileged Policy Checker|Privileged AI agents, Excessive agency|Identifies AI agents that have elevated permissions.|
|Correctness Detection|Correctness detection|Measures whether the information in a model's response is factually accurate and logically valid given the prompt and context.|
|Secure Policy Violation Detection|Data integrity incident detection|Detects potential violations of certain LLM guardrail policies in LLM responses.|
|Security Posture Summarizer \(legacy experience\)|AI insights \(legacy experience\)|Summarizes positives and potential issues to resolve to improve your security posture. \(legacy experience\)|
|Vault Output Deviation Detection|Agentic goal deviation|Detects when AI agents may be deviating from their intended role or objective.|

## Turn skills on or off

By default, the skills are inactive. A metric that uses a skill doesn't collect data while the skill is inactive.

To turn a skill on or off, navigate to **AI Admin Hub** &gt; **AI Skills** &gt; **Platform** &gt; **Control Tower**.

You can turn skills on or off only in the global domain, except for the Security Posture Summarizer skill. If you're in another domain, a message tells you to switch to the global domain.

## Default LLM

The Data integrity incident detection, Correctness detection, Agent goal deviation, Excessive agency, Prompt injection, and System prompt leakage metrics use the default LLM set for each skill, unless Multiple LLM analysis is selected in Post-runtime settings.

For example, for the Agent goal deviation metric, the default LLM for the Vault Output Deviation Detection skill is used.

**Parent Topic:**[Managing AI asset security reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-reference.md)

