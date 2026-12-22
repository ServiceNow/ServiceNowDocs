---
title: Issues module integration dependencies with BCM
description: The following GRC applications are required for Issues integration with BCM.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/issues-bcm-dependencies.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [BCM, issues, dependencies]
breadcrumb: [Managing issues from Business Continuity Workspace, Manage, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Issues module integration dependencies with BCM

The following GRC applications are required for Issues integration with BCM.

|Capability|Application|Dependency type|
|----------|-----------|---------------|
|Issues and Issue remediation tasks modules|GRC: Profiles|Soft dependency|
|Issue triage module|GRC: Advanced Core|Soft dependency|
|Issues layout|GRC: Issue Management|Soft dependency|
|Vertical layout|Record page vertical template \(sn-rec-pg-vertical\)|Auto-installed with GRC Base Workspace \(app-grc-base-workspace\)|
|Issue AI capabilities \(issue summarization, issue submission agent, issue resolution agent\)|GRC GenAI \(**sn\_grc\_genai**\)|Soft dependency|

