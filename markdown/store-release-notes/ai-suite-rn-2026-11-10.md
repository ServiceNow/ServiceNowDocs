---
title: November 10 2026 AI Suite release notes
description: AI Suite version and compatibility information for the November 10 2026 release on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/ai-suite-rn-2026-11-10.html
release: store
topic_type: reference
last_updated: "2026-11-10"
reading_time_minutes: 76
breadcrumb: [November 2026, AI Suite release notes]
---

# November 10 2026 AI Suite release notes

AI Suite version and compatibility information for the November 10 2026 release on the ServiceNow Store.

Note: AI Suite versions are cumulative. For app version updates that have been carried forward from previous releases, refer to the release notes page for the application's "Last updated" date or the ServiceNow Store app listing. See [AI suite versions](https://www.servicenow.com/docs/r/intelligent-experiences/now-assist-suites-app-mgr.html) for more details.

For more information about model providers and third-party LLMs, see [Model provider updates](https://www.servicenow.com/docs/r/intelligent-experiences/servicenow-large-language-model-now-llm/now-llm-model-updates.html).

## Suite version 28.13.20261110 - Zurich Patch 13

<table><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

AI Agents for Discovery

</td><td>

3.2.2

</td><td>

Fixed

 Security defects in the Certificate Management Renewal AI Agent have been resolved.

</td></tr><tr><td>

AI Agents for Universal Request

</td><td>

1.1.3

</td><td>

This release contains no functional changes, code modifications, or new features. The version number has been incremented to maintain alignment with the September release schedule. All existing functionality remains unchanged and fully compatible with previous versions. This update is primarily administrative.

</td></tr><tr><td>

AI Authoring for Catalog Builder

</td><td>

8.0.3

</td><td>

What's New

 Generate client scripts with AIDescribe the behavior you want for a catalog item in plain language, and ServiceNow Otto generates the right automation for you - in case of Catalog Client Script - no coding required.

 AI-assisted question containersDescribe how you'd like your catalog item's questions organized - for example, a two-column container with a title - and ServiceNow Otto builds the container, sets its layout, and places the questions for you.

 Enhancements.

 Improved usage insights for AI-assisted catalog generationExpanded analytics now give administrators clearer visibility into how AI authoring is being used across their catalog, including generation outcomes and knowledge-base suggestion activity - supporting better adoption tracking and reporting.

</td></tr><tr><td>

AI Experience Framework Skills

</td><td>

1.4.4

</td><td>

Support for building widgets in the new format. Users can now build widgets compatible with the pro-code developer experience, with support for ACLs and configuration framework.

</td></tr><tr><td>

AI Platform skills

</td><td>

3.2.2

</td><td>

-   Deprecating legacy navigation skill.
-   Removing retrieval-style commands from the navigation workflow and agent.
-   Adding record management agent for mutations to agentic workflows.
-   Widget rendering for premium chat in the navigation workflow.

</td></tr><tr><td>

AI Search RAG

</td><td>

7.0.3

</td><td>

New

 -   Enabled Reranker for Search.
-   Enabled RAG MCP.

</td></tr><tr><td>

AIS ZTSD Gemma

</td><td>

1.0.6

</td><td>

New

 -   Gemma embedding model integration enables automated indexing of configured data sources. The system now ingests and indexes data sources specified for Gemma embedding, triggering semantic ingestion at regular intervals and tracking indexing status for each source.
-   Admins can now configure Gemma embedding model settings. The Gemma embedding model and its related configurations are now available for setup and management, allowing tailored embedding workflows for supported data sources.

 Changed

 -   The Gemma embedding ingestion trigger interval has been increased from 5 to 15 minutes. The ingestion process now handles missing configuration gracefully and reports completion status reliably.
-   The Gemma embedding model identifier has been updated for consistency, and semantic index queries now use direct configuration lookup for improved accuracy.
-   Ingestion tracking now preserves state and batch persistence, ensuring that already-indexed data sources are not re-ingested and status is maintained across runs.

</td></tr><tr><td>

Catalog Conversational Coverage

</td><td>

6.2.1

</td><td>

Fixed

 Minor enhancements and defect fixes.

</td></tr><tr><td>

Change Management AI Orchestrator

</td><td>

1.0.4

</td><td>

Change Management AI Orchestrator introduces an AI-driven orchestration layer for Change Management that autonomously prepares change requests by coordinating multiple specialized AI agents. The objective of this release is to reduce manual effort, improve preparation quality, and deliver approval-ready changes while keeping governance and approval decisions under customer control.

 This release is available as a Controlled Availability \(CA\) release and is intended for selected customers participating in the CA program.

 New

 Multi-agent orchestration

 Provides orchestration support for the following participating capabilities:

 -   CI Identification: An intelligent CI capability analyzes the change context and recommends relevant CIs, simplifying CI selection.
-   Change Plan Preparation: Generates implementation details, test plans, justification, and backout plans based on the change context.
-   Risk Assessment: Automatically completes the risk assessment survey and triggers applicable risk conditions to determine the risk score.
-   Quality Assessment: Evaluates the quality of the change based on the prepared implementation plan and supporting information.
-   Schedule Recommendation: Identifies scheduling conflicts and guides users toward an appropriate change schedule.
-   Change Summarization: Generates a consolidated summary of the change to provide approvers with the relevant context before approval.

 Overall, the Change Management AI Orchestrator coordinates these capabilities to produce a consolidated, approval-ready change record containing implementation details, readiness information, risk and quality assessments, scheduling recommendations, and an overall change summary.

 The Orchestrator also supports human-in-the-loop governance, pausing when user confirmation is required, such as during CI selection, while maintaining appropriate governance and auditability throughout the process.

</td></tr><tr><td>

Dashboard and visualization export

</td><td>

1.4.1

</td><td>

Fixed

 Ensure the Dashboard and Data visualization export skill is available from the AI Admin Hub for activation and deactivation.

</td></tr><tr><td>

Flow Designer GenAI

</td><td>

30.1.4

</td><td>

Fixed

 Fixed an issue in MCP for Flow where a property parsing error caused compatibility checks to incorrectly reject non-string data types.

</td></tr><tr><td>

Flow troubleshooting agent

</td><td>

1.0.12

</td><td>

New

 -   Debug production errors - Surface and diagnose production flow failures that are typically hard to discover and reproduce.
-   Troubleshoot trigger issues in context - Launch the troubleshooting agent directly from the record to investigate trigger-related problems where they occur.
-   Resolve approval errors - Pinpoint what went wrong in approval flows and how to fix it.
-   Answer general flow questions - Ask the agent any flow-related query and get clear, conversational answers.
-   Root cause in minutes - Receive a plain-language summary and root cause analysis in minutes, not hours.

</td></tr><tr><td>

Intelligent Approvals

</td><td>

3.0.10

</td><td>

New

 -   Human in the loop- condition builder support.
-   Knowledge Base article as a source to Intelligent approval policy.

 Fixed

 -   Defects.
-   Tech debt.

</td></tr><tr><td>

Metadata Search

</td><td>

1.2.1

</td><td>

Metadata search results now display consistently and accurately. Issues with incomplete or incorrect metadata listings have been resolved.

</td></tr><tr><td>

Microsoft Azure OEM Translator Service Spoke

</td><td>

4.0.2

</td><td>

Fixed

 As part of this patch release, we fixed an issue pertinent to batch translation.

</td></tr><tr><td>

Notifications Email Agents

</td><td>

3.0.2

</td><td>

New

 -   Omnichannel Intent Detection platform is extended: A global Intent Library, intent detection skill, resolution skill, and integration with Agent Advisor are delivered, supporting multi-channel interactions and automatic intent discovery.
-   Intent Tracking schema and APIs are introduced: Intent tracking supports indexed storage, purge policy, ACLs, and access APIs.
-   Intent Detection Skill and Resolution Detection Skill are available: The system detects intents and evaluates resolution outcomes for interactions, supporting load testing and multi-intent processing.
-   Triggering of intent detection and resolution skills on interaction closure is automated: When an interaction transitions to Closed Complete or Closed Abandoned, skills execute reliably and idempotently for both voice and chat.
-   Transformation and deduplication skills for automation opportunities: Automation clusters are transformed into candidate intents and checked for duplication against the library.
-   Custom notification creation and management is now available for provider notifications: Users can create, edit, and delete provider notification subscriptions, including specifying delivery channels, conditions, schedules, and durations. Provider subscriptions are surfaced in the Custom notifications tab, with v2 channels supported in filters and per-channel toggling.
-   Custom notification request workflow is introduced: Users can submit custom notification requests, which are reviewed by notification admins. Approved requests activate the notification; rejected requests delete it. Operational notifications inform admins and requestors of lifecycle events.

</td></tr><tr><td>

PA AI Tools

</td><td>

1.0.4

</td><td>

New

 -   Added data visualization tool for better analytics experience in Otto chat.
-   Ability to view source \(table, filter, etc.\) behind the data in response.
-   Ability to drill down to view lists/records.

</td></tr><tr><td>

Quote AI agent

</td><td>

3.0.8

</td><td>

The quote agent now recognises more everyday phrasings for creating, updating and discounting quotes, and tells you clearly what to do when a quote PDF cannot be generated because no document template is attached. Quote agent roles and access permissions are now included in the installed package.

</td></tr><tr><td>

RAG for code generation

</td><td>

1.1.14

</td><td>

Fixed

 -   Log spam removed.
-   Virtual tables are no longer indexed, preventing unnecessary data processing.

</td></tr><tr><td>

ServiceNow Otto for CPQ

</td><td>

1.1.8

</td><td>

Bundles the latest Quote AI agent and CPQ Config Agent A2A.

</td></tr><tr><td>

ServiceNow Otto for Document Voice

</td><td>

2.0.11

</td><td>

Fixed

 Domain separation issue when configuring, the configuration process now maintains proper separation between domains.

</td></tr><tr><td>

ServiceNow Otto for Error Framework

</td><td>

1.2.0

</td><td>

Changed

 AI Insights now uses cache instead of refreshing every time.

</td></tr><tr><td>

ServiceNow Otto for Process Mining

</td><td>

4.1.5

</td><td>

New

 -   Move all ServiceNow Otto for Process Mining skills from Now Assist \(ServiceNow Otto\) for Creator to Now Assist \(ServiceNow Otto\) for Platform.
-   Added two ServiceNow Otto for Process Mining skills for filling in the process configuration and helping with the state field mapping.
-   Allow Skill ACL customization.

 Changed

 Update defaults to the latest models for 3P providers for Worknotes and Highlights.

 Fixed

 Several fixes on 3p models, ACL customization, and task completions.

</td></tr><tr><td>

ServiceNow Otto for Unified Security Exposure Management

</td><td>

6.0.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

Task Plan Template AI Agents

</td><td>

2.0.1

</td><td>

New

 -   AI-powered template creation from your documents and diagrams: Upload your process documents or diagrams, and our AI agent reads through them, finds the tasks and dependencies. Template AI agent converts the identified tasks into template and template items and creates a draft template for you to review and edit.
-   Duplicate template detection: When you create a new task plan template, the system shows you similar existing templates that already exist in your system. Review them, select one before proceeding.
-   ServiceNow Otto panel discoverability and UI action for template creation: The template creation workflow is accessible from ServiceNow Otto panel and from the task plan template list itself. Start creating templates from wherever you are in the system.

</td></tr></tbody>
</table>|App name|Version number|Last updated|
|--------|--------------|------------|
|@servicenow/sn-ai-engagement-experience|3.7.2|2026-10-08|
|Advanced Approval Management AI|1.1.1|2026-08-07|
|AI Admin Center|6.1.6|2026-10-08|
|AI Admin Hub|10.4.6|2026-10-29|
|AI Agent Advisor|1.5.0|2026-10-08|
|AI agents and skills for Quote Management|3.0.1|2026-07-09|
|AI Agents for ACC|1.0.3|2026-04-09|
|AI Agents for AIOps|1.13.3|2026-10-08|
|AI Agents for CSM - Complaint Case|1.5.1|2026-08-07|
|AI Agents for Customer Success Management|2.7.22|2026-10-08|
|AI Agents for Discovery|3.2.2|2026-09-10|
|AI Agents for Domain Separation|1.0.5|2026-04-09|
|AI Agents for Employee Experience|2.3.4|2026-08-07|
|AI Agents for Health and Safety|1.3.4|2026-07-09|
|AI Agents for Health Log Analytics|2.7.2|2026-10-08|
|AI Agents for HR Service Delivery|7.4.3|2026-10-08|
|AI Agents for ITAM|5.1.0|2026-10-08|
|AI Agents for Meetings|1.0.11|2026-10-08|
|AI Agents for Retail Service Management|1.3.2|2026-08-07|
|AI Agents for Service Exchange Provider|1.1.13|2026-11-05|
|AI agents for SLO|2.3.1|2026-10-08|
|AI agents for Synthetic Monitoring|1.4.4|2026-07-09|
|AI Agents for Talent|6.1.0|2026-10-08|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|AI Agents for Universal Request|1.1.3|2026-09-10|
|AI Agents for Workplace Service Delivery|3.3.12|2026-10-08|
|AI Analytics|5.4.3|2026-10-08|
|AI Authoring for Catalog Builder|8.0.3|2026-09-10|
|AI Control Tower for ServiceNow Otto|7.1.1|2026-10-08|
|AI Dashboard Insights|1.3.4|2026-08-07|
|AI Data Explorer|5.2.14|2026-11-05|
|AI Data Kit|9.1.3|2026-10-08|
|AI Desktop Actions|7.0.0|2026-10-08|
|AI Enhanced Recommended Actions|1.0.5|2026-08-07|
|AI Experience Framework Skills|1.4.4|2026-09-10|
|AI features for Deal Registration|1.0.3|2026-10-08|
|AI for document designer|23.1.2|2026-10-08|
|AI Help Framework|2.0.5|2026-10-08|
|AI Native Experience for AI Control Tower - ServicenowAI|3.1.3|2026-08-24|
|AI Platform skills|3.2.2|2026-09-10|
|AI Search RAG|7.0.3|2026-09-10|
|AI Skill Kit|10.1.2|2026-10-08|
|AI slot-filling for catalog items|1.4.5|2026-08-07|
|AI Specialists for Security Incident Response|1.0.5|2026-07-09|
|AI Troubleshooting|4.1.4|2026-08-07|
|AI Websearch|4.1.2|2026-10-08|
|AIOps Agentic Workforce|2.2.8|2026-10-08|
|AIS ZTSD Gemma|1.0.6|2026-09-10|
|Alert Assist|3.13.4|2026-10-08|
|Amazon Bedrock Spoke|1.6.0|2026-10-08|
|Analytics Generation|4.1.21|2026-10-08|
|App Generation|28.3.12|2026-07-09|
|App Summary|28.2.6|2025-12-11|
|Assist Order Management AI Agent|2.1.7|2026-11-05|
|ATF troubleshooting agent|1.0.6|2026-03-12|
|Build Agent Premium|1.5.5|2026-08-07|
|Care Team Operations AI agent collection|2.0.4|2026-08-07|
|Catalog Conversational Coverage|6.2.1|2026-09-10|
|Change Management AI Orchestrator|1.0.4|2026-09-10|
|Chat Recommendation|1.10.0|2026-10-08|
|Chat Summarization for Virtual Agent|1.12.9|2026-10-08|
|CMDB MCP Server|1.0.1|2026-07-09|
|Common AI Framework|2.1.1|2026-10-08|
|Content Understanding|7.2.0|2026-10-08|
|Conversation Evaluator|3.2.2|2026-10-08|
|Conversation Improvement themes|1.0.8|2026-05-05|
|Conversation Insights|3.2.0|2026-10-08|
|Conversational Catalog Requests|8.1.2|2026-10-08|
|Conversational Help|2.0.3|2026-03-12|
|Conversational Studio|13.0.4|2026-10-08|
|Conversational subflows and actions|30.0.4|2026-08-07|
|CTO Voice AI Agents|2.0.7|2026-08-07|
|Custom App Record Summarization|30.2.3|2026-10-08|
|Customer Service Management AI agent collection|8.0.4|2026-10-08|
|Customer Service RMA AI Agents|1.0.2|2026-03-12|
|Dashboard and visualization export|1.4.1|2026-09-10|
|DocIntel Vision AI Agent|2.0.1|2026-06-16|
|Document Intelligence for Contract Management Content Pack|1.5.0|2026-07-09|
|Dynamic Guidance|28.6.2|2026-10-08|
|Employee Slate \(built for Now Assist\)|1.1.17|2026-10-08|
|External content connectors - ServiceNow Otto agent|1.2.0|2026-08-07|
|Field Service Management AI agent collection|4.0.5|2026-08-07|
|Financial Services Operations AI agent collection|3.0.3|2025-12-11|
|Flow Designer GenAI|30.1.4|2026-09-10|
|Flow Generation|28.4.4|2026-08-07|
|Flow Summarization|28.4.4|2026-08-07|
|Flow troubleshooting agent|1.0.12|2026-09-10|
|Form data collector|2.0.0|2025-12-11|
|FSM Scheduling AI Agent Collection|1.0.7|2026-06-16|
|Generative AI Controller|15.1.2|2026-10-08|
|Google Gemini Spoke|1.6.2|2026-08-07|
|GRC Common GenAI|22.0.7|2026-08-07|
|GRC Shared GenAI|22.2.3|2026-08-07|
|Group-Action Framework|8.1.0|2026-10-08|
|HR Voice AI Agents|2.4.1|2026-10-08|
|IBM watsonx Spoke|1.0.4|2025-01-30|
|Insights Clustering Utils|3.5.0|2026-10-08|
|Intelligent Approvals|3.0.10|2026-09-10|
|IRM Compliance GenAI|22.2.5|2026-08-07|
|IRM Risk GenAI|22.2.4|2026-08-07|
|IT Service Management AI agent collection|12.1.0|2026-11-05|
|IT Service Management AI voice agent collection|1.4.0|2026-06-16|
|ITOM AI Agents For Service Mapping|1.4.3|2026-10-08|
|ITSM Autonomous Workforce|1.3.1|2026-11-05|
|ITSM L1 AI Specialist|1.3.1|2026-11-05|
|ITSM MCP Server|3.3.4|2026-11-05|
|Keyboard Shortcuts AI Skills|1.0.4|2026-08-07|
|Knowledge Center|31.33.7|2026-10-08|
|Knowledge Graph|8.4.1|2026-10-08|
|LEAP|4.4.0|2026-10-08|
|List AI Experience|3.1.6|2026-10-08|
|Manage Invoice Operations|1.1.2|2026-07-09|
|Manage Order Operations|2.0.3|2026-06-16|
|Manufacturing Commercial Operations AI agents collection|5.0.0|2026-10-08|
|MCP for Strategic Portfolio Management|1.0.2|2026-06-16|
|Metadata Search|1.2.1|2026-09-10|
|Microsoft Azure AI Speech Spoke|1.0.1|2025-06-05|
|Microsoft Azure AI Spoke|1.0.3|2025-01-30|
|Microsoft Azure OEM Translator Service Spoke|4.0.2|2025-07-10|
|Microsoft Azure OpenAI Generative AI Spoke|3.13.0|2026-10-08|
|MID Guardian|1.0.4|2025-12-11|
|Mobile Builder AI|27.6.0|2026-07-09|
|Model Context Protocol Client|2.4.5|2026-10-08|
|Model Context Protocol Server|1.9.1|2026-10-08|
|Notifications Email Agents|3.0.2|2026-09-10|
|Now Assist AI Helper - Galileo Inside|2.1.2|2025-10-16|
|Now Assist for Platform for Requestor|3.1.0|2026-05-05|
|Now Assist for Playbook|28.0.1|2025-12-11|
|Now Assist for Prompt Assistance|6.1.5|2026-10-08|
|Now Assist for Purchase Order Management \(POM\)|1.2.0|2026-06-16|
|Now Assist for Security Incident Response integrations|1.1.1|2026-01-20|
|Now Assist for Vault|1.0.4|2026-03-12|
|Now Assist in Contract Management|2.3.2|2026-07-09|
|observ-ai-agents-app|6.4.1|2026-10-08|
|OpenAI Generative AI Spoke|3.4.0|2025-07-31|
|OT Manager Foundation|3.3.3|2026-06-16|
|PA AI Tools|1.0.4|2026-09-10|
|Platform AI Agents and Skills|14.1.5|2026-10-08|
|prompt-management|3.0.2|2026-10-08|
|Public Sector Digital Services AI Agent Collection|2.1.1|2026-10-08|
|Query Generation|7.0.1|2026-10-08|
|Quote AI agent|3.0.8|2026-09-10|
|RAG for code generation|1.1.14|2026-09-10|
|Recommendation template|22.0.4|2026-08-07|
|Recommended Actions for Security Operations|2.3.7|2026-10-08|
|Sales Development AI Agents|1.0.10|2026-08-07|
|Screen Summarization|1.2.6|2026-08-07|
|Service Catalog AI Core|1.1.3|2026-10-08|
|ServiceNow AI Lens|8.2.1|2026-11-05|
|ServiceNow Arc|1.1.2|2026-11-05|
|ServiceNow Otto Agents for requestor|3.7.9|2026-10-08|
|ServiceNow Otto AI Agents|9.1.7|2026-10-22|
|ServiceNow Otto AI web agent|34.0.3|2026-10-08|
|ServiceNow Otto context menu|3.10.4|2026-10-08|
|ServiceNow Otto Conversational Data Collection|10.2.41|2026-11-05|
|ServiceNow Otto for Accounts Payable Operations \(APO\)|8.1.0|2026-08-07|
|ServiceNow Otto for AI Control Tower|25.0.3|2026-10-08|
|ServiceNow Otto for AI Search|18.1.2|2026-10-08|
|ServiceNow Otto for App Engine|30.2.1|2026-10-08|
|ServiceNow Otto for Automation Center|1.3.0|2026-08-07|
|ServiceNow Otto for Care Team Operations|2.0.6|2026-08-07|
|ServiceNow Otto for Code|28.5.28|2026-08-07|
|ServiceNow Otto for Collaborative Work Management \(CWM\)|6.2.3|2026-08-07|
|ServiceNow Otto for Configuration Management Database \(CMDB\)|4.5.1|2026-10-08|
|ServiceNow Otto for Contract Analysis|1.1.0|2026-10-08|
|ServiceNow Otto for Conversational Spokes|1.1.2|2026-08-07|
|ServiceNow Otto for CPQ|1.1.8|2026-09-10|
|ServiceNow Otto for Creator|28.10.2|2026-10-08|
|ServiceNow Otto for CSM Complaint Case|2.3.2|2026-10-08|
|ServiceNow Otto for Customer Service Management \(CSM\)|16.0.6|2026-10-08|
|ServiceNow Otto for Digital End-user Experience \(DEX\)|5.3.0|2026-11-05|
|ServiceNow Otto for Document Voice|2.0.11|2026-09-10|
|ServiceNow Otto for Employee Experience|4.4.3|2026-08-07|
|ServiceNow Otto for Enterprise Architecture \(EA\)|7.6.0|2026-10-08|
|ServiceNow Otto for Error Framework|1.2.0|2026-09-10|
|ServiceNow Otto for Field Service Management|11.0.6|2026-08-07|
|ServiceNow Otto for Finance and Procurement|7.1.0|2026-08-07|
|ServiceNow Otto for Financial Services Operations \(FSO\)|2.1.4|2026-08-07|
|ServiceNow Otto for Hardware Asset Management|5.1.0|2026-10-08|
|ServiceNow Otto for Health and Safety|1.5.1|2026-08-07|
|ServiceNow Otto for HR Service Delivery \(HRSD\)|13.4.1|2026-08-07|
|ServiceNow Otto for Impact|7.0.6|2026-10-08|
|ServiceNow Otto for Integrated Risk Management|22.2.1|2026-08-07|
|ServiceNow Otto for Integration Hub|2.3.2|2026-08-07|
|ServiceNow Otto for IT Operations Management \(ITOM\)|2.9.7|2026-10-08|
|ServiceNow Otto for IT Service Management \(ITSM\)|18.1.0|2026-11-05|
|ServiceNow Otto for Knowledge Management|31.13.8|2026-10-08|
|ServiceNow Otto for Legal Service Delivery|1.9.4|2026-08-07|
|ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)|5.0.1|2026-10-08|
|ServiceNow Otto for Operational Sustainability|23.1.2|2026-10-08|
|ServiceNow Otto for Opportunity Management|1.1.8|2026-08-07|
|ServiceNow Otto for Order Management|2.3.2|2026-08-07|
|ServiceNow Otto for OT Service Management|3.1.5|2026-08-07|
|ServiceNow Otto for Platform|13.1.1|2026-10-08|
|ServiceNow Otto for Privacy Management|22.2.6|2026-08-07|
|ServiceNow Otto for Process Mining|4.1.5|2026-09-10|
|ServiceNow Otto for Public Sector Digital Services \(PSDS\)|2.6.1|2026-10-08|
|ServiceNow Otto for Retail Service Management|1.3.3|2026-08-07|
|ServiceNow Otto for RPA Hub|5.1.1|2026-08-07|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|ServiceNow Otto for Sales Automation|1.1.6|2026-08-07|
|ServiceNow Otto for Security Incident Response \(SIR\)|6.6.1|2026-10-08|
|ServiceNow Otto for Service Exchange|1.1.13|2026-11-05|
|ServiceNow Otto for Service Quality|2.3.2|2026-10-08|
|ServiceNow Otto for Setup|6.1.1|2026-11-05|
|ServiceNow Otto for Setup Core|5.1.1|2026-11-05|
|ServiceNow Otto for Smart Assessment Engine|23.1.1|2026-10-08|
|ServiceNow Otto for Software Asset Management \(SAM\)|12.0.0|2026-10-08|
|ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)|10.1.0|2026-08-07|
|ServiceNow Otto for Spoke Generation|1.7.1|2026-08-07|
|ServiceNow Otto for Strategic Portfolio Management|9.8.0|2026-08-07|
|ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)|8.1.0|2026-08-07|
|ServiceNow Otto for Talent|1.9.3|2026-10-08|
|ServiceNow Otto for Telecommunications Service Management|2.4.0|2026-10-08|
|ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)|6.0.17|2026-10-08|
|ServiceNow Otto for Third-Party Risk Management|22.1.0|2026-08-07|
|ServiceNow Otto for Virtual Agent|23.0.8|2026-10-29|
|ServiceNow Otto for Virtual Agent Configurations|16.0.5|2026-08-20|
|ServiceNow Otto for Voice Agents|6.1.2|2026-10-08|
|ServiceNow Otto for Workplace Service Delivery \(WSD\)|1.1.20|2026-08-07|
|ServiceNow Otto for Zero Copy Connector|2.0.6|2026-08-07|
|ServiceNow Otto in Document Management|4.0.11|2026-09-18|
|Standard ticket page summarization|1.3.3|2026-08-07|
|Summarization for Order Management|2.2.2|2026-08-07|
|Task Plan Template AI Agents|2.0.1|2026-09-10|
|Test Generation|5.0.2|2026-03-12|
|Theme Builder AI|1.1.0|2026-05-05|
|UI Generation|28.2.29|2026-10-08|
|Voice input for Now Assist|1.5.0|2026-07-09|
|Zero Touch Service Desk|3.3.3|2026-10-08|

## Suite version 29.7.20261110 - Australia Patch 7

<table><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

AI Agents for Discovery

</td><td>

3.2.2

</td><td>

Fixed

 Security defects in the Certificate Management Renewal AI Agent have been resolved.

</td></tr><tr><td>

AI Agents for Retail Service Management

</td><td>

1.6.0

</td><td>

Fixed

 Internal conversion.

</td></tr><tr><td>

AI Agents for Universal Request

</td><td>

1.1.3

</td><td>

This release contains no functional changes, code modifications, or new features. The version number has been incremented to maintain alignment with the September release schedule. All existing functionality remains unchanged and fully compatible with previous versions. This update is primarily administrative.

</td></tr><tr><td>

AI Authoring for Catalog Builder

</td><td>

8.0.3

</td><td>

What's New

 Generate client scripts with AIDescribe the behavior you want for a catalog item in plain language, and ServiceNow Otto generates the right automation for you - in case of Catalog Client Script - no coding required.

 AI-assisted question containersDescribe how you'd like your catalog item's questions organized - for example, a two-column container with a title - and ServiceNow Otto builds the container, sets its layout, and places the questions for you.

 Enhancements.

 Improved usage insights for AI-assisted catalog generationExpanded analytics now give administrators clearer visibility into how AI authoring is being used across their catalog, including generation outcomes and knowledge-base suggestion activity - supporting better adoption tracking and reporting.

</td></tr><tr><td>

AI Experience Framework Skills

</td><td>

1.4.4

</td><td>

Support for building widgets in the new format. Users can now build widgets compatible with the pro-code developer experience, with support for ACLs and configuration framework.

</td></tr><tr><td>

AI Platform skills

</td><td>

3.2.2

</td><td>

-   Deprecating legacy navigation skill.
-   Removing retrieval-style commands from the navigation workflow and agent.
-   Adding record management agent for mutations to agentic workflows.
-   Widget rendering for premium chat in the navigation workflow.

</td></tr><tr><td>

AI Search RAG

</td><td>

7.0.3

</td><td>

New

 -   Enabled Reranker for Search.
-   Enabled RAG MCP.

</td></tr><tr><td>

AI Specialists for Security Incident Response

</td><td>

1.0.10

</td><td>

Fixed

 Fixed an issue where non-maint users were not able to install the app.

</td></tr><tr><td>

AIS ZTSD Gemma

</td><td>

1.0.6

</td><td>

New

 -   Gemma embedding model integration enables automated indexing of configured data sources. The system now ingests and indexes data sources specified for Gemma embedding, triggering semantic ingestion at regular intervals and tracking indexing status for each source.
-   Admins can now configure Gemma embedding model settings. The Gemma embedding model and its related configurations are now available for setup and management, allowing tailored embedding workflows for supported data sources.

 Changed

 -   The Gemma embedding ingestion trigger interval has been increased from 5 to 15 minutes. The ingestion process now handles missing configuration gracefully and reports completion status reliably.
-   The Gemma embedding model identifier has been updated for consistency, and semantic index queries now use direct configuration lookup for improved accuracy.
-   Ingestion tracking now preserves state and batch persistence, ensuring that already-indexed data sources are not re-ingested and status is maintained across runs.

</td></tr><tr><td>

APO - Foundation

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

APO - Prime

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Catalog Conversational Coverage

</td><td>

6.2.1

</td><td>

Fixed

 Minor enhancements and defect fixes.

</td></tr><tr><td>

Change Management AI Orchestrator

</td><td>

1.0.4

</td><td>

Change Management AI Orchestrator introduces an AI-driven orchestration layer for Change Management that autonomously prepares change requests by coordinating multiple specialized AI agents. The objective of this release is to reduce manual effort, improve preparation quality, and deliver approval-ready changes while keeping governance and approval decisions under customer control.

 This release is available as a Controlled Availability \(CA\) release and is intended for selected customers participating in the CA program.

 New

 Multi-agent orchestration

 Provides orchestration support for the following participating capabilities:

 -   CI Identification: An intelligent CI capability analyzes the change context and recommends relevant CIs, simplifying CI selection.
-   Change Plan Preparation: Generates implementation details, test plans, justification, and backout plans based on the change context.
-   Risk Assessment: Automatically completes the risk assessment survey and triggers applicable risk conditions to determine the risk score.
-   Quality Assessment: Evaluates the quality of the change based on the prepared implementation plan and supporting information.
-   Schedule Recommendation: Identifies scheduling conflicts and guides users toward an appropriate change schedule.
-   Change Summarization: Generates a consolidated summary of the change to provide approvers with the relevant context before approval.

 Overall, the Change Management AI Orchestrator coordinates these capabilities to produce a consolidated, approval-ready change record containing implementation details, readiness information, risk and quality assessments, scheduling recommendations, and an overall change summary.

 The Orchestrator also supports human-in-the-loop governance, pausing when user confirmation is required, such as during CI selection, while maintaining appropriate governance and auditability throughout the process.

</td></tr><tr><td>

Core Business Suite Prime for Health and Safety

</td><td>

3.3.3

</td><td>

Fixed minor defects. Resolved dependency issues for the Brazil release.

</td></tr><tr><td>

Customer Service RMA AI Agents

</td><td>

1.1.4

</td><td>

Fixed

 The internal implementation has been updated.

</td></tr><tr><td>

Cyber Physical Systems Control Tower Advanced

</td><td>

1.0.2

</td><td>

Changed

 The application name was changed from Industrial Control Tower to Cyber Physical Systems Control Tower.

</td></tr><tr><td>

Cyber Physical Systems Control Tower Foundation

</td><td>

1.0.2

</td><td>

Changed

 The application name was changed from Industrial Control Tower to Cyber Physical Systems Control Tower.

</td></tr><tr><td>

Cyber Physical Systems Control Tower Prime

</td><td>

1.0.2

</td><td>

Changed

 The application name was changed from Industrial Control Tower to Cyber Physical Systems Control Tower.

</td></tr><tr><td>

Cyber Physical Systems Operations Advanced

</td><td>

1.0.5

</td><td>

Changed

 The application name was changed from Industrial Operations Suite to Cyber Physical Systems Operations.

</td></tr><tr><td>

Cyber Physical Systems Operations Foundation

</td><td>

1.0.5

</td><td>

Changed

 The application name was changed from Industrial Operations Suite to Cyber Physical Systems Operations.

</td></tr><tr><td>

Cyber Physical Systems Operations Prime

</td><td>

1.0.5

</td><td>

Changed

 The application name was changed from Industrial Operations Suite to Cyber Physical Systems Operations.

</td></tr><tr><td>

Cyber Physical Systems Security Advanced

</td><td>

1.0.5

</td><td>

Changed

 The application title was changed from Industrial Cyber Security Suite to Cyber Physical Systems Security.

</td></tr><tr><td>

Cyber Physical Systems Security Foundation

</td><td>

1.0.5

</td><td>

Changed

 The application title was changed from Industrial Cyber Security Suite to Cyber Physical Systems Security.

</td></tr><tr><td>

Cyber Physical Systems Security Prime

</td><td>

1.0.7

</td><td>

Changed

 The application title was changed from Industrial Cyber Security Suite to Cyber Physical Systems Security.

</td></tr><tr><td>

Dashboard and visualization export

</td><td>

1.4.1

</td><td>

Fixed

 Ensure the Dashboard and Data visualization export skill is available from the AI Admin Hub for activation and deactivation.

</td></tr><tr><td>

DCNAM - Advanced

</td><td>

2.3.0

</td><td>

Recertification for Brazil.

</td></tr><tr><td>

Enterprise Asset Management Advanced

</td><td>

2.0.0

</td><td>

New

 -   Added support for ServiceNow Otto for Enterprise Asset Management.
-   Added support for AI-powered asset request and repair experiences.
-   Added support for AI-powered asset data loading experiences.

 Changed

 Fixed

</td></tr><tr><td>

Enterprise Asset Management for DCNAM Advanced

</td><td>

2.0.0

</td><td>

New

 -   Added support for ServiceNow Otto for Enterprise Asset Management.
-   Added support for AI-powered enterprise asset request experiences.
-   Added support for AI-powered troubleshooting and repair assistance experiences.

 Changed

 Fixed

</td></tr><tr><td>

Enterprise Asset Management for Healthcare Advanced

</td><td>

2.0.1

</td><td>

New

 -   Added support for ServiceNow Otto for Enterprise Asset Management.
-   Added support for AI-powered enterprise asset request experiences.
-   Added support for AI-powered troubleshooting and repair assistance experiences.

</td></tr><tr><td>

Finance and Procurement - Foundation

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Finance and Procurement - Prime

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Flow Designer GenAI

</td><td>

30.1.4

</td><td>

Fixed

 Fixed an issue in MCP for Flow where a property parsing error caused compatibility checks to incorrectly reject non-string data types.

</td></tr><tr><td>

Flow troubleshooting agent

</td><td>

1.0.12

</td><td>

New

 -   Debug production errors - Surface and diagnose production flow failures that are typically hard to discover and reproduce.
-   Troubleshoot trigger issues in context - Launch the troubleshooting agent directly from the record to investigate trigger-related problems where they occur.
-   Resolve approval errors - Pinpoint what went wrong in approval flows and how to fix it.
-   Answer general flow questions - Ask the agent any flow-related query and get clear, conversational answers.
-   Root cause in minutes - Receive a plain-language summary and root cause analysis in minutes, not hours.

</td></tr><tr><td>

FSM Scheduling AI Agent Collection

</td><td>

2.0.4

</td><td>

What's New

 All new AI agent interaction experience powered by ServiceNow Otto.

 -   Update shifts after they're scheduled - change times, swap technicians, and adjust shift assignments.
-   Add and manage technician breaks conversationally, including single occurrences of a recurring break.
-   Interactive shift summary card directly in chat.
-   Managers/Schedulers can now create shifts directly from Agent Mobile.

</td></tr><tr><td>

HCLS - Advanced

</td><td>

3.2.0

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

HCLS - Foundation

</td><td>

3.1.0

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

HCLS - Prime

</td><td>

3.1.0

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

Knowledge Graph Affinity Signals

</td><td>

1.0.1

</td><td>

Affinity Signals is a new personalization engine that automatically learns what matters to each user and personalizes search result ranking in AI Search. Search results adapt to your role, team, and activity patterns.

</td></tr><tr><td>

Manage Invoice Operations

</td><td>

1.3.0

</td><td>

Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

</td></tr><tr><td>

Manage Order Operations

</td><td>

2.2.0

</td><td>

Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

</td></tr><tr><td>

Metadata Search

</td><td>

1.2.1

</td><td>

Metadata search results now display consistently and accurately. Issues with incomplete or incorrect metadata listings have been resolved.

</td></tr><tr><td>

Microsoft Azure OEM Translator Service Spoke

</td><td>

4.0.2

</td><td>

Fixed

 As part of this patch release, we fixed an issue pertinent to batch translation.

</td></tr><tr><td>

Notifications Email Agents

</td><td>

3.0.2

</td><td>

New

 -   Omnichannel Intent Detection platform is extended: A global Intent Library, intent detection skill, resolution skill, and integration with Agent Advisor are delivered, supporting multi-channel interactions and automatic intent discovery.
-   Intent Tracking schema and APIs are introduced: Intent tracking supports indexed storage, purge policy, ACLs, and access APIs.
-   Intent Detection Skill and Resolution Detection Skill are available: The system detects intents and evaluates resolution outcomes for interactions, supporting load testing and multi-intent processing.
-   Triggering of intent detection and resolution skills on interaction closure is automated: When an interaction transitions to Closed Complete or Closed Abandoned, skills execute reliably and idempotently for both voice and chat.
-   Transformation and deduplication skills for automation opportunities: Automation clusters are transformed into candidate intents and checked for duplication against the library.
-   Custom notification creation and management is now available for provider notifications: Users can create, edit, and delete provider notification subscriptions, including specifying delivery channels, conditions, schedules, and durations. Provider subscriptions are surfaced in the Custom notifications tab, with v2 channels supported in filters and per-channel toggling.
-   Custom notification request workflow is introduced: Users can submit custom notification requests, which are reviewed by notification admins. Approved requests activate the notification; rejected requests delete it. Operational notifications inform admins and requestors of lifecycle events.

</td></tr><tr><td>

Operational Sustainability Management Advanced

</td><td>

23.0.1

</td><td>

Changed

 Updated the dependency versions to take advantage of latest updates from the Operational Sustainability Management application. Refer to the dependency app store release notes for details.

</td></tr><tr><td>

Operational Sustainability Management Prime

</td><td>

23.0.3

</td><td>

New

 Operational Sustainability Management Prime includes all Operational Sustainability Management advanced capabilities and makes the ServiceNow platform Prime capabilities available for consumption.

</td></tr><tr><td>

OT Asset Management Advanced

</td><td>

2.0.1

</td><td>

New

 -   ServiceNow Otto for Enterprise Asset Management enables AI-powered asset request submission.
-   Technicians can access AI-powered troubleshooting and repair guidance within their workflows.
-   Natural language input streamlines asset and request workflows.

</td></tr><tr><td>

PA AI Tools

</td><td>

1.0.4

</td><td>

New

 -   Added data visualization tool for better analytics experience in Otto chat.
-   Ability to view source \(table, filter, etc.\) behind the data in response.
-   Ability to drill down to view lists/records.

</td></tr><tr><td>

POM - Prime

</td><td>

1.3.1

</td><td>

New: Automated purchase order confirmation creation from emails: Reduce manual tracking of supplier emails by automatically converting emails with purchase order details into confirmations.

</td></tr><tr><td>

Quote AI agent

</td><td>

3.0.8

</td><td>

The quote agent now recognises more everyday phrasings for creating, updating and discounting quotes, and tells you clearly what to do when a quote PDF cannot be generated because no document template is attached. Quote agent roles and access permissions are now included in the installed package.

</td></tr><tr><td>

RAG for code generation

</td><td>

1.1.14

</td><td>

Fixed

 -   Log spam removed.
-   Virtual tables are no longer indexed, preventing unnecessary data processing.

</td></tr><tr><td>

Sales Development AI Agents

</td><td>

1.0.12

</td><td>

Product version upgraded to support AP6 and BP0 in line with all SOM ai apps.

</td></tr><tr><td>

Security Incident Response - Advanced

</td><td>

1.0.10

</td><td>

Changed

 Certified with Brazil.

</td></tr><tr><td>

Security Incident Response - Foundation

</td><td>

1.0.10

</td><td>

Changed

 Certified with Brazil.

</td></tr><tr><td>

Security Incident Response - Prime

</td><td>

1.0.10

</td><td>

Changed

 Certified with Brazil.

</td></tr><tr><td>

ServiceNow Otto for Accounts Payable Operations \(APO\)

</td><td>

9.0.0

</td><td>

1. Case-to-Knowledge Article Generation

 -   Generate a knowledge article from a single resolved/closed case, with Otto AI drafting content for your review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 2. AI Data Explorer - Multi-Table Support

 AI Data Explorer now correlates data across APO, SPO, and SLM tables \(invoice, supplier, approval, PO, receipt\) to answer natural-language queries with a single unified result.

 3. ZTSD Enhancements

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated number.
-   Suppliers and employees can view and accept/reject the proposed resolution directly from the case ticketing page via the employee slate or supplier portal.
-   Other minor improvements.

</td></tr><tr><td>

ServiceNow Otto for Care Team Operations

</td><td>

2.1.1

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

ServiceNow Otto for Code

</td><td>

28.5.32

</td><td>

Fixed

 General fixes and enhancements.

</td></tr><tr><td>

ServiceNow Otto for CPQ

</td><td>

1.1.8

</td><td>

Bundles the latest Quote AI agent and CPQ Config Agent A2A.

</td></tr><tr><td>

ServiceNow Otto for Document Voice

</td><td>

2.0.11

</td><td>

Fixed

 Domain separation issue when configuring, the configuration process now maintains proper separation between domains.

</td></tr><tr><td>

ServiceNow Otto for Enterprise Asset Management

</td><td>

2.0.1

</td><td>

New

 -   Added an agentic workflow to help manage enterprise asset requests.
-   Added an agentic workflow to help repair depot assets by providing guided repair assistance.
-   Added AI-powered enterprise asset management experiences integrated with Enterprise Asset Management workflows.

 Changed

 Fixed

</td></tr><tr><td>

ServiceNow Otto for Error Framework

</td><td>

1.2.0

</td><td>

Changed

 AI Insights now uses cache instead of refreshing every time.

</td></tr><tr><td>

ServiceNow Otto for Finance and Procurement

</td><td>

8.0.0

</td><td>

New

 Case-to-Knowledge Article Generation

 -   Generate a knowledge article from a single resolved or closed case, with Otto AI drafting content for review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 AI Data Explorer - Multi-Table Support

 AI Data Explorer can now correlate data across APO, SPO, and SLM tables \(including invoices, suppliers, approvals, purchase orders, and receipts\) to answer natural-language queries with a unified result.

 Changed

 ZTSD Enhancements

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated invoice number.
-   Suppliers and employees can now view and accept or reject proposed resolutions directly from the case ticketing page through the employee slate or supplier portal.
-   Other minor usability and experience improvements.

</td></tr><tr><td>

ServiceNow Otto for HRSD - Galileo Inside

</td><td>

2.3.7

</td><td>

Updated app name to ServiceNow Otto for HRSD - Galileo Inside.

</td></tr><tr><td>

ServiceNow Otto for Legal Service Delivery

</td><td>

1.9.7

</td><td>

Fixed

 -   Fixed plugin names and icons for ServiceNow Otto for Legal Service Delivery in AI Admin Hub.
-   Fixed the assist count consumption issue for the Legal risk evaluator skill.

</td></tr><tr><td>

ServiceNow Otto for Process Mining

</td><td>

4.1.5

</td><td>

New

 -   Move all ServiceNow Otto for Process Mining skills from Now Assist \(ServiceNow Otto\) for Creator to Now Assist \(ServiceNow Otto\) for Platform.
-   Added two ServiceNow Otto for Process Mining skills for filling in the process configuration and helping with the state field mapping.
-   Allow Skill ACL customization.

 Changed

 Update defaults to the latest models for 3P providers for Worknotes and Highlights.

 Fixed

 Several fixes on 3p models, ACL customization, and task completions.

</td></tr><tr><td>

ServiceNow Otto for Purchase Order Management \(POM\)

</td><td>

1.4.1

</td><td>

New: Automated purchase order confirmation creation from emails: Reduce manual tracking of supplier emails by automatically converting emails with purchase order details into confirmations.

</td></tr><tr><td>

ServiceNow Otto for Retail Service Management

</td><td>

1.6.0

</td><td>

Fixed

 Internal conversion.

</td></tr><tr><td>

ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)

</td><td>

11.0.0

</td><td>

New

 Case-to-Knowledge Article Generation

 -   Generate a knowledge article from a single resolved or closed case, with Otto AI drafting content for review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 AI Data Explorer - Multi-Table Support

 AI Data Explorer can now correlate data across APO, SPO, and SLM tables \(including invoices, suppliers, approvals, purchase orders, and receipts\) to answer natural-language queries with a unified result.

 Introducing Action Fabric for Sourcing and Procurement Operations - requester-specific tools delivered via the SPO MCP Server and Tools

 -   Conversational Intake: Requesters can ask how-to and knowledge article questions and get routed to a pre-filled purchase requisition or sourcing request form based on their need.
-   Status Visibility: Requesters can search for and view the status of any sourcing request, purchase requisition, purchase order, or procurement case they've submitted, including getting details about related tasks.
-   Task Completion: Requesters can complete approval, sourcing, and receipt/acknowledgement tasks directly in conversation, including adding comments and stakeholders to watchlists, without navigating away. Some tasks \(e.g., signing a document or watching a video\) still require completion outside the conversation - customers can configure which task types route to this off-ramp experience.

 Changed

 ZTSD Enhancements

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated invoice number.
-   Suppliers and employees can now view and accept or reject proposed resolutions directly from the case ticketing page through the employee slate or supplier portal.
-   Other minor usability and experience improvements.

</td></tr><tr><td>

ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)

</td><td>

9.0.1

</td><td>

New

 1. Case-to-Knowledge article generation.

 -   Generate a knowledge article from a single resolved/closed case, with Otto AI drafting content for your review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 2. AI Data Explorer - multi-table support.

 AI Data Explorer now correlates data across APO, SPO, and SLO tables \(invoice, supplier, approval, PO, receipt\) to answer natural-language queries with a single unified result.

 3. ZTSD enhancements.

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated number.
-   Suppliers and employees can view and accept/reject the proposed resolution directly from the case ticketing page via the employee slate or supplier portal.
-   Other minor improvements.

</td></tr><tr><td>

ServiceNow Otto for Threat Intelligence Security Center

</td><td>

2.6.1

</td><td>

New

 AI-Powered Intelligence Processing imports threat advisories from PDF and image files and extracts structured indicators of compromise \(IOCs\), threat actors, malware, and campaigns. A review pane displays confidence scores and extraction reasoning, and an audit record is generated for every import.

</td></tr><tr><td>

ServiceNow Otto for Unified Security Exposure Management

</td><td>

6.0.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

SLO - Foundation

</td><td>

2.0.2

</td><td>

Changed

 The application captures dependencies. The plugin dependencies were updated in this release.

</td></tr><tr><td>

SLO - Prime

</td><td>

2.0.0

</td><td>

Changed

 The application captures dependencies, The plugin dependencies were updated in this release.

</td></tr><tr><td>

SPO - Foundation

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

SPO - Prime

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Strategic Portfolio Management - Advanced

</td><td>

1.3.0

</td><td>

New

 Added AI Native SKU support for SPM Advanced, enabling access to advanced Strategic Portfolio Management features powered by AI capabilities.

</td></tr><tr><td>

Strategic Portfolio Management - Prime

</td><td>

1.2.0

</td><td>

New

 Added AI Native SKU support for SPM Prime, enabling access to advanced AI-driven features, workflows, and automation capabilities.

</td></tr><tr><td>

Summarization for Order Management

</td><td>

2.2.4

</td><td>

Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

</td></tr><tr><td>

Task Plan Template AI Agents

</td><td>

2.0.1

</td><td>

New

 -   AI-powered template creation from your documents and diagrams: Upload your process documents or diagrams, and our AI agent reads through them, finds the tasks and dependencies. Template AI agent converts the identified tasks into template and template items and creates a draft template for you to review and edit.
-   Duplicate template detection: When you create a new task plan template, the system shows you similar existing templates that already exist in your system. Review them, select one before proceeding.
-   ServiceNow Otto panel discoverability and UI action for template creation: The template creation workflow is accessible from ServiceNow Otto panel and from the task plan template list itself. Start creating templates from wherever you are in the system.

</td></tr><tr><td>

Threat Intelligence Security Center - Advanced

</td><td>

3.3.1

</td><td>

New

 AI-Powered Intelligence Processing imports threat advisories from PDF and image files and extracts structured indicators of compromise \(IOCs\), threat actors, malware, and campaigns. A review pane displays confidence scores and extraction reasoning, and an audit record is generated for every import.

</td></tr><tr><td>

TNI - Advanced

</td><td>

2.3.0

</td><td>

Recertification for Brazil.

</td></tr><tr><td>

TNI and DCNAM AI Content Collection

</td><td>

2.3.0

</td><td>

Recertification for Brazil.

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Advanced

</td><td>

2.3.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Foundation

</td><td>

2.3.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Prime

</td><td>

2.3.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr></tbody>
</table>|App name|Version number|Last updated|
|--------|--------------|------------|
|@servicenow/sn-ai-engagement-experience|3.7.2|2026-10-08|
|Agentic Contact Center for Banking|1.4.5|2026-09-04|
|Agentic Contact Center for Insurance|1.3.3|2026-09-04|
|AI Admin Center|6.1.6|2026-10-08|
|AI Admin Hub|10.4.6|2026-10-29|
|AI Agent Advisor|1.5.0|2026-10-08|
|AI agents and skills for Quote Management|3.0.1|2026-07-09|
|AI Agents for ACC|1.0.3|2026-04-09|
|AI Agents for AIOps|1.13.3|2026-10-08|
|AI Agents for Core Business Suite|3.3.2|2026-08-07|
|AI Agents for CSM - Complaint Case|1.5.1|2026-08-07|
|AI Agents for Customer Success Management|2.7.22|2026-10-08|
|AI Agents for Discovery|3.2.2|2026-09-10|
|AI Agents for Domain Separation|1.0.5|2026-04-09|
|AI Agents for Employee Experience|2.3.4|2026-08-07|
|AI Agents for Enterprise|1.1.1|2026-11-05|
|AI Agents for Health and Safety|1.4.3|2026-10-08|
|AI Agents for Health Log Analytics|2.7.2|2026-10-08|
|AI Agents for HR Service Delivery|7.4.3|2026-10-08|
|AI Agents for ITAM|5.1.0|2026-10-08|
|AI Agents for Meetings|1.0.11|2026-10-08|
|AI Agents for Retail Service Management|1.6.0|2026-09-10|
|AI Agents for Service Exchange Provider|1.1.13|2026-11-05|
|AI agents for SLO|2.3.1|2026-10-08|
|AI agents for Synthetic Monitoring|1.4.4|2026-07-09|
|AI Agents for Talent|6.1.0|2026-10-08|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|AI Agents for Universal Request|1.1.3|2026-09-10|
|AI Agents for Workplace Service Delivery|3.3.12|2026-10-08|
|AI Analytics|5.4.3|2026-10-08|
|AI Authoring for Catalog Builder|8.0.3|2026-09-10|
|AI Control Tower for Enterprise AI Foundation|1.9.5|2026-10-08|
|AI Control Tower for ServiceNow Otto|7.1.1|2026-10-08|
|AI Dashboard Insights|1.3.4|2026-08-07|
|AI Data Explorer|5.2.14|2026-11-05|
|AI Data Kit|9.1.3|2026-10-08|
|AI Desktop Actions|7.0.0|2026-10-08|
|AI Enhanced Recommended Actions|1.0.5|2026-08-07|
|AI Experience Framework Skills|1.4.4|2026-09-10|
|AI features for Deal Registration|1.0.3|2026-10-08|
|AI for document designer|23.1.2|2026-10-08|
|AI Help Framework|2.0.5|2026-10-08|
|AI Native Experience for AI Control Tower - ServicenowAI|4.0.4|2026-10-08|
|AI Platform skills|3.2.2|2026-09-10|
|AI Search RAG|7.0.3|2026-09-10|
|AI Skill Kit|10.1.2|2026-10-08|
|AI slot-filling for catalog items|1.4.5|2026-08-07|
|AI Specialists for HR Service Delivery|1.1.1|2026-11-05|
|AI Specialists for Security Incident Response|1.0.10|2026-09-10|
|AI Troubleshooting|4.1.4|2026-08-07|
|AI Websearch|4.1.2|2026-10-08|
|AIOps Agentic Workforce|2.2.8|2026-10-08|
|AIS ZTSD Gemma|1.0.6|2026-09-10|
|Alert Assist|3.13.4|2026-10-08|
|Amazon Bedrock Spoke|1.6.0|2026-10-08|
|Analytics Generation|4.1.21|2026-10-08|
|APO - Foundation|2.0.0|2026-09-10|
|APO - Prime|2.0.0|2026-09-10|
|App Engine - Prime|30.2.4|2026-10-08|
|App Generation|28.3.12|2026-07-09|
|App Life Cycle AI Agents|29.5.2|2026-08-07|
|App Summary|29.4.0|2026-07-09|
|Asset Audit Response AI Advanced|1.0.0|2026-04-09|
|Assist Order Management AI Agent|2.1.7|2026-11-05|
|ATF troubleshooting agent|1.0.6|2026-03-12|
|Autonomous Engineer|30.1.0|2026-10-08|
|Autonomous workforce for Strategic Portfolio Management|1.0.1|2026-10-08|
|Build Agent Premium|1.7.0|2026-10-08|
|Business Continuity Management Advanced|2.1.2|2026-10-08|
|Business Continuity Management Foundation|2.1.3|2026-10-08|
|Business Continuity Management Prime|1.0.3|2026-10-08|
|Care Team Operations AI agent collection|2.2.0|2026-10-08|
|Catalog Conversational Coverage|6.2.1|2026-09-10|
|Change Management AI Orchestrator|1.0.4|2026-09-10|
|Chat Recommendation|1.10.0|2026-10-08|
|Chat Summarization for Virtual Agent|1.12.9|2026-10-08|
|Cloud Cost Management Advanced|1.1.0|2026-10-08|
|CMDB MCP Server|2.1.0|2026-11-05|
|Collaborative Work Management - Advanced|2.2.2|2026-10-08|
|Common AI Framework|2.1.1|2026-10-08|
|Configure, Price an Quote for Technology Provider - Advanced|1.0.2|2026-04-09|
|Configure, Price an Quote for Technology Provider - Foundation|1.0.2|2026-04-09|
|Configure, Price an Quote for Telecommunications - Advanced|1.0.2|2026-04-09|
|Configure, Price an Quote for Telecommunications - Foundation|1.0.1|2026-04-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Advanced|1.0.1|2026-04-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Foundation|1.0.2|2026-04-09|
|Content Understanding|7.2.0|2026-10-08|
|Contract Management Pro - Prime|1.0.23|2026-10-08|
|Conversation Evaluator|3.2.2|2026-10-08|
|Conversation Improvement themes|1.0.8|2026-05-05|
|Conversation Insights|3.2.0|2026-10-08|
|Conversational Catalog Requests|8.1.2|2026-10-08|
|Conversational Help|2.0.3|2026-03-12|
|Conversational Studio|13.0.4|2026-10-08|
|Conversational subflows and actions|30.0.4|2026-08-07|
|Core Business Suite|3.3.2|2026-08-07|
|Core Business Suite Advanced|3.3.2|2026-08-07|
|Core Business Suite Advanced for Finance|3.3.2|2026-08-07|
|Core Business Suite Advanced for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Advanced for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Advanced for Legal|3.3.2|2026-08-07|
|Core Business Suite Advanced for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Advanced for Workplace Services|3.3.5|2026-11-05|
|Core Business Suite for Finance|3.3.2|2026-08-07|
|Core Business Suite for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite for Human Resources|3.3.2|2026-08-07|
|Core Business Suite for Legal|3.3.2|2026-08-07|
|Core Business Suite For Source To Pay|3.3.2|2026-08-07|
|Core Business Suite For Workplace Service Delivery|3.3.3|2026-08-07|
|Core Business Suite Foundation|3.3.2|2026-08-07|
|Core Business Suite Foundation for Finance|3.3.2|2026-08-07|
|Core Business Suite Foundation for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Foundation for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Foundation for Legal|3.3.2|2026-08-07|
|Core Business Suite Foundation for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Foundation for Workplace Services|3.3.3|2026-08-07|
|Core Business Suite Prime|3.3.2|2026-08-07|
|Core Business Suite Prime for Finance|3.3.2|2026-08-07|
|Core Business Suite Prime for Health and Safety|3.3.3|2026-09-10|
|Core Business Suite Prime for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Prime for Legal|3.3.2|2026-08-07|
|Core Business Suite Prime for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Prime for Workplace Services|3.3.5|2026-11-05|
|CPQ - Advanced|1.0.1|2026-04-09|
|CPQ - Foundation|1.0.1|2026-04-09|
|CPQ for Manufacturing Advanced|4.0.0|2026-10-08|
|CPQ for Manufacturing Foundation|4.0.0|2026-10-08|
|Cryptographic Asset Compliance|1.1.1|2026-10-08|
|CSM - Advanced|2.1.2|2026-08-07|
|CSM - Foundation|2.1.2|2026-08-07|
|CSM - Prime|2.1.2|2026-08-07|
|CSM MCP Server|1.4.6|2026-10-08|
|CTO Voice AI Agents|2.2.0|2026-10-08|
|Custom App Record Summarization|30.2.3|2026-10-08|
|Customer Service Management AI agent collection|8.0.4|2026-10-08|
|Customer Service RMA AI Agents|1.1.4|2026-09-10|
|Cyber Physical Systems Control Tower Advanced|1.0.2|2026-09-10|
|Cyber Physical Systems Control Tower Foundation|1.0.2|2026-09-10|
|Cyber Physical Systems Control Tower Prime|1.0.2|2026-09-10|
|Cyber Physical Systems Operations Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Prime|1.0.5|2026-09-10|
|Cyber Physical Systems Security Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Security Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Security Prime|1.0.7|2026-09-10|
|Dashboard and visualization export|1.4.1|2026-09-10|
|DCNAM - Advanced|2.3.0|2026-09-10|
|DocIntel Vision AI Agent|2.0.1|2026-06-16|
|Document Intelligence for Contract Management Content Pack|1.5.0|2026-07-09|
|Dynamic Guidance|28.6.2|2026-10-08|
|EA MCP Server|2.0.2|2026-10-08|
|Employee Slate \(built for Now Assist\)|1.6.2|2026-11-05|
|Enhanced Features for IRM Enterprise|23.1.0|2026-10-08|
|Enhanced Features for IRM Professional|23.1.0|2026-10-08|
|Enterprise Architecture - Advanced|1.0.1|2026-06-16|
|Enterprise Architecture - Prime|1.0.1|2026-06-16|
|Enterprise Asset Management Advanced|2.0.0|2026-09-10|
|Enterprise Asset Management for DCNAM Advanced|2.0.0|2026-09-10|
|Enterprise Asset Management for Healthcare Advanced|2.0.1|2026-09-10|
|Enterprise Data Transform|1.0.3|2026-11-05|
|External content connectors - ServiceNow Otto agent|1.2.0|2026-08-07|
|Field Service Management AI agent collection|4.2.1|2026-11-05|
|Finance and Procurement - Foundation|2.0.0|2026-09-10|
|Finance and Procurement - Prime|2.0.0|2026-09-10|
|Financial Services Operations AI agent collection|4.3.1|2026-08-07|
|Flow Designer GenAI|30.1.4|2026-09-10|
|Flow Execution Analysis|29.2.8|2026-06-16|
|Flow Generation|29.4.4|2026-08-07|
|Flow Summarization|29.4.4|2026-08-07|
|Flow troubleshooting agent|1.0.12|2026-09-10|
|Form data collector|2.3.1|2026-08-07|
|FSM - Advanced|2.2.1|2026-11-05|
|FSM - Foundation|2.2.1|2026-11-05|
|FSM Scheduling AI Agent Collection|2.0.4|2026-09-10|
|FSO - Advanced|1.0.0|2026-04-09|
|FSO - Foundation|1.0.0|2026-04-09|
|FSO - Prime|1.0.0|2026-04-09|
|Generative AI Controller|15.1.2|2026-10-08|
|Google Gemini Spoke|1.6.2|2026-08-07|
|GRC Common GenAI|23.1.3|2026-10-08|
|GRC Shared GenAI|23.1.1|2026-10-08|
|Group-Action Framework|8.1.0|2026-10-08|
|Hardware Asset Management - Advanced|1.0.16|2026-10-08|
|Hardware Asset Management - Prime|1.0.16|2026-10-08|
|HCLS - Advanced|3.2.0|2026-09-10|
|HCLS - Foundation|3.1.0|2026-09-10|
|HCLS - Prime|3.1.0|2026-09-10|
|Health and Safety - Advanced|1.0.9|2026-10-08|
|Health and Safety - Foundation|1.0.9|2026-10-08|
|Health and Safety - Prime|1.0.9|2026-10-08|
|HR Voice AI Agents|2.4.1|2026-10-08|
|HRSD - Advanced|2.3.1|2026-10-08|
|HRSD - Foundation|2.3.1|2026-10-08|
|HRSD - Prime|2.3.1|2026-10-08|
|IBM watsonx Spoke|1.0.4|2025-01-30|
|ICW - Foundation|1.0.3|2026-05-05|
|Insights Clustering Utils|3.5.0|2026-10-08|
|Integrated Risk Management Advanced|23.1.1|2026-10-08|
|Integrated Risk Management Foundation|23.1.1|2026-10-08|
|Integrated Risk Management Prime|23.1.1|2026-10-08|
|Intelligent Approvals|3.2.2|2026-11-05|
|IRM Compliance GenAI|23.1.0|2026-10-08|
|IRM Risk GenAI|23.1.1|2026-10-08|
|IT Service Management|3.4.0|2026-10-08|
|IT Service Management Advanced|3.4.0|2026-10-08|
|IT Service Management AI agent collection|12.1.0|2026-11-05|
|IT Service Management AI voice agent collection|1.4.0|2026-06-16|
|ITOM - Advanced|1.1.7|2026-10-08|
|ITOM - Prime|1.2.5|2026-10-08|
|ITOM AI Agents For Service Mapping|1.4.3|2026-10-08|
|ITSM - Advanced|2.4.3|2026-11-05|
|ITSM - Foundation|2.4.3|2026-11-05|
|ITSM - Prime|2.4.3|2026-11-05|
|ITSM Autonomous Workforce|1.3.1|2026-11-05|
|ITSM L1 AI Specialist|1.3.1|2026-11-05|
|ITSM MCP Server|3.3.4|2026-11-05|
|Keyboard Shortcuts AI Skills|1.0.4|2026-08-07|
|Knowledge Center|31.33.7|2026-10-08|
|Knowledge Graph|8.4.1|2026-10-08|
|Knowledge Graph Affinity Signals|1.0.1|2026-09-10|
|LEAP|4.4.0|2026-10-08|
|Legal Service Delivery - Prime|1.0.18|2026-10-08|
|List AI Experience|3.1.6|2026-10-08|
|Manage Invoice Operations|1.3.0|2026-09-10|
|Manage Order Operations|2.2.0|2026-09-10|
|Manufacturing Commercial Operations Advanced|4.0.0|2026-10-08|
|Manufacturing Commercial Operations AI agents collection|5.1.0|2026-10-08|
|Manufacturing Commercial Operations Foundation|4.0.0|2026-10-08|
|Manufacturing Commercial Operations Prime|4.0.0|2026-10-08|
|MCP for Strategic Portfolio Management|1.5.0|2026-10-08|
|Metadata Search|1.2.1|2026-09-10|
|Microsoft Azure AI Speech Spoke|1.0.1|2025-06-05|
|Microsoft Azure AI Spoke|1.0.3|2025-01-30|
|Microsoft Azure OEM Translator Service Spoke|4.0.2|2025-07-10|
|Microsoft Azure OpenAI Generative AI Spoke|3.13.0|2026-10-08|
|MID Guardian|1.0.4|2025-12-11|
|Mobile Builder AI|27.6.0|2026-07-09|
|Model Context Protocol Client|2.4.5|2026-10-08|
|Model Context Protocol Server|1.9.1|2026-10-08|
|Notifications Email Agents|3.0.2|2026-09-10|
|Now Assist for Platform for Requestor|3.1.0|2026-05-05|
|Now Assist for Playbook|28.0.1|2025-12-11|
|Now Assist for Prompt Assistance|6.1.5|2026-10-08|
|observ-ai-agents-app|6.4.1|2026-10-08|
|OpenAI Generative AI Spoke|3.4.0|2025-07-31|
|Operational Sustainability Management Advanced|23.0.1|2026-09-10|
|Operational Sustainability Management Prime|23.0.3|2026-09-10|
|OT Asset Management Advanced|2.0.1|2026-09-10|
|OT Manager Foundation|3.3.3|2026-06-16|
|OTSM Advanced|1.0.1|2026-04-09|
|OTSM Foundation|1.0.1|2026-04-09|
|OTSM Prime|1.0.1|2026-04-09|
|PA AI Tools|1.0.4|2026-09-10|
|Platform AI Agents and Skills|14.1.5|2026-10-08|
|POM - Foundation|1.1.2|2026-06-16|
|POM - Prime|1.3.1|2026-09-10|
|Privacy Management Advanced|23.1.0|2026-10-08|
|Privacy Management Prime|23.1.0|2026-10-08|
|prompt-management|3.0.2|2026-10-08|
|PSDS - Advanced|1.0.1|2026-04-09|
|PSDS - Foundation|1.0.1|2026-04-09|
|PSDS - Prime|1.0.1|2026-04-09|
|Public Sector Digital Services AI Agent Collection|2.1.1|2026-10-08|
|Query Generation|7.0.1|2026-10-08|
|Query Orchestrator|1.4.0|2026-10-08|
|Quote AI agent|3.0.8|2026-09-10|
|RAG for code generation|1.1.14|2026-09-10|
|Recommendation template|22.5.1|2026-08-07|
|Recommended Actions for Security Operations|2.3.7|2026-10-08|
|Retail MCP Server|1.0.1|2026-10-08|
|RSM - Advanced|1.1.1|2026-08-07|
|RSM - Foundation|1.1.1|2026-08-07|
|RSM - Prime|1.1.1|2026-08-07|
|Sales and Order Management for Technology Provider - Advanced|1.0.10|2026-10-08|
|Sales and Order Management for Technology Provider - Prime|1.0.9|2026-10-08|
|Sales and Order Management for Telecommunications - Advanced|3.0.4|2026-10-08|
|Sales and Order Management for Telecommunications - Prime|3.0.2|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Advanced|1.0.10|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Prime|1.0.12|2026-10-08|
|Sales Development AI Agents|1.0.12|2026-09-10|
|Screen Summarization|1.2.6|2026-08-07|
|Security Incident Response - Advanced|1.0.10|2026-09-10|
|Security Incident Response - Foundation|1.0.10|2026-09-10|
|Security Incident Response - Prime|1.0.10|2026-09-10|
|Service Catalog AI Core|1.1.3|2026-10-08|
|Service Exchange - Advanced|1.1.14|2026-11-05|
|Service Exchange - Foundation|1.1.14|2026-11-05|
|Service Exchange - Prime|1.1.14|2026-11-05|
|ServiceNow AI Lens|8.2.1|2026-11-05|
|ServiceNow Arc|1.1.2|2026-11-05|
|ServiceNow Otto Agents for requestor|3.7.9|2026-10-08|
|ServiceNow Otto AI Agents|9.1.7|2026-10-22|
|ServiceNow Otto AI web agent|34.0.3|2026-10-08|
|ServiceNow Otto context menu|3.10.4|2026-10-08|
|ServiceNow Otto Conversational Data Collection|10.2.41|2026-11-05|
|ServiceNow Otto for Accounts Payable Operations \(APO\)|9.0.0|2026-09-10|
|ServiceNow Otto for Advanced Approval Management|1.3.0|2026-10-08|
|ServiceNow Otto for AI Control Tower|25.0.3|2026-10-08|
|ServiceNow Otto for AI Search|18.1.2|2026-10-08|
|ServiceNow Otto for AIRC|23.1.1|2026-10-08|
|ServiceNow Otto for App Engine|30.2.1|2026-10-08|
|ServiceNow Otto for Automation Center|1.3.0|2026-08-07|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|ServiceNow Otto for Cloud Cost Management|1.1.0|2026-10-08|
|ServiceNow Otto for Code|28.5.32|2026-09-10|
|ServiceNow Otto for Collaborative Work Management \(CWM\)|7.1.0|2026-10-08|
|ServiceNow Otto for Configuration Management Database \(CMDB\)|4.5.1|2026-10-08|
|ServiceNow Otto for Contract Analysis|1.1.0|2026-10-08|
|ServiceNow Otto for Contract Management Pro|2.6.1|2026-10-08|
|ServiceNow Otto for Conversational Spokes|1.1.2|2026-08-07|
|ServiceNow Otto for Core Business Suite|3.3.2|2026-08-07|
|ServiceNow Otto for CPQ|1.1.8|2026-09-10|
|ServiceNow Otto for Creator|29.7.2|2026-10-08|
|ServiceNow Otto for CSM Complaint Case|2.3.2|2026-10-08|
|ServiceNow Otto for CSM Major Issue Management|1.2.4|2026-08-07|
|ServiceNow Otto for Customer Service Management \(CSM\)|16.0.7|2026-10-08|
|ServiceNow Otto for Digital End-user Experience \(DEX\)|5.3.0|2026-11-05|
|ServiceNow Otto for Document Voice|2.0.11|2026-09-10|
|ServiceNow Otto for Employee Experience|4.4.3|2026-08-07|
|ServiceNow Otto for Enterprise Architecture \(EA\)|7.6.1|2026-10-08|
|ServiceNow Otto for Enterprise Asset Management|2.0.1|2026-09-10|
|ServiceNow Otto for Error Framework|1.2.0|2026-09-10|
|ServiceNow Otto for Field Service Management|11.2.1|2026-11-05|
|ServiceNow Otto for Finance and Procurement|8.0.0|2026-09-10|
|ServiceNow Otto for Financial Services Operations \(FSO\)|3.4.3|2026-09-04|
|ServiceNow Otto for Hardware Asset Management|5.1.0|2026-10-08|
|ServiceNow Otto for Health and Safety|1.6.2|2026-10-08|
|ServiceNow Otto for HR Service Delivery \(HRSD\)|13.6.4|2026-10-08|
|ServiceNow Otto for HRSD - Galileo Inside|2.3.7|2026-09-10|
|ServiceNow Otto for ICW|1.1.0|2026-08-07|
|ServiceNow Otto for Impact|7.0.6|2026-10-08|
|ServiceNow Otto for Integrated Risk Management|23.1.1|2026-10-08|
|ServiceNow Otto for Integration Hub|2.3.2|2026-08-07|
|ServiceNow Otto for IT Operations Management \(ITOM\)|2.9.7|2026-10-08|
|ServiceNow Otto for IT Service Management \(ITSM\)|18.1.0|2026-11-05|
|ServiceNow Otto for Knowledge Management|31.13.8|2026-10-08|
|ServiceNow Otto for Legal Service Delivery|1.9.7|2026-09-10|
|ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)|5.1.0|2026-10-08|
|ServiceNow Otto for Operational Sustainability|23.1.2|2026-10-08|
|ServiceNow Otto for Opportunity Management|1.2.4|2026-10-08|
|ServiceNow Otto for Order Management|2.4.1|2026-10-08|
|ServiceNow Otto for OT Service Management|3.1.5|2026-08-07|
|ServiceNow Otto for Platform|13.1.1|2026-10-08|
|ServiceNow Otto for Platform Advanced|3.1.1|2026-10-08|
|ServiceNow Otto for Platform Foundation|3.1.1|2026-10-08|
|ServiceNow Otto for Platform Prime|3.1.1|2026-10-08|
|ServiceNow Otto for Privacy Management|23.1.1|2026-10-08|
|ServiceNow Otto for Process Mining|4.1.5|2026-09-10|
|ServiceNow Otto for Public Sector Digital Services \(PSDS\)|2.6.1|2026-10-08|
|ServiceNow Otto for Purchase Order Management \(POM\)|1.4.1|2026-09-10|
|ServiceNow Otto for Retail Service Management|1.6.0|2026-09-10|
|ServiceNow Otto for RPA Hub|5.1.1|2026-08-07|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|ServiceNow Otto for Sales Automation|1.2.2|2026-10-08|
|ServiceNow Otto for Security Incident Response \(SIR\)|6.6.1|2026-10-08|
|ServiceNow Otto for Security Incident Response Integration Toolkit|1.2.5|2026-08-07|
|ServiceNow Otto for Service Exchange|1.1.13|2026-11-05|
|ServiceNow Otto for Service Quality|2.3.2|2026-10-08|
|ServiceNow Otto for Setup|6.1.1|2026-11-05|
|ServiceNow Otto for Setup Core|5.1.1|2026-11-05|
|ServiceNow Otto for Smart Assessment Engine|23.1.1|2026-10-08|
|ServiceNow Otto for Software Asset Management \(SAM\)|12.0.0|2026-10-08|
|ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)|11.0.0|2026-09-10|
|ServiceNow Otto for Spoke Generation|2.0.1|2026-08-07|
|ServiceNow Otto for Strategic Portfolio Management|9.12.0|2026-10-08|
|ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)|9.0.1|2026-09-10|
|ServiceNow Otto for Talent|1.9.3|2026-10-08|
|ServiceNow Otto for Telecommunications Service Management|2.4.0|2026-10-08|
|ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)|6.0.17|2026-10-08|
|ServiceNow Otto for Third-Party Risk Management|23.1.1|2026-10-08|
|ServiceNow Otto for Threat Intelligence Security Center|2.6.1|2026-09-10|
|ServiceNow Otto for Vault|2.2.2|2026-08-07|
|ServiceNow Otto for Virtual Agent|23.0.8|2026-10-29|
|ServiceNow Otto for Virtual Agent Configurations|16.0.5|2026-08-20|
|ServiceNow Otto for Voice Agents|6.1.2|2026-10-08|
|ServiceNow Otto for WDF|2.3.4|2026-08-07|
|ServiceNow Otto for Workplace Service Delivery \(WSD\)|1.1.20|2026-08-07|
|ServiceNow Otto for Wrap Up|1.0.4|2026-08-07|
|ServiceNow Otto for Zero Copy Connector|2.0.6|2026-08-07|
|ServiceNow Otto in Document Management|4.0.11|2026-09-18|
|SLO - Foundation|2.0.2|2026-09-10|
|SLO - Prime|2.0.0|2026-09-10|
|Software Asset Management AI Advanced|2.7.0|2026-10-08|
|Software Asset Management AI Prime|2.7.0|2026-10-08|
|SOM - Advanced|1.0.1|2026-04-09|
|SOM - Prime|1.0.1|2026-04-09|
|SOM for Manufacturing Advanced|4.0.0|2026-10-08|
|SOM for Manufacturing Prime|4.0.0|2026-10-08|
|SPO - Foundation|2.0.0|2026-09-10|
|SPO - Prime|2.0.0|2026-09-10|
|Standard ticket page summarization|1.3.3|2026-08-07|
|Strategic Portfolio Management - Advanced|1.3.0|2026-09-10|
|Strategic Portfolio Management - Prime|1.2.0|2026-09-10|
|Summarization for Order Management|2.2.4|2026-09-10|
|Task Plan Template AI Agents|2.0.1|2026-09-10|
|Technology Advanced|1.0.14|2026-10-08|
|Technology Foundation|1.0.17|2026-10-08|
|Technology Prime|1.0.14|2026-10-08|
|Telecommunications Advanced|2.4.1|2026-10-08|
|Telecommunications Foundation|2.4.1|2026-10-08|
|Telecommunications Prime|2.4.1|2026-10-08|
|Telecommunications, Media and Technology - Advanced|1.0.13|2026-10-08|
|Telecommunications, Media and Technology - Foundation|1.0.15|2026-10-08|
|Telecommunications, Media and Technology - Prime|1.0.15|2026-10-08|
|Test Generation|4.0.11|2025-12-11|
|Theme Builder AI|1.1.0|2026-05-05|
|Third-party Risk Management Advanced|23.1.0|2026-10-08|
|Third-party Risk Management Prime|23.1.0|2026-11-05|
|Third-party Risk Management Professional Plus|23.1.0|2026-10-08|
|Threat Intelligence Security Center - Advanced|3.3.1|2026-09-10|
|TNI - Advanced|2.3.0|2026-09-10|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|TSOM - Advanced|3.0.5|2026-10-08|
|TSOM - Prime|3.0.5|2026-10-08|
|UI Generation|29.2.14|2026-10-08|
|Voice input for Now Assist|1.5.0|2026-07-09|
|WSD - Advanced|1.0.2|2026-06-16|
|WSD - Foundation|1.0.2|2026-06-16|
|WSD - Prime|1.0.2|2026-06-16|
|Zero Touch Service Desk|3.3.3|2026-10-08|

## Suite version 29.8.20261110 - Australia Patch 8

<table><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

AI Agents for Discovery

</td><td>

3.2.2

</td><td>

Fixed

 Security defects in the Certificate Management Renewal AI Agent have been resolved.

</td></tr><tr><td>

AI Agents for Retail Service Management

</td><td>

1.6.0

</td><td>

Fixed

 Internal conversion.

</td></tr><tr><td>

AI Agents for Universal Request

</td><td>

1.1.3

</td><td>

This release contains no functional changes, code modifications, or new features. The version number has been incremented to maintain alignment with the September release schedule. All existing functionality remains unchanged and fully compatible with previous versions. This update is primarily administrative.

</td></tr><tr><td>

AI Authoring for Catalog Builder

</td><td>

8.0.3

</td><td>

What's New

 Generate client scripts with AIDescribe the behavior you want for a catalog item in plain language, and ServiceNow Otto generates the right automation for you - in case of Catalog Client Script - no coding required.

 AI-assisted question containersDescribe how you'd like your catalog item's questions organized - for example, a two-column container with a title - and ServiceNow Otto builds the container, sets its layout, and places the questions for you.

 Enhancements.

 Improved usage insights for AI-assisted catalog generationExpanded analytics now give administrators clearer visibility into how AI authoring is being used across their catalog, including generation outcomes and knowledge-base suggestion activity - supporting better adoption tracking and reporting.

</td></tr><tr><td>

AI Experience Framework Skills

</td><td>

1.4.4

</td><td>

Support for building widgets in the new format. Users can now build widgets compatible with the pro-code developer experience, with support for ACLs and configuration framework.

</td></tr><tr><td>

AI Platform skills

</td><td>

3.2.2

</td><td>

-   Deprecating legacy navigation skill.
-   Removing retrieval-style commands from the navigation workflow and agent.
-   Adding record management agent for mutations to agentic workflows.
-   Widget rendering for premium chat in the navigation workflow.

</td></tr><tr><td>

AI Search RAG

</td><td>

7.0.3

</td><td>

New

 -   Enabled Reranker for Search.
-   Enabled RAG MCP.

</td></tr><tr><td>

AI Specialists for Security Incident Response

</td><td>

1.0.10

</td><td>

Fixed

 Fixed an issue where non-maint users were not able to install the app.

</td></tr><tr><td>

AIS ZTSD Gemma

</td><td>

1.0.6

</td><td>

New

 -   Gemma embedding model integration enables automated indexing of configured data sources. The system now ingests and indexes data sources specified for Gemma embedding, triggering semantic ingestion at regular intervals and tracking indexing status for each source.
-   Admins can now configure Gemma embedding model settings. The Gemma embedding model and its related configurations are now available for setup and management, allowing tailored embedding workflows for supported data sources.

 Changed

 -   The Gemma embedding ingestion trigger interval has been increased from 5 to 15 minutes. The ingestion process now handles missing configuration gracefully and reports completion status reliably.
-   The Gemma embedding model identifier has been updated for consistency, and semantic index queries now use direct configuration lookup for improved accuracy.
-   Ingestion tracking now preserves state and batch persistence, ensuring that already-indexed data sources are not re-ingested and status is maintained across runs.

</td></tr><tr><td>

APO - Foundation

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

APO - Prime

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Catalog Conversational Coverage

</td><td>

6.2.1

</td><td>

Fixed

 Minor enhancements and defect fixes.

</td></tr><tr><td>

Change Management AI Orchestrator

</td><td>

1.0.4

</td><td>

Change Management AI Orchestrator introduces an AI-driven orchestration layer for Change Management that autonomously prepares change requests by coordinating multiple specialized AI agents. The objective of this release is to reduce manual effort, improve preparation quality, and deliver approval-ready changes while keeping governance and approval decisions under customer control.

 This release is available as a Controlled Availability \(CA\) release and is intended for selected customers participating in the CA program.

 New

 Multi-agent orchestration

 Provides orchestration support for the following participating capabilities:

 -   CI Identification: An intelligent CI capability analyzes the change context and recommends relevant CIs, simplifying CI selection.
-   Change Plan Preparation: Generates implementation details, test plans, justification, and backout plans based on the change context.
-   Risk Assessment: Automatically completes the risk assessment survey and triggers applicable risk conditions to determine the risk score.
-   Quality Assessment: Evaluates the quality of the change based on the prepared implementation plan and supporting information.
-   Schedule Recommendation: Identifies scheduling conflicts and guides users toward an appropriate change schedule.
-   Change Summarization: Generates a consolidated summary of the change to provide approvers with the relevant context before approval.

 Overall, the Change Management AI Orchestrator coordinates these capabilities to produce a consolidated, approval-ready change record containing implementation details, readiness information, risk and quality assessments, scheduling recommendations, and an overall change summary.

 The Orchestrator also supports human-in-the-loop governance, pausing when user confirmation is required, such as during CI selection, while maintaining appropriate governance and auditability throughout the process.

</td></tr><tr><td>

Core Business Suite Prime for Health and Safety

</td><td>

3.3.3

</td><td>

Fixed minor defects. Resolved dependency issues for the Brazil release.

</td></tr><tr><td>

Customer Service RMA AI Agents

</td><td>

1.1.4

</td><td>

Fixed

 The internal implementation has been updated.

</td></tr><tr><td>

Cyber Physical Systems Control Tower Advanced

</td><td>

1.0.2

</td><td>

Changed

 The application name was changed from Industrial Control Tower to Cyber Physical Systems Control Tower.

</td></tr><tr><td>

Cyber Physical Systems Control Tower Foundation

</td><td>

1.0.2

</td><td>

Changed

 The application name was changed from Industrial Control Tower to Cyber Physical Systems Control Tower.

</td></tr><tr><td>

Cyber Physical Systems Control Tower Prime

</td><td>

1.0.2

</td><td>

Changed

 The application name was changed from Industrial Control Tower to Cyber Physical Systems Control Tower.

</td></tr><tr><td>

Cyber Physical Systems Operations Advanced

</td><td>

1.0.5

</td><td>

Changed

 The application name was changed from Industrial Operations Suite to Cyber Physical Systems Operations.

</td></tr><tr><td>

Cyber Physical Systems Operations Foundation

</td><td>

1.0.5

</td><td>

Changed

 The application name was changed from Industrial Operations Suite to Cyber Physical Systems Operations.

</td></tr><tr><td>

Cyber Physical Systems Operations Prime

</td><td>

1.0.5

</td><td>

Changed

 The application name was changed from Industrial Operations Suite to Cyber Physical Systems Operations.

</td></tr><tr><td>

Cyber Physical Systems Security Advanced

</td><td>

1.0.5

</td><td>

Changed

 The application title was changed from Industrial Cyber Security Suite to Cyber Physical Systems Security.

</td></tr><tr><td>

Cyber Physical Systems Security Foundation

</td><td>

1.0.5

</td><td>

Changed

 The application title was changed from Industrial Cyber Security Suite to Cyber Physical Systems Security.

</td></tr><tr><td>

Cyber Physical Systems Security Prime

</td><td>

1.0.7

</td><td>

Changed

 The application title was changed from Industrial Cyber Security Suite to Cyber Physical Systems Security.

</td></tr><tr><td>

Dashboard and visualization export

</td><td>

1.4.1

</td><td>

Fixed

 Ensure the Dashboard and Data visualization export skill is available from the AI Admin Hub for activation and deactivation.

</td></tr><tr><td>

DCNAM - Advanced

</td><td>

2.3.0

</td><td>

Recertification for Brazil.

</td></tr><tr><td>

Enterprise Asset Management Advanced

</td><td>

2.0.0

</td><td>

New

 -   Added support for ServiceNow Otto for Enterprise Asset Management.
-   Added support for AI-powered asset request and repair experiences.
-   Added support for AI-powered asset data loading experiences.

 Changed

 Fixed

</td></tr><tr><td>

Enterprise Asset Management for DCNAM Advanced

</td><td>

2.0.0

</td><td>

New

 -   Added support for ServiceNow Otto for Enterprise Asset Management.
-   Added support for AI-powered enterprise asset request experiences.
-   Added support for AI-powered troubleshooting and repair assistance experiences.

 Changed

 Fixed

</td></tr><tr><td>

Enterprise Asset Management for Healthcare Advanced

</td><td>

2.0.1

</td><td>

New

 -   Added support for ServiceNow Otto for Enterprise Asset Management.
-   Added support for AI-powered enterprise asset request experiences.
-   Added support for AI-powered troubleshooting and repair assistance experiences.

</td></tr><tr><td>

Finance and Procurement - Foundation

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Finance and Procurement - Prime

</td><td>

2.0.0

</td><td>

The application captures dependencies, updated the plugin dependencies for this release.

</td></tr><tr><td>

Flow Designer GenAI

</td><td>

30.1.4

</td><td>

Fixed

 Fixed an issue in MCP for Flow where a property parsing error caused compatibility checks to incorrectly reject non-string data types.

</td></tr><tr><td>

Flow troubleshooting agent

</td><td>

1.0.12

</td><td>

New

 -   Debug production errors - Surface and diagnose production flow failures that are typically hard to discover and reproduce.
-   Troubleshoot trigger issues in context - Launch the troubleshooting agent directly from the record to investigate trigger-related problems where they occur.
-   Resolve approval errors - Pinpoint what went wrong in approval flows and how to fix it.
-   Answer general flow questions - Ask the agent any flow-related query and get clear, conversational answers.
-   Root cause in minutes - Receive a plain-language summary and root cause analysis in minutes, not hours.

</td></tr><tr><td>

FSM Scheduling AI Agent Collection

</td><td>

2.0.4

</td><td>

What's New

 All new AI agent interaction experience powered by ServiceNow Otto.

 -   Update shifts after they're scheduled - change times, swap technicians, and adjust shift assignments.
-   Add and manage technician breaks conversationally, including single occurrences of a recurring break.
-   Interactive shift summary card directly in chat.
-   Managers/Schedulers can now create shifts directly from Agent Mobile.

</td></tr><tr><td>

HCLS - Advanced

</td><td>

3.2.0

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

HCLS - Foundation

</td><td>

3.1.0

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

HCLS - Prime

</td><td>

3.1.0

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

Knowledge Graph Affinity Signals

</td><td>

1.0.1

</td><td>

Affinity Signals is a new personalization engine that automatically learns what matters to each user and personalizes search result ranking in AI Search. Search results adapt to your role, team, and activity patterns.

</td></tr><tr><td>

Manage Invoice Operations

</td><td>

1.3.0

</td><td>

Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

</td></tr><tr><td>

Manage Order Operations

</td><td>

2.2.0

</td><td>

Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

</td></tr><tr><td>

Metadata Search

</td><td>

1.2.1

</td><td>

Metadata search results now display consistently and accurately. Issues with incomplete or incorrect metadata listings have been resolved.

</td></tr><tr><td>

Microsoft Azure OEM Translator Service Spoke

</td><td>

4.0.2

</td><td>

Fixed

 As part of this patch release, we fixed an issue pertinent to batch translation.

</td></tr><tr><td>

Notifications Email Agents

</td><td>

3.0.2

</td><td>

New

 -   Omnichannel Intent Detection platform is extended: A global Intent Library, intent detection skill, resolution skill, and integration with Agent Advisor are delivered, supporting multi-channel interactions and automatic intent discovery.
-   Intent Tracking schema and APIs are introduced: Intent tracking supports indexed storage, purge policy, ACLs, and access APIs.
-   Intent Detection Skill and Resolution Detection Skill are available: The system detects intents and evaluates resolution outcomes for interactions, supporting load testing and multi-intent processing.
-   Triggering of intent detection and resolution skills on interaction closure is automated: When an interaction transitions to Closed Complete or Closed Abandoned, skills execute reliably and idempotently for both voice and chat.
-   Transformation and deduplication skills for automation opportunities: Automation clusters are transformed into candidate intents and checked for duplication against the library.
-   Custom notification creation and management is now available for provider notifications: Users can create, edit, and delete provider notification subscriptions, including specifying delivery channels, conditions, schedules, and durations. Provider subscriptions are surfaced in the Custom notifications tab, with v2 channels supported in filters and per-channel toggling.
-   Custom notification request workflow is introduced: Users can submit custom notification requests, which are reviewed by notification admins. Approved requests activate the notification; rejected requests delete it. Operational notifications inform admins and requestors of lifecycle events.

</td></tr><tr><td>

Operational Sustainability Management Advanced

</td><td>

23.0.1

</td><td>

Changed

 Updated the dependency versions to take advantage of latest updates from the Operational Sustainability Management application. Refer to the dependency app store release notes for details.

</td></tr><tr><td>

Operational Sustainability Management Prime

</td><td>

23.0.3

</td><td>

New

 Operational Sustainability Management Prime includes all Operational Sustainability Management advanced capabilities and makes the ServiceNow platform Prime capabilities available for consumption.

</td></tr><tr><td>

OT Asset Management Advanced

</td><td>

2.0.1

</td><td>

New

 -   ServiceNow Otto for Enterprise Asset Management enables AI-powered asset request submission.
-   Technicians can access AI-powered troubleshooting and repair guidance within their workflows.
-   Natural language input streamlines asset and request workflows.

</td></tr><tr><td>

PA AI Tools

</td><td>

1.0.4

</td><td>

New

 -   Added data visualization tool for better analytics experience in Otto chat.
-   Ability to view source \(table, filter, etc.\) behind the data in response.
-   Ability to drill down to view lists/records.

</td></tr><tr><td>

POM - Prime

</td><td>

1.3.1

</td><td>

New: Automated purchase order confirmation creation from emails: Reduce manual tracking of supplier emails by automatically converting emails with purchase order details into confirmations.

</td></tr><tr><td>

Quote AI agent

</td><td>

3.0.8

</td><td>

The quote agent now recognises more everyday phrasings for creating, updating and discounting quotes, and tells you clearly what to do when a quote PDF cannot be generated because no document template is attached. Quote agent roles and access permissions are now included in the installed package.

</td></tr><tr><td>

RAG for code generation

</td><td>

1.1.14

</td><td>

Fixed

 -   Log spam removed.
-   Virtual tables are no longer indexed, preventing unnecessary data processing.

</td></tr><tr><td>

Sales Development AI Agents

</td><td>

1.0.12

</td><td>

Product version upgraded to support AP6 and BP0 in line with all SOM ai apps.

</td></tr><tr><td>

Security Incident Response - Advanced

</td><td>

1.0.10

</td><td>

Changed

 Certified with Brazil.

</td></tr><tr><td>

Security Incident Response - Foundation

</td><td>

1.0.10

</td><td>

Changed

 Certified with Brazil.

</td></tr><tr><td>

Security Incident Response - Prime

</td><td>

1.0.10

</td><td>

Changed

 Certified with Brazil.

</td></tr><tr><td>

ServiceNow Otto for Accounts Payable Operations \(APO\)

</td><td>

9.0.0

</td><td>

1. Case-to-Knowledge Article Generation

 -   Generate a knowledge article from a single resolved/closed case, with Otto AI drafting content for your review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 2. AI Data Explorer - Multi-Table Support

 AI Data Explorer now correlates data across APO, SPO, and SLM tables \(invoice, supplier, approval, PO, receipt\) to answer natural-language queries with a single unified result.

 3. ZTSD Enhancements

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated number.
-   Suppliers and employees can view and accept/reject the proposed resolution directly from the case ticketing page via the employee slate or supplier portal.
-   Other minor improvements.

</td></tr><tr><td>

ServiceNow Otto for Care Team Operations

</td><td>

2.1.1

</td><td>

New

 Enhancements to provide better support for agentic engineering.

</td></tr><tr><td>

ServiceNow Otto for Code

</td><td>

28.5.32

</td><td>

Fixed

 General fixes and enhancements.

</td></tr><tr><td>

ServiceNow Otto for CPQ

</td><td>

1.1.8

</td><td>

Bundles the latest Quote AI agent and CPQ Config Agent A2A.

</td></tr><tr><td>

ServiceNow Otto for Enterprise Asset Management

</td><td>

2.0.1

</td><td>

New

 -   Added an agentic workflow to help manage enterprise asset requests.
-   Added an agentic workflow to help repair depot assets by providing guided repair assistance.
-   Added AI-powered enterprise asset management experiences integrated with Enterprise Asset Management workflows.

 Changed

 Fixed

</td></tr><tr><td>

ServiceNow Otto for Error Framework

</td><td>

1.2.0

</td><td>

Changed

 AI Insights now uses cache instead of refreshing every time.

</td></tr><tr><td>

ServiceNow Otto for Finance and Procurement

</td><td>

8.0.0

</td><td>

New

 Case-to-Knowledge Article Generation

 -   Generate a knowledge article from a single resolved or closed case, with Otto AI drafting content for review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 AI Data Explorer - Multi-Table Support

 AI Data Explorer can now correlate data across APO, SPO, and SLM tables \(including invoices, suppliers, approvals, purchase orders, and receipts\) to answer natural-language queries with a unified result.

 Changed

 ZTSD Enhancements

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated invoice number.
-   Suppliers and employees can now view and accept or reject proposed resolutions directly from the case ticketing page through the employee slate or supplier portal.
-   Other minor usability and experience improvements.

</td></tr><tr><td>

ServiceNow Otto for HRSD - Galileo Inside

</td><td>

2.3.7

</td><td>

Updated app name to ServiceNow Otto for HRSD - Galileo Inside.

</td></tr><tr><td>

ServiceNow Otto for Legal Service Delivery

</td><td>

1.9.7

</td><td>

Fixed

 -   Fixed plugin names and icons for ServiceNow Otto for Legal Service Delivery in AI Admin Hub.
-   Fixed the assist count consumption issue for the Legal risk evaluator skill.

</td></tr><tr><td>

ServiceNow Otto for Process Mining

</td><td>

4.1.5

</td><td>

New

 -   Move all ServiceNow Otto for Process Mining skills from Now Assist \(ServiceNow Otto\) for Creator to Now Assist \(ServiceNow Otto\) for Platform.
-   Added two ServiceNow Otto for Process Mining skills for filling in the process configuration and helping with the state field mapping.
-   Allow Skill ACL customization.

 Changed

 Update defaults to the latest models for 3P providers for Worknotes and Highlights.

 Fixed

 Several fixes on 3p models, ACL customization, and task completions.

</td></tr><tr><td>

ServiceNow Otto for Purchase Order Management \(POM\)

</td><td>

1.4.1

</td><td>

New: Automated purchase order confirmation creation from emails: Reduce manual tracking of supplier emails by automatically converting emails with purchase order details into confirmations.

</td></tr><tr><td>

ServiceNow Otto for Retail Service Management

</td><td>

1.6.0

</td><td>

Fixed

 Internal conversion.

</td></tr><tr><td>

ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)

</td><td>

9.0.1

</td><td>

New

 1. Case-to-Knowledge article generation.

 -   Generate a knowledge article from a single resolved/closed case, with Otto AI drafting content for your review before publishing.
-   Generate a comprehensive knowledge article from multiple related closed cases to document common issues at scale.

 2. AI Data Explorer - multi-table support.

 AI Data Explorer now correlates data across APO, SPO, and SLO tables \(invoice, supplier, approval, PO, receipt\) to answer natural-language queries with a single unified result.

 3. ZTSD enhancements.

 -   Case resolutions now display the supplier invoice number instead of the internal ServiceNow-generated number.
-   Suppliers and employees can view and accept/reject the proposed resolution directly from the case ticketing page via the employee slate or supplier portal.
-   Other minor improvements.

</td></tr><tr><td>

ServiceNow Otto for Threat Intelligence Security Center

</td><td>

2.6.1

</td><td>

New

 AI-Powered Intelligence Processing imports threat advisories from PDF and image files and extracts structured indicators of compromise \(IOCs\), threat actors, malware, and campaigns. A review pane displays confidence scores and extraction reasoning, and an audit record is generated for every import.

</td></tr><tr><td>

ServiceNow Otto for Unified Security Exposure Management

</td><td>

6.0.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

SLO - Foundation

</td><td>

2.0.2

</td><td>

Changed

 The application captures dependencies. The plugin dependencies were updated in this release.

</td></tr><tr><td>

SLO - Prime

</td><td>

2.0.0

</td><td>

Changed

 The application captures dependencies, The plugin dependencies were updated in this release.

</td></tr><tr><td>

Summarization for Order Management

</td><td>

2.2.4

</td><td>

Maintenance release. Contains internal code updates with no impact to existing functionality or user-facing behavior.

</td></tr><tr><td>

Task Plan Template AI Agents

</td><td>

2.0.1

</td><td>

New

 -   AI-powered template creation from your documents and diagrams: Upload your process documents or diagrams, and our AI agent reads through them, finds the tasks and dependencies. Template AI agent converts the identified tasks into template and template items and creates a draft template for you to review and edit.
-   Duplicate template detection: When you create a new task plan template, the system shows you similar existing templates that already exist in your system. Review them, select one before proceeding.
-   ServiceNow Otto panel discoverability and UI action for template creation: The template creation workflow is accessible from ServiceNow Otto panel and from the task plan template list itself. Start creating templates from wherever you are in the system.

</td></tr><tr><td>

Threat Intelligence Security Center - Advanced

</td><td>

3.3.1

</td><td>

New

 AI-Powered Intelligence Processing imports threat advisories from PDF and image files and extracts structured indicators of compromise \(IOCs\), threat actors, malware, and campaigns. A review pane displays confidence scores and extraction reasoning, and an audit record is generated for every import.

</td></tr><tr><td>

TNI - Advanced

</td><td>

2.3.0

</td><td>

Recertification for Brazil.

</td></tr><tr><td>

TNI and DCNAM AI Content Collection

</td><td>

2.3.0

</td><td>

Recertification for Brazil.

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Advanced

</td><td>

2.3.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Foundation

</td><td>

2.3.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Prime

</td><td>

2.3.6

</td><td>

Fixed

 -   Enhancements to the Security Exposure 360 agentic workflow prompt to improve workflow persistence.
-   There are no code changes with this release.
-   This version \(6.0.5\) supports non-USEM Now Assist as well as ServiceNow Otto for Unified Security Exposure Management.

</td></tr></tbody>
</table>|App name|Version number|Last updated|
|--------|--------------|------------|
|@servicenow/sn-ai-engagement-experience|3.8.0|2026-11-05|
|Agentic Contact Center for Banking|1.4.5|2026-09-04|
|Agentic Contact Center for Insurance|1.3.3|2026-09-04|
|AI Admin Center|6.2.5|2026-11-05|
|AI Admin Hub|11.1.3|2026-11-05|
|AI Agent Advisor|1.5.1|2026-11-05|
|AI agents and skills for Quote Management|3.0.1|2026-07-09|
|AI Agents for ACC|1.0.3|2026-04-09|
|AI Agents for AIOps|1.16.1|2026-11-05|
|AI Agents for Core Business Suite|3.3.2|2026-08-07|
|AI Agents for CSM - Complaint Case|1.5.2|2026-11-05|
|AI Agents for CSM - Major Issue Management|1.0.0|2026-11-05|
|AI Agents for Customer Success Management|2.7.22|2026-10-08|
|AI Agents for Discovery|3.2.2|2026-09-10|
|AI Agents for Domain Separation|1.0.5|2026-04-09|
|AI Agents for Employee Experience|2.3.4|2026-08-07|
|AI Agents for Enterprise|1.1.1|2026-11-05|
|AI Agents for Health and Safety|1.4.3|2026-10-08|
|AI Agents for Health Log Analytics|2.7.2|2026-10-08|
|AI Agents for HR Service Delivery|7.4.3|2026-10-08|
|AI Agents for ITAM|5.1.0|2026-10-08|
|AI Agents for Meetings|1.0.11|2026-10-08|
|AI Agents for Retail Service Management|1.6.0|2026-09-10|
|AI Agents for Service Exchange Provider|1.1.13|2026-11-05|
|AI agents for SLO|2.4.0|2026-11-05|
|AI agents for Synthetic Monitoring|1.4.4|2026-07-09|
|AI Agents for Talent|6.1.0|2026-10-08|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|AI Agents for Universal Request|1.1.3|2026-09-10|
|AI Agents for Workplace Service Delivery|3.3.12|2026-10-08|
|AI Analytics|5.5.2|2026-11-05|
|AI Authoring for Catalog Builder|8.0.3|2026-09-10|
|AI Control Tower for Enterprise AI Foundation|1.9.7|2026-11-05|
|AI Control Tower for ServiceNow Otto|7.1.2|2026-11-05|
|AI Dashboard Insights|1.3.4|2026-08-07|
|AI Data Explorer|5.2.14|2026-11-05|
|AI Data Kit|9.1.6|2026-11-05|
|AI Desktop Actions|7.0.0|2026-10-08|
|AI Enhanced Recommended Actions|1.0.5|2026-08-07|
|AI Experience Framework Skills|1.4.4|2026-09-10|
|AI features for Deal Registration|1.0.3|2026-10-08|
|AI for document designer|23.1.2|2026-10-08|
|AI Help Framework|2.0.7|2026-11-05|
|AI Native Experience for AI Control Tower - ServicenowAI|4.0.6|2026-11-05|
|AI Platform skills|3.2.2|2026-09-10|
|AI Search RAG|7.0.3|2026-09-10|
|AI Skill Kit|10.2.1|2026-11-05|
|AI slot-filling for catalog items|1.4.5|2026-08-07|
|AI Specialists for HR Service Delivery|1.1.1|2026-11-05|
|AI Specialists for Security Incident Response|1.0.10|2026-09-10|
|AI Troubleshooting|4.1.7|2026-11-05|
|AI Websearch|4.1.2|2026-10-08|
|AIOps AI Specialist|3.0.0|2026-11-05|
|AIS ZTSD Gemma|1.0.6|2026-09-10|
|Alert Assist|3.16.3|2026-11-05|
|Amazon Bedrock Spoke|1.6.0|2026-10-08|
|Analytics Generation|4.1.21|2026-10-08|
|APO - Foundation|2.0.0|2026-09-10|
|APO - Prime|2.0.0|2026-09-10|
|App Engine - Prime|30.2.4|2026-10-08|
|App Generation|28.3.12|2026-07-09|
|App Life Cycle AI Agents|29.5.2|2026-08-07|
|App Summary|29.4.0|2026-07-09|
|Asset Audit Response AI Advanced|1.0.0|2026-04-09|
|Assist Order Management AI Agent|2.1.7|2026-11-05|
|ATF troubleshooting agent|1.0.6|2026-03-12|
|Autonomous Engineer|30.1.0|2026-10-08|
|Autonomous workforce for Strategic Portfolio Management|1.0.1|2026-10-08|
|Build Agent Premium|1.7.0|2026-10-08|
|Business Continuity Management Advanced|2.1.2|2026-10-08|
|Business Continuity Management Foundation|2.1.3|2026-10-08|
|Business Continuity Management Prime|1.0.3|2026-10-08|
|Care Team Operations AI agent collection|2.2.0|2026-10-08|
|Catalog Conversational Coverage|6.2.1|2026-09-10|
|Change Management AI Orchestrator|1.0.4|2026-09-10|
|Chat Recommendation|1.10.0|2026-10-08|
|Chat Summarization for Virtual Agent|1.12.10|2026-11-05|
|Cloud Cost Management Advanced|1.1.1|2026-11-05|
|CMDB MCP Server|2.1.0|2026-11-05|
|Collaborative Work Management - Advanced|2.2.2|2026-10-08|
|Common AI Framework|2.1.1|2026-10-08|
|Configure, Price an Quote for Technology Provider - Advanced|1.0.2|2026-04-09|
|Configure, Price an Quote for Technology Provider - Foundation|1.0.2|2026-04-09|
|Configure, Price an Quote for Telecommunications - Advanced|1.0.2|2026-04-09|
|Configure, Price an Quote for Telecommunications - Foundation|1.0.1|2026-04-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Advanced|1.0.1|2026-04-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Foundation|1.0.2|2026-04-09|
|Content Understanding|7.3.1|2026-11-05|
|Contract Management Pro - Prime|1.0.23|2026-10-08|
|Conversation Evaluator|3.2.2|2026-10-08|
|Conversation Improvement themes|1.0.8|2026-05-05|
|Conversation Insights|3.2.0|2026-10-08|
|Conversational Catalog Requests|8.1.2|2026-10-08|
|Conversational Help|2.0.3|2026-03-12|
|Conversational Studio|13.0.4|2026-10-08|
|Conversational subflows and actions|30.0.4|2026-08-07|
|Core Business Suite|3.3.2|2026-08-07|
|Core Business Suite Advanced|3.3.2|2026-08-07|
|Core Business Suite Advanced for Finance|3.3.2|2026-08-07|
|Core Business Suite Advanced for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Advanced for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Advanced for Legal|3.3.2|2026-08-07|
|Core Business Suite Advanced for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Advanced for Workplace Services|3.3.5|2026-11-05|
|Core Business Suite for Finance|3.3.2|2026-08-07|
|Core Business Suite for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite for Human Resources|3.3.2|2026-08-07|
|Core Business Suite for Legal|3.3.2|2026-08-07|
|Core Business Suite For Source To Pay|3.3.2|2026-08-07|
|Core Business Suite For Workplace Service Delivery|3.3.3|2026-08-07|
|Core Business Suite Foundation|3.3.2|2026-08-07|
|Core Business Suite Foundation for Finance|3.3.2|2026-08-07|
|Core Business Suite Foundation for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Foundation for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Foundation for Legal|3.3.2|2026-08-07|
|Core Business Suite Foundation for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Foundation for Workplace Services|3.3.3|2026-08-07|
|Core Business Suite Prime|3.3.2|2026-08-07|
|Core Business Suite Prime for Finance|3.3.2|2026-08-07|
|Core Business Suite Prime for Health and Safety|3.3.3|2026-09-10|
|Core Business Suite Prime for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Prime for Legal|3.3.2|2026-08-07|
|Core Business Suite Prime for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Prime for Workplace Services|3.3.5|2026-11-05|
|CPQ - Advanced|1.0.1|2026-04-09|
|CPQ - Foundation|1.0.1|2026-04-09|
|CPQ for Manufacturing Advanced|4.0.0|2026-10-08|
|CPQ for Manufacturing Foundation|4.0.0|2026-10-08|
|Cryptographic Asset Compliance|1.1.1|2026-10-08|
|CSM - Advanced|2.2.3|2026-11-05|
|CSM - Foundation|2.2.3|2026-11-05|
|CSM - Prime|2.2.3|2026-11-05|
|CSM MCP Server|1.4.6|2026-10-08|
|CTO Voice AI Agents|2.2.0|2026-10-08|
|Custom App Record Summarization|30.2.3|2026-10-08|
|Customer Service Management AI agent collection|9.0.2|2026-11-05|
|Customer Service RMA AI Agents|1.1.4|2026-09-10|
|Cyber Physical Systems Control Tower Advanced|1.0.2|2026-09-10|
|Cyber Physical Systems Control Tower Foundation|1.0.2|2026-09-10|
|Cyber Physical Systems Control Tower Prime|1.0.2|2026-09-10|
|Cyber Physical Systems Operations Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Prime|1.0.5|2026-09-10|
|Cyber Physical Systems Security Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Security Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Security Prime|1.0.7|2026-09-10|
|Dashboard and visualization export|1.4.1|2026-09-10|
|DCNAM - Advanced|2.3.0|2026-09-10|
|DocIntel Vision AI Agent|2.0.1|2026-06-16|
|Document Intelligence for Contract Management Content Pack|1.5.0|2026-07-09|
|Dynamic Guidance|28.6.2|2026-10-08|
|EA MCP Server|2.0.2|2026-10-08|
|Employee Slate \(built for Now Assist\)|1.6.2|2026-11-05|
|Enhanced Features for IRM Enterprise|23.1.0|2026-10-08|
|Enhanced Features for IRM Professional|23.1.0|2026-10-08|
|Enterprise Architecture - Advanced|1.0.1|2026-06-16|
|Enterprise Architecture - Prime|1.0.1|2026-06-16|
|Enterprise Asset Management Advanced|2.0.0|2026-09-10|
|Enterprise Asset Management for DCNAM Advanced|2.0.0|2026-09-10|
|Enterprise Asset Management for Healthcare Advanced|2.0.1|2026-09-10|
|Enterprise Data Transform|1.0.3|2026-11-05|
|External content connectors - ServiceNow Otto agent|1.2.0|2026-08-07|
|Field Service Management AI agent collection|4.2.1|2026-11-05|
|Finance and Procurement - Foundation|2.0.0|2026-09-10|
|Finance and Procurement - Prime|2.0.0|2026-09-10|
|Financial Services Operations AI agent collection|4.3.1|2026-08-07|
|Flow Designer GenAI|30.1.4|2026-09-10|
|Flow Execution Analysis|29.2.8|2026-06-16|
|Flow Generation|29.4.4|2026-08-07|
|Flow Summarization|29.4.4|2026-08-07|
|Flow troubleshooting agent|1.0.12|2026-09-10|
|Form data collector|2.3.1|2026-08-07|
|FSM - Advanced|2.2.1|2026-11-05|
|FSM - Foundation|2.2.1|2026-11-05|
|FSM Scheduling AI Agent Collection|2.0.4|2026-09-10|
|FSO - Advanced|1.0.0|2026-04-09|
|FSO - Foundation|1.0.0|2026-04-09|
|FSO - Prime|1.0.0|2026-04-09|
|Generative AI Controller|15.2.1|2026-11-05|
|Google Gemini Spoke|1.6.3|2026-11-05|
|GRC Common GenAI|23.1.3|2026-10-08|
|GRC Shared GenAI|23.1.1|2026-10-08|
|Group-Action Framework|8.1.0|2026-10-08|
|Hardware Asset Management - Advanced|1.0.16|2026-10-08|
|Hardware Asset Management - Prime|1.0.16|2026-10-08|
|HCLS - Advanced|3.2.0|2026-09-10|
|HCLS - Foundation|3.1.0|2026-09-10|
|HCLS - Prime|3.1.0|2026-09-10|
|Health and Safety - Advanced|1.0.9|2026-10-08|
|Health and Safety - Foundation|1.0.9|2026-10-08|
|Health and Safety - Prime|1.0.9|2026-10-08|
|HR Voice AI Agents|2.4.1|2026-10-08|
|HRSD - Advanced|2.3.1|2026-10-08|
|HRSD - Foundation|2.3.1|2026-10-08|
|HRSD - Prime|2.3.1|2026-10-08|
|IBM watsonx Spoke|1.0.4|2025-01-30|
|ICW - Foundation|1.0.3|2026-05-05|
|Insights Clustering Utils|3.5.1|2026-11-05|
|Integrated Risk Management Advanced|23.1.1|2026-10-08|
|Integrated Risk Management Foundation|23.1.1|2026-10-08|
|Integrated Risk Management Prime|23.1.1|2026-10-08|
|Intelligent Approvals|3.2.2|2026-11-05|
|IRM Compliance GenAI|23.1.0|2026-10-08|
|IRM Risk GenAI|23.1.1|2026-10-08|
|IT Service Management|3.4.0|2026-10-08|
|IT Service Management Advanced|3.4.0|2026-10-08|
|IT Service Management AI agent collection|12.1.0|2026-11-05|
|IT Service Management AI voice agent collection|1.4.0|2026-06-16|
|ITOM - Advanced|1.1.7|2026-10-08|
|ITOM - Prime|1.2.6|2026-11-05|
|ITOM AI Agents For Service Mapping|1.4.3|2026-10-08|
|ITSM - Advanced|2.4.3|2026-11-05|
|ITSM - Foundation|2.4.3|2026-11-05|
|ITSM - Prime|2.4.3|2026-11-05|
|ITSM Autonomous Workforce|1.3.1|2026-11-05|
|ITSM L1 AI Specialist|1.3.1|2026-11-05|
|ITSM MCP Server|3.3.4|2026-11-05|
|Keyboard Shortcuts AI Skills|1.0.4|2026-08-07|
|Knowledge Center|32.8.4|2026-11-05|
|Knowledge Graph|8.4.2|2026-11-05|
|Knowledge Graph Affinity Signals|1.0.1|2026-09-10|
|LEAP|4.4.0|2026-10-08|
|Legal Service Delivery - Prime|1.0.18|2026-10-08|
|List AI Experience|3.1.6|2026-10-08|
|Manage Invoice Operations|1.3.0|2026-09-10|
|Manage Order Operations|2.2.0|2026-09-10|
|Manufacturing Commercial Operations Advanced|4.0.0|2026-10-08|
|Manufacturing Commercial Operations AI agents collection|5.1.0|2026-10-08|
|Manufacturing Commercial Operations Foundation|4.0.0|2026-10-08|
|Manufacturing Commercial Operations Prime|4.0.0|2026-10-08|
|MCP for Strategic Portfolio Management|1.5.0|2026-10-08|
|Metadata Search|1.2.1|2026-09-10|
|Microsoft Azure AI Speech Spoke|1.0.1|2025-06-05|
|Microsoft Azure AI Spoke|1.0.3|2025-01-30|
|Microsoft Azure OEM Translator Service Spoke|4.0.2|2025-07-10|
|Microsoft Azure OpenAI Generative AI Spoke|3.13.0|2026-10-08|
|MID Guardian|1.0.4|2025-12-11|
|Mobile Builder AI|27.6.0|2026-07-09|
|Model Context Protocol Client|2.4.5|2026-10-08|
|Model Context Protocol Server|1.9.5|2026-11-05|
|Notifications Email Agents|3.0.2|2026-09-10|
|Now Assist for Platform for Requestor|3.1.0|2026-05-05|
|Now Assist for Playbook|28.0.1|2025-12-11|
|Now Assist for Prompt Assistance|6.1.5|2026-10-08|
|observ-ai-agents-app|6.4.2|2026-11-05|
|OpenAI Generative AI Spoke|3.4.0|2025-07-31|
|Operational Sustainability Management Advanced|23.0.1|2026-09-10|
|Operational Sustainability Management Prime|23.0.3|2026-09-10|
|OT Asset Management Advanced|2.0.1|2026-09-10|
|OT Manager Foundation|3.3.3|2026-06-16|
|OTSM Advanced|1.0.1|2026-04-09|
|OTSM Foundation|1.0.1|2026-04-09|
|OTSM Prime|1.0.1|2026-04-09|
|PA AI Tools|1.0.4|2026-09-10|
|Platform AI Agents and Skills|14.2.5|2026-11-05|
|POM - Foundation|1.1.2|2026-06-16|
|POM - Prime|1.3.1|2026-09-10|
|Privacy Management Advanced|23.1.0|2026-10-08|
|Privacy Management Prime|23.1.0|2026-10-08|
|prompt-management|3.0.2|2026-10-08|
|PSDS - Advanced|1.0.1|2026-04-09|
|PSDS - Foundation|1.0.1|2026-04-09|
|PSDS - Prime|1.0.1|2026-04-09|
|Public Sector Digital Services AI Agent Collection|2.1.1|2026-10-08|
|Query Generation|7.0.1|2026-10-08|
|Query Orchestrator|1.4.0|2026-10-08|
|Quote AI agent|3.0.8|2026-09-10|
|RAG for code generation|1.1.14|2026-09-10|
|Recommendation template|22.5.1|2026-08-07|
|Recommended Actions for Security Operations|2.3.7|2026-10-08|
|Retail MCP Server|1.0.1|2026-10-08|
|RSM - Advanced|1.1.1|2026-08-07|
|RSM - Foundation|1.1.1|2026-08-07|
|RSM - Prime|1.1.1|2026-08-07|
|Sales and Order Management for Technology Provider - Advanced|1.0.10|2026-10-08|
|Sales and Order Management for Technology Provider - Prime|1.0.9|2026-10-08|
|Sales and Order Management for Telecommunications - Advanced|3.0.4|2026-10-08|
|Sales and Order Management for Telecommunications - Prime|3.0.2|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Advanced|1.0.10|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Prime|1.0.12|2026-10-08|
|Sales Development AI Agents|1.0.12|2026-09-10|
|Screen Summarization|1.2.6|2026-08-07|
|Security Incident Response - Advanced|1.0.10|2026-09-10|
|Security Incident Response - Foundation|1.0.10|2026-09-10|
|Security Incident Response - Prime|1.0.10|2026-09-10|
|Service Catalog AI Core|1.1.3|2026-10-08|
|Service Exchange - Advanced|1.1.14|2026-11-05|
|Service Exchange - Foundation|1.1.14|2026-11-05|
|Service Exchange - Prime|1.1.14|2026-11-05|
|ServiceNow AI Lens|8.2.1|2026-11-05|
|ServiceNow Arc|1.1.2|2026-11-05|
|ServiceNow Otto Agents for requestor|3.7.9|2026-10-08|
|ServiceNow Otto AI Agents|9.1.7|2026-10-22|
|ServiceNow Otto AI web agent|34.0.3|2026-10-08|
|ServiceNow Otto context menu|3.11.3|2026-11-05|
|ServiceNow Otto Conversational Data Collection|10.2.41|2026-11-05|
|ServiceNow Otto for Accounts Payable Operations \(APO\)|9.0.0|2026-09-10|
|ServiceNow Otto for Advanced Approval Management|1.3.0|2026-10-08|
|ServiceNow Otto for AI Control Tower|26.0.2|2026-11-05|
|ServiceNow Otto for AI Search|18.1.2|2026-10-08|
|ServiceNow Otto for AIRC|23.1.1|2026-10-08|
|ServiceNow Otto for App Engine|30.2.1|2026-10-08|
|ServiceNow Otto for Automation Center|1.3.0|2026-08-07|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|ServiceNow Otto for Cloud Cost Management|1.1.1|2026-11-05|
|ServiceNow Otto for Code|28.5.32|2026-09-10|
|ServiceNow Otto for Collaborative Work Management \(CWM\)|7.1.0|2026-10-08|
|ServiceNow Otto for Configuration Management Database \(CMDB\)|4.5.1|2026-10-08|
|ServiceNow Otto for Contract Analysis|1.1.0|2026-10-08|
|ServiceNow Otto for Contract Management Pro|2.6.1|2026-10-08|
|ServiceNow Otto for Conversational Spokes|1.1.2|2026-08-07|
|ServiceNow Otto for Core Business Suite|3.3.2|2026-08-07|
|ServiceNow Otto for CPQ|1.1.8|2026-09-10|
|ServiceNow Otto for Creator|29.7.2|2026-10-08|
|ServiceNow Otto for CSM Complaint Case|2.3.3|2026-11-05|
|ServiceNow Otto for CSM Major Issue Management|1.3.1|2026-11-05|
|ServiceNow Otto for Customer Service Management \(CSM\)|17.0.1|2026-11-05|
|ServiceNow Otto for Digital End-user Experience \(DEX\)|5.3.0|2026-11-05|
|ServiceNow Otto for Document Voice|2.0.13|2026-11-05|
|ServiceNow Otto for Employee Experience|4.4.3|2026-08-07|
|ServiceNow Otto for Enterprise Architecture \(EA\)|7.6.1|2026-10-08|
|ServiceNow Otto for Enterprise Asset Management|2.0.1|2026-09-10|
|ServiceNow Otto for Error Framework|1.2.0|2026-09-10|
|ServiceNow Otto for Field Service Management|11.2.1|2026-11-05|
|ServiceNow Otto for Finance and Procurement|8.0.0|2026-09-10|
|ServiceNow Otto for Financial Services Operations \(FSO\)|3.4.3|2026-09-04|
|ServiceNow Otto for Hardware Asset Management|5.1.0|2026-10-08|
|ServiceNow Otto for Health and Safety|1.6.2|2026-10-08|
|ServiceNow Otto for HR Service Delivery \(HRSD\)|13.6.4|2026-10-08|
|ServiceNow Otto for HRSD - Galileo Inside|2.3.7|2026-09-10|
|ServiceNow Otto for ICW|1.1.0|2026-08-07|
|ServiceNow Otto for Impact|7.0.6|2026-10-08|
|ServiceNow Otto for Integrated Risk Management|23.1.1|2026-10-08|
|ServiceNow Otto for Integration Hub|2.3.2|2026-08-07|
|ServiceNow Otto for IT Operations Management \(ITOM\)|2.10.0|2026-11-05|
|ServiceNow Otto for IT Service Management \(ITSM\)|18.1.0|2026-11-05|
|ServiceNow Otto for Knowledge Management|32.8.5|2026-11-05|
|ServiceNow Otto for Legal Service Delivery|1.9.7|2026-09-10|
|ServiceNow Otto for Lux Builder|1.0.14|2026-11-05|
|ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)|5.1.0|2026-10-08|
|ServiceNow Otto for Operational Sustainability|23.1.2|2026-10-08|
|ServiceNow Otto for Opportunity Management|1.2.4|2026-10-08|
|ServiceNow Otto for Order Management|2.4.1|2026-10-08|
|ServiceNow Otto for OT Service Management|3.1.6|2026-11-05|
|ServiceNow Otto for Platform|13.2.0|2026-11-05|
|ServiceNow Otto for Platform Advanced|3.2.0|2026-11-05|
|ServiceNow Otto for Platform Foundation|3.2.0|2026-11-05|
|ServiceNow Otto for Platform Prime|3.2.0|2026-11-05|
|ServiceNow Otto for Privacy Management|23.1.1|2026-10-08|
|ServiceNow Otto for Process Mining|4.1.5|2026-09-10|
|ServiceNow Otto for Public Sector Digital Services \(PSDS\)|2.6.1|2026-10-08|
|ServiceNow Otto for Purchase Order Management \(POM\)|1.4.1|2026-09-10|
|ServiceNow Otto for Retail Service Management|1.6.0|2026-09-10|
|ServiceNow Otto for RPA Hub|5.1.1|2026-08-07|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|ServiceNow Otto for Sales Automation|1.2.2|2026-10-08|
|ServiceNow Otto for Security Incident Response \(SIR\)|6.6.1|2026-10-08|
|ServiceNow Otto for Security Incident Response Integration Toolkit|1.2.5|2026-08-07|
|ServiceNow Otto for Service Exchange|1.1.13|2026-11-05|
|ServiceNow Otto for Service Quality|2.3.2|2026-10-08|
|ServiceNow Otto for Setup|6.1.1|2026-11-05|
|ServiceNow Otto for Setup Core|5.1.1|2026-11-05|
|ServiceNow Otto for Smart Assessment Engine|23.1.1|2026-10-08|
|ServiceNow Otto for Software Asset Management \(SAM\)|13.0.0|2026-11-05|
|ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)|11.0.2|2026-11-05|
|ServiceNow Otto for Spoke Generation|2.0.1|2026-08-07|
|ServiceNow Otto for Strategic Portfolio Management|9.13.0|2026-11-05|
|ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)|9.0.1|2026-09-10|
|ServiceNow Otto for Talent|1.9.3|2026-10-08|
|ServiceNow Otto for Telecommunications Service Management|2.5.2|2026-11-05|
|ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)|6.0.17|2026-10-08|
|ServiceNow Otto for Third-Party Risk Management|23.1.1|2026-10-08|
|ServiceNow Otto for Threat Intelligence Security Center|2.6.1|2026-09-10|
|ServiceNow Otto for Vault|2.2.2|2026-08-07|
|ServiceNow Otto for Virtual Agent|24.0.4|2026-11-05|
|ServiceNow Otto for Virtual Agent Configurations|19.0.4|2026-11-05|
|ServiceNow Otto for Voice Agents|6.2.4|2026-11-05|
|ServiceNow Otto for WDF|2.3.4|2026-08-07|
|ServiceNow Otto for Workplace Service Delivery \(WSD\)|1.1.20|2026-08-07|
|ServiceNow Otto for Wrap Up|1.0.4|2026-08-07|
|ServiceNow Otto for Zero Copy Connector|2.0.6|2026-08-07|
|ServiceNow Otto in Document Management|4.0.11|2026-09-18|
|SLO - Foundation|2.0.2|2026-09-10|
|SLO - Prime|2.0.0|2026-09-10|
|Software Asset Management AI Advanced|2.8.0|2026-11-05|
|Software Asset Management AI Prime|2.8.0|2026-11-05|
|SOM - Advanced|1.0.1|2026-04-09|
|SOM - Prime|1.0.1|2026-04-09|
|SOM for Manufacturing Advanced|4.0.0|2026-10-08|
|SOM for Manufacturing Prime|4.0.0|2026-10-08|
|SPO - Foundation|2.0.2|2026-11-05|
|SPO - Prime|2.0.2|2026-11-05|
|Standard ticket page summarization|1.3.3|2026-08-07|
|Strategic Portfolio Management - Advanced|1.3.2|2026-11-05|
|Strategic Portfolio Management - Prime|1.2.3|2026-11-05|
|Summarization for Order Management|2.2.4|2026-09-10|
|Task Plan Template AI Agents|2.0.1|2026-09-10|
|Technology Advanced|1.0.14|2026-10-08|
|Technology Foundation|1.0.17|2026-10-08|
|Technology Prime|1.0.14|2026-10-08|
|Telecommunications Advanced|2.5.2|2026-11-05|
|Telecommunications Foundation|2.5.2|2026-11-05|
|Telecommunications Prime|2.5.2|2026-11-05|
|Telecommunications, Media and Technology - Advanced|1.0.13|2026-10-08|
|Telecommunications, Media and Technology - Foundation|1.0.15|2026-10-08|
|Telecommunications, Media and Technology - Prime|1.0.15|2026-10-08|
|Test Generation|4.0.11|2025-12-11|
|Theme Builder AI|1.1.0|2026-05-05|
|Third-party Risk Management Advanced|23.1.0|2026-10-08|
|Third-party Risk Management Prime|23.1.0|2026-11-05|
|Third-party Risk Management Professional Plus|23.1.0|2026-10-08|
|Threat Intelligence Security Center - Advanced|3.3.1|2026-09-10|
|TNI - Advanced|2.3.0|2026-09-10|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|TSOM - Advanced|3.0.5|2026-10-08|
|TSOM - Prime|3.0.5|2026-10-08|
|UI Generation|29.2.14|2026-10-08|
|Voice input for Now Assist|1.5.0|2026-07-09|
|WSD - Advanced|1.0.2|2026-06-16|
|WSD - Foundation|1.0.2|2026-06-16|
|WSD - Prime|1.0.2|2026-06-16|
|Zero Touch Service Desk|3.3.3|2026-10-08|

