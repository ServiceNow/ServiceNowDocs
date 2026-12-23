---
title: ITSM - Foundation release notes
description: Version history for the ServiceNow ITSM - Foundation application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-itsm-foundation.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 16
breadcrumb: [ServiceNow Store - IT Service Management version history release notes, ServiceNow Store version history release notes]
---

# ITSM - Foundation release notes

Version history for the ServiceNow® ITSM - Foundation application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.4.7 - December 2026**
    -   Changed:
        -   AI agents, agentic workflows, and Now Assist skills ship inactive on new installs.
        -   Problem summarization has default prompt configurations for Gemma 4, Claude Sonnet 4.6, and Gemini 3.5 Flash.
        -   Chat summarization works in any session language, and the "Write with AI" header in chat reply recommendation is translated.
        -   Wrap-up and resolve incident asks the user which knowledge base to use before it creates a knowledge article.
        -   The Change request plans AI agent uses updated instructions, and the Change Readiness Manager agent configuration can be edited.
        -   The Create incident AI agent uses an updated relevance threshold for similar knowledge articles.
        -   AI agent collection skills appear under Platform &gt; Other in AI Skills.
        -   Investigate and resolve ITSM incidents messages are localized. The agent also detects placeholder or too-short descriptions in any language.
    -   Fixed
        -   Problem summarization
            -   The root cause analysis summary no longer repeats the related incident count, and the Closed state prompt includes the originating task.
        -   Requested item summarization includes work notes and comments.
        -   The Generate Release Notes skill keeps its active status after an upgrade.
        -   Activity response generation and resolve modals
            -   The Activity response generation modal closes when you go to another record.
            -   The incident form makes fewer Now Assist server calls when it loads, and the UI16 resolve modal is skipped when resolution fields are already filled.
        -   Insights dashboards
            -   Cluster summaries are relevant, the clustering job runs, and the All chat topics visualization shows data.
            -   The Assign incident to cluster business rule no longer logs errors when the grouping skill is inactive.
            -   The Chats with feedback indicator collects data, because its daily ITSM Conversational Analytics job ships active.
        -   The Suggested steps skill stays visible after an upgrade and is labeled as deprecated.
        -   Change risk explanation ships with the correct truncation strategy.
        -   Triage and categorize ITSM incidents
            -   Service desk agents without the itil role can run the workflow, and application upgrades no longer remove it from the Now Assist panel.
            -   The Link major incident and link problem AI agent runs after Classify service and CI, and a prompt with two incident numbers no longer triages only the first one.
            -   A duplicated workflow keeps the instructions from the base List of steps.
        -   Wrap-up and resolve incident
            -   An invalid duplicate incident number no longer ends the workflow and discards the resolution notes and code that were already approved.
            -   Draft knowledge articles are no longer offered as similar articles, and attaching an article increases its use count.
        -   Investigate and resolve ITSM incidents
            -   The workflow starts in the workspace on upgraded instances, and the agent logs an error if it can't write the plan to the work notes.
        -   Generate post incident reviews
            -   The report no longer shows HTML tags, and its section headings and "No information available." text are translated.
        -   Incident assist no longer mixes languages in a response.
        -   Create incident AI agent in Virtual Agent
            -   The agent returns articles from all knowledge bases and shows the correct error message when it can't create an incident.
        -   Change
            -   Assess quality of a Change Request fetches the change policy, starts the assessment, and no longer shows backend field names.
            -   Generate change request plans starts when it is triggered manually.
            -   Change Admin AI agents install only when Change Admin \(sn\_itsm\_chg\_admin\) is installed, with their role records.
            -   ServiceNow Otto for Setup saves the days of the week on a CAB definition correctly.
        -   Translation fixes added
-   **Version 2.4.4 - November 2026**
    -   Changed:
        -   Now Assist Admins find the Problem Summarization skill off by default.
        -   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
    -   Fixed:
        -   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
        -   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.
-   **Version 2.4.3 - November 2026**
    -   Changed:
        -   Gemini 3.5 Flash and Claude Sonnet 4.6 model updates
        -   Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
        -   Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
        -   Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
        -   Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
        -   The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite.
        -   Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default.
        -   The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default.
        -   The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.
    -   Fixed:
        -   Create incident AI agent in Virtual Agent
        -   The agent now shows a closing message after the user confirms that the issue is resolved.\* Investigate and resolve incidents
        -   The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned "No information found."
        -   Investigate and recommend incident agents no longer fail with "Error while finding catalog items" when other plugins, such as Intelligent Approval, add more records.
        -   Find catalog item AI agent
        -   The agent now generates a response in AI Agent Studio.
        -   Incident classification and triage
        -   The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only.
        -   The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.
        -   Post incident report
        -   Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.
        -   Change outage assistant AI agent
        -   The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy.
        -   When a date is ambiguous, the agent now asks the user to confirm the day and month.
        -   Suggest configuration items for a change request workflow
        -   The Configuration Item Suggestion no longer shows tags.
        -   Flow Designer
        -   The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.\* Resolve modal in Service Operations Workspace
        -   Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.
        -   AI Search Assist for incident record producers
        -   AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used.
        -   It now uses the search profile configured for the record producer when one is set.
        -   Translation fixes added
-   **Version 2.4.2 - October 2026**
    -   New
        -   Incident Analyzer
            -   An agentic capability that automatically investigates new incidents and writes a summary to the incident work notes.
            -   The summary covers:
                -   What happened and the likely cause, with supporting evidence.
                -   Who to contact and proposed assignment groups.
                -   Potentially responsible CIs and changes.
                -   Related active and historical incidents, events and alerts.
                -   Investigation gaps.
            -   Ships inactive. Admins can activate it and configure trigger conditions, with P1 and P2 incidents as the default scope.
            -   Sections are left out when the underlying data is not available on the instance, such as Major Incident Management or event and alert tables.
            -   Each run consumes 4 assists.
    -   Changed
        -   Create and Edit Knowledge in the AI-native fulfiller experience
            -   Create Knowledge and Edit Knowledge are now compatible with UI 26.
            -   Fulfillers working incidents and requests in this experience can create and update knowledge articles without leaving it.
        -   Gemma 4 model support and Now LLM deprecation
            -   Gemma 4 26B-A4B is now a supported ServiceNow-hosted model for Now Assist for ITSM skills and agents, including self-hosted deployments.
            -   Gemma 4 is not set as the default model.
            -   Gemma 4 replaces GPT-OSS for Guardian moderation. By default:
                -   Guardian is on in logging-only mode for agents and conversations.
                -   Guardian is on in blocking mode for skills.
            -   The Now LLM models Apriel and GPT-OSS are deprecated and will not receive long-term support.
    -   Fixed
        -   Investigate and resolve ITSM incidents workflow
            -   The workflow now runs after being duplicated to a subdomain with global scope.
            -   Runs no longer end in a Terminated state.
            -   The workflow no longer fails with a generic error asking the user to try again later.
            -   The work notes tool no longer updates the wrong incident when duplicate incident numbers exist.
            -   Output no longer leaves information out with certain model configurations. This affected Dutch, French, Portuguese \(Brazil\), Spanish, Japanese, Italian, and German.
            -   Workflow instructions now reference the same AI agent that is configured in the workflow.
        -   Incident classification and triage
            -   The Classify service and CI AI agent no longer overwrites a populated Service, Service offering, or Configuration item field on an incident.
                -   This includes cases where the agent could not read the referenced record.
            -   The out-of-box Triage and Categorize agentic workflow no longer occasionally asks the user for input.
        -   Requested Item Summarization
            -   Summaries now match the requested item being viewed.
            -   Summaries are no longer empty when the session language is Portuguese \(Brazil\) and Now LLM is in use.
        -   Incident record experience
            -   The Assign button in the Record Information panel in Service Operations Workspace now generates hyperlinks in its output.
            -   The Now Assist modal now reflects the Assigned to field's mandatory state after a UI policy makes the field optional.
                -   Previously this blocked saving the form in Service Operations Workspace.
                -   Previously the mandatory state was shown inconsistently in the native UI.
            -   Bullet-point formatting in work notes no longer breaks when a field such as Assignment group is changed and the record is saved.
            -   Incident Assist agentic workflow options now display in Japanese when the user's language is set to Japanese.
            -   Post Incident Report generation now responds faster.
-   **Version 2.3.3 - August 2026**
    -   New: Employees creating a ticket in Service Portal now see an AI-generated suggestion — drawn from relevant knowledge articles and catalog items — before they submit, based on the ticket description and their hardware, location, and department.
    -   Changed:
        -   Now Assist, Moveworks, and "AI Experience" branding has been renamed to ServiceNow Otto across in-product labels, icons, tooltips, and documentation.
        -   Incident Managers can now drill from any indicator on the Insights and Opportunities dashboard directly into the underlying incident records without losing their place on the dashboard.
        -   The employee consent experience for remedial actions is more consistent and accurate: duplicate requests are no longer triggered for already-approved or declined actions, and messaging now notes when a device needs to stay online.
    -   Fixed:
        -   Fixed an issue where the summarize capability could produce an irrelevant summary on requested items with many related records.
        -   Corrected a remaining reference to the previous Now Assist branding that had been missed during the ServiceNow Otto rename.
        -   Fixed an issue on the Insights and Opportunities dashboard where assigning an incident to a cluster could fail and prevent clustering from completing.
        -   Fixed an issue where the incident investigation and resolution workflow could fail with an "incident search/read service unavailable" error.
        -   Fixed an issue where the knowledge-article search filters used by the Create Incident AI agent were not being applied correctly.
        -   Improved the error message shown for the Resolution Notes generation skill when the "display in product desktop" setting is turned off
        -   Fixed an issue where built-in ITSM AI agents were unintentionally discoverable and visible within the Now Assist Platform
        -   Fixed an issue where a required role was missing from the Link Major Incident agent's flow, which could prevent the agent from working as expected for some users
        -   Fixed an issue where the Triage and Categorize AI agent could assign an irrelevant, caller-owned device as the configuration item when the matched service offering had no related configuration items of its own
    -   Removed: No items removed in this release
-   **Version 2.2.6 - August 2026**
    -   New: Employees creating a ticket in Service Portal now see an AI-generated suggestion — drawn from relevant knowledge articles and catalog items — before they submit, based on the ticket description and their hardware, location, and department.
    -   Changed:
        -   Now Assist, Moveworks, and "AI Experience" branding has been renamed to ServiceNow Otto across in-product labels, icons, tooltips, and documentation.
        -   Incident Managers can now drill from any indicator on the Insights and Opportunities dashboard directly into the underlying incident records without losing their place on the dashboard.
        -   The employee consent experience for remedial actions is more consistent and accurate: duplicate requests are no longer triggered for already-approved or declined actions, and messaging now notes when a device needs to stay online.
    -   Fixed:
        -   Fixed an issue where the summarize capability could produce an irrelevant summary on requested items with many related records.
        -   Corrected a remaining reference to the previous Now Assist branding that had been missed during the ServiceNow Otto rename.
        -   Fixed an issue on the Insights and Opportunities dashboard where assigning an incident to a cluster could fail and prevent clustering from completing.
        -   Fixed an issue where the incident investigation and resolution workflow could fail with an "incident search/read service unavailable" error.
        -   Fixed an issue where the knowledge-article search filters used by the Create Incident AI agent were not being applied correctly.
        -   Improved the error message shown for the Resolution Notes generation skill when the "display in product desktop" setting is turned off
        -   Fixed an issue where built-in ITSM AI agents were unintentionally discoverable and visible within the Now Assist Platform
        -   Fixed an issue where a required role was missing from the Link Major Incident agent's flow, which could prevent the agent from working as expected for some users
        -   Fixed an issue where the Triage and Categorize AI agent could assign an irrelevant, caller-owned device as the configuration item when the matched service offering had no related configuration items of its own
    -   Removed: No items removed in this release
-   **Version 2.1.4 - August 2026 \(Zurich\)**
    -   New: Employees creating a ticket in Service Portal now see an AI-generated suggestion — drawn from relevant knowledge articles and catalog items — before they submit, based on the ticket description and their hardware, location, and department.
    -   Changed:
        -   Now Assist, Moveworks, and "AI Experience" branding has been renamed to ServiceNow Otto across in-product labels, icons, tooltips, and documentation.
        -   Incident Managers can now drill from any indicator on the Insights and Opportunities dashboard directly into the underlying incident records without losing their place on the dashboard.
        -   The employee consent experience for remedial actions is more consistent and accurate: duplicate requests are no longer triggered for already-approved or declined actions, and messaging now notes when a device needs to stay online.
    -   Fixed:
        -   Fixed an issue where the summarize capability could produce an irrelevant summary on requested items with many related records.
        -   Corrected a remaining reference to the previous Now Assist branding that had been missed during the ServiceNow Otto rename.
        -   Fixed an issue on the Insights and Opportunities dashboard where assigning an incident to a cluster could fail and prevent clustering from completing.
        -   Fixed an issue where the incident investigation and resolution workflow could fail with an "incident search/read service unavailable" error.
        -   Fixed an issue where the knowledge-article search filters used by the Create Incident AI agent were not being applied correctly.
        -   Improved the error message shown for the Resolution Notes generation skill when the "display in product desktop" setting is turned off
        -   Fixed an issue where built-in ITSM AI agents were unintentionally discoverable and visible within the Now Assist Platform
        -   Fixed an issue where a required role was missing from the Link Major Incident agent's flow, which could prevent the agent from working as expected for some users
        -   Fixed an issue where the Triage and Categorize AI agent could assign an irrelevant, caller-owned device as the configuration item when the matched service offering had no related configuration items of its own
    -   Removed: No items removed in this release
-   **Version 2.1.2 - July 2026 \(Zurich\)**

    No release notes.

-   **Version 1.3.1 - July 2026 \(Zurich\)**

    No release notes.

-   **Version 2.2.3 - July 2026**
    -   New: In-form ticket deflection in Service Portal — An AI pipeline embedded in the ticket-creation form classifies intent, enriches context, retrieves knowledge, and suggests a resolution before a ticket is submitted.
    -   Changed:
        -   Conversational Analytics dashboard \(Phase 2\) — Adds a topic detail page, Now Assist Data Explorer integration, standardized visualizations, and improved topics tables.
        -   Default model change — Now LLM is no longer the default model for ITSM skills and agents; each now defaults to an optimal small third-party model \(large third-party models require approval\).
-   **Version 2.0.3 - June 2026**
    -   New: A new manager dashboard experience aggregates all incidents under a manager responsibility and organizes them into issue-based clusters. The dashboard provides high-level health metrics with drill-down into cluster-specific views, giving incident managers a consolidated and actionable view of incident health and emerging problem areas in a single interface.
    -   Changed:
        -   The Create Incident AI Agent has been migrated to a Hierarchical Agent model, resolving hallucination and rendering issues on NextWave and removing the VA dependency.
        -   The Create Incident AI Agent has been updated for full NextWave off-glide orchestrator compatibility, resolving functional deviation issues from GA readiness testing.
    -   Fixed:
        -   Platform skills not appearing in the Now Assist Skills admin panel \(even with ignoreFulfillerSubscriptionCheck enabled\) have been resolved.
        -   Display and interaction issues in the Recommended Actions panel have been resolved: misaligned loading indicator, non-functional search icon, footer-obscured filters, and incorrect cursor on non-clickable content.
    -   Removed: Suggested Steps has been deprecated and removed. Customers should transition to AI-driven recommendations in Now Assist for ITSM.
-   **Version 1.0.8 - June 2026**

    Defect fixes and plugin upgrade issue fixed.

-   **Version 1.1.4 - May 2026**

    No functional changes in this release. Version incremented to align with the platform release cadence.

-   **Version 1.0.5 - May 2026 \(Zurich, Australia\)**
    -   New:
        -   Incident Assist Agentic Workflow -New conversational experience for incident investigation. Incident Assist is capable of answering context-based queries by accessing multiple related tables \(incident, change, problem, SLA, CI, outage\) through NAP
        -   Generate summaries of Request Management records - Summarization skills for Requests, Requested Items, and Catalog tasks in both Core UI and Service Operations Workspace
        -   Activity Response Generation for Requests - Activity response generation skills for Requests and Requested Items in both Core UI and Service Operations Workspace
-   **Version 1.0.3 - April 2026**

    Foundation is the entry point into ServiceNow's AI-native ITSM experience, designed to give requesters faster answers and fulfillers a head start on every case. It delivers out-of-the-box GenAI skills and AI Agents that help your team work smarter — not replace them. On the requester side, Moveworks deflects requests at the point of ask before anything reaches the service desk, surfacing answers from 25K+ indexed knowledge articles and resolving requests through natural language across Slack, Teams, and web. On the fulfiller side, Now Assist speeds up resolution from the moment a case is created — summarizing incidents so agents start with full context, and cutting triage time with AI that suggests next steps and routes work automatically. Core capabilities include summarization, pattern recognition, categorization, and task-based assistance.


**Parent Topic:**[ServiceNow Store - IT Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-itsm.md)

