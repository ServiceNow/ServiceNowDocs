---
title: LEAP release notes
description: The ServiceNow LEAP application uses AI driven insights to create standard and dynamic playbooks for quick incident resolution management. See the following sections for release notes by version.This release of LEAP includes automation projects, a modal to select knowledge base article locations, and an improved LEAP value dashboard. LEAP skills are now accessible to external clients through MCP tools.This release of LEAP includes new 3P LLM model support.This release of LEAP turns off AI assets by default and requires consent before they are turned on.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/leap-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [ITOM Visibility release notes, IT Operations Management release notes, Product release notes]
---

# LEAP release notes

The ServiceNow® LEAP application uses AI driven insights to create standard and dynamic playbooks for quick incident resolution management. See the following sections for release notes by version.

## About LEAP

-   Drive incident resolution to measure the time to resolve incidents and enhance performance.
-   Promote automation culture by interpreting existing data and automating records.
-   Optimize resource allocation by identifying and prioritizing high impact areas.
-   Integrate with Red Hat Ansible to map resolution steps with Ansible playbooks and help in incident resolution for L1 agents.
-   Automate knowledge base article creation to help L1 agent in faster resolution of similar incidents.

See [Exploring LEAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/exploring-aiops-leap.md) for more information.

## Activation and other requirements

**Note:** LEAP is available in the ServiceNow Store. For details, see the following activation information.

-   **Activation information**

    Install LEAP by requesting ServiceNow Otto for ITOM from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html). After installation, activate the skill from Workspaces &gt; LEAP &gt; Admin &gt; AI Admin Hub &gt; AI Skills &gt; Platform &gt; LEAP. For details, see [Activate LEAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/activate-aiops-leap.md).

-   **Additional requirements**

    You should have the following dependencies installed:

    -   ServiceNow Otto for Platform
    -   ServiceNow Otto for Creator

**Parent Topic:**[ITOM Visibility release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/itom-visibility-rn.md)

## Version 4.3.0

This release of LEAP includes automation projects, a modal to select knowledge base article locations, and an improved LEAP value dashboard. LEAP skills are now accessible to external clients through MCP tools.

### What's new

-   **[Multi-taxonomy automation projects](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/automation-projects-leap.md)**

    LEAP can be configured to ingest and analyze incidents from multiple taxonomies to produce clusters and automation opportunities for all configured taxonomies. Existing single-taxonomy deployments are unaffected. Multi-taxonomy can be configured by admins using LEAP Properties.

-   **[Generate LEAP knowledge base articles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/generate-aiops-leap-knowledge-base.md)**

    When creating a KB article from a LEAP automation opportunity, users are prompted to select a knowledge base and category before the article is published, with the author field and article metadata auto-populated from the opportunity record. Admins can configure an list of eligible knowledge bases in LEAP Properties to control which options appear in the modal.

-   **[LEAP MCP Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/aiops-leap-mcp-server-overview.md)**

    LEAP skills are now accessible to external clients through MCP tools, enabling integration with third-party systems and workflows.


### What's changed

-   **[Hide archived automation opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/automation-opportunities.md)**

    Automation opportunities \(AOs\) from an earlier GAF \(Global Automation Framework\) run are now hidden by default. Previously, old AOs with resolution steps remained visible in the workspace after remapping. It was difficult to distinguish actionable AOs from old ones. After a GAF re-run, the old AOs are archived and no longer appear on the homepage. The artifacts of archived AOs are mapped to relevant new AOs.

-   **[LEAP value dashboard expansion](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/understand-the-aiops-leap-value-dashboard.md)**

    The LEAP value dashboard now surfaces metrics for all automation outcome types along with existing playbook data. New sections display Ansible execution counts, agent-hours saved, and top playbooks by tickets resolved, KB article creation counts and top contributing clusters, and problem record \(PRB\) creation counts and top clusters. A summary at the top of the dashboard breaks total automation activity and savings attribution by outcome type such as LEAP playbooks, Ansible playbooks, KB articles, and PRBs, each with a trend indicator. The dashboard also displays ServiceNow Otto consumption data to track the consumed per action.


### What's deprecated or removed

The Now LLM Service is no longer the default model provider for new or inactive AI assets. A third-party LLM is now selected by default, while existing configurations using the Now LLM Service continue unchanged. The Now LLM Service is still available for manual selection.

## 4.4.0

This release of LEAP includes new 3P LLM model support.

### What's new

-   ****

    This release of LEAP supports Gemma 4 26B A4B IT as a new Now LLM model. This is the default model within Now LLM's model pool for all skills.

    Admins can enable and configure 3P model support and users can utilize expanded GenAI model catalog capabilities as required.


### What's changed

-   **Now LLM models**

    Now LLM \(llmgenericlargev2, llmgenericlargev2-lts, llmgenericsmall\_v2-lts\) Gemini large, Gemini small, and Claude Sonnet 4.5 models have been retired and are no longer available in the model catalog. Gemini-3.5-flash and Claude Sonnet 4.6 remains as replacements.


## 4.4.3

This release of LEAP turns off AI assets by default and requires consent before they are turned on.

### What's new

-   **[AI assets turned off by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/leap-ai-agent.md)**

    Starting with the December 2026 release, all AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade.


### What's changed

-   **[AI assets prompt for upgraded instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/activate-aiops-leap.md)**

    After you upgrade an instance that already has the LEAP Installer activated, LEAP AI assets are off until a user with the leap admin role gives consent. On the LEAP home page, select **Activate AI assets button** to turn on the AI assets.

-   **[LEAP Installer activation turns on LEAP AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/activate-aiops-leap.md)**

    Activating the LEAP Installer skill turns on all LEAP AI capabilities.

-   **[Consent to start analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/start-automation-project-job.md)**

    When you start analysis on an Automation Project other than the Default project, the Start analysis dialog box asks for your consent to clone and activate the required AI skills for that project. The Start analysis button is available only when you provide the consent. Start analysis and Restart don't run unless the LEAP Installer skill is active.


