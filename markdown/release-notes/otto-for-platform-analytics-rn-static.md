---
title: ServiceNow Otto for Platform Analytics Release Notes
description: ServiceNow Otto for Platform Analytics consists of several skills and applications that let you generate and work with Platform Analytics objects through generative AI. These skills let you analyze your business data through conversational interactions, without a technical knowledge of Platform Analytics.Get query responses that match your organization's terminology.Query information that is available in formula indicators, not only in automated indicators and tables.Support returns for ACL Assessments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/otto-for-platform-analytics-rn-static.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Platform Analytics release notes, Product release notes]
---

# ServiceNow Otto for Platform Analytics Release Notes

ServiceNow Otto® for Platform Analytics consists of several skills and applications that let you generate and work with Platform Analytics objects through generative AI. These skills let you analyze your business data through conversational interactions, without a technical knowledge of Platform Analytics.

## About ServiceNow Otto for Platform Analytics

-   Generate and export Platform Analytics artifacts from conversational interactions in the ServiceNow Otto® panel.
-   Benefit from a single, smooth experience in asking questions across all ServiceNow Otto® for Platform Analytics skills, and other applications that incorporate Platform Analytics and AI, through a shared backend.

See [ServiceNow Otto for Platform Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/now-assist-platform-analytics.md) for more information.

## Activation and other requirements

-   **Activation information**

    AI Data Explorer is available from the ServiceNow Store.

    Query Generation, Analytics Generation, and the dashboard and data visualization export skill are installed with Generative AI Controller, which is included as a dependency of all ServiceNow Otto applications.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

    After installation, activate the relevant skills. For more information, see the relevant Configure topics under [ServiceNow Otto for Platform Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/now-assist-platform-analytics.md).


**Parent Topic:**[Platform Analytics release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/analytics-intel-report-rn-landing.md)

## December 2026 AI Data Explorer, Dashboard Summary, and Query Generation release notes

Get query responses that match your organization's terminology.

### What's changed

-   **[Query Generation uses NLQ Synonyms to resolve entities and dimensions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-nlq-synonym.md)**

    Because you might use terminology in your queries that does not match platform metadata, Query Generation now untilizes NLQ Synonyms to resolve entities and dimensions. The application continues to use platform metadata and existing rules. A Platform or NLQ administrator can add synonyms to the list.

-   **[AI Data Explorer skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/activate-aide-explorer.md) and [Dashboard Summary skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/dashboard-summary-skill.md) are no longer active by default**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).

-   **[Query Generation skills hidden](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/configuring-query-generation.md)**

    Query Generation skills are activated by default. The skills are not available in the AI Admin Hub. As a consequence, Query Generation uses the model provider that is set for the instance. You can no longer set a provider for the skill group or for individual Query Generation skills.

    If you disable Query Generation skills in AI Admin Hub before the December release, you can no longer enable them there because the skills are hidden. To enable the skills, contact support and ask them to update the associated metadata records.


## October 2026 AI Data Explorer release notes

Query information that is available in formula indicators, not only in automated indicators and tables.

### What's changed

-   **[Query formula indicator scores](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/indicator-vs-table-data-source-selection.md)**

    In AI Data Explorer, your queries can now reference information from indicator formulas, such as "What percentage of open incidents are Priority 1?"

-   **[Improved overview pages for skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/activate-aide-explorer.md)**

    When you view details from the tile of an AI skill in AI Admin Hub, you now get more information:

    -   A more detailed description of the skill
    -   Key benefits of the skill
    -   Required and recommended skills to go with the skill

## Brazil Patch 2 Platform Analytics release notes

Support returns for ACL Assessments.

### What's changed

-   **[ACL Assessment for Data Visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/report-view-acl-dashboard.md)**

    The ACL Assessment for Reports that was removed in Australia Patch 4 is back with support for Platform Analytics data visualizations. It also scans data source conditions for restricted fields.


### Plugin information

-   **Renamed or changed plugins**

    ACL Assessment for Data Visualizations \(sn\_report\_acl\): Scans data visualizations and Core UI reports for attempts to view content that were blocked by report\_view or read ACL rules.


