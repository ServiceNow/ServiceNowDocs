---
title: AI Data Explorer release notes
description: Version history for the ServiceNow AI Data Explorer application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-ai-data-explorer.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - Platform Analytics version history release notes, ServiceNow Store version history release notes]
---

# AI Data Explorer release notes

Version history for the ServiceNow® AI Data Explorer application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 5.3.9 - December 2026**
    -   New:
        -   Agentic mode: AI Data Explorer can now work agentically — instead of a single query-response pass, it can break down complex analytical questions into multiple steps, pull in additional context as needed, and iterate on its own results before returning an answer. This means better handling of multi-part or ambiguous questions where a one-shot query wouldn't get you the full picture.
        -   Added support for formula indicators in AI Data Explorer.
    -   Changed:
        -   Text editor usability improvements.
        -   Skill configuration pages now show skill description, benefits, and dependencies.
    -   Fixed:
        -   Fixed an issue preventing editing of AI Data Explorer skills in child domains.
        -   Fixed an issue where pressing Enter with no text change while editing a query would still send the query and return an error.
-   **Version 5.2.14 - November 2026**
    -   Fixed:
        -   Edit Sources modal improvements:
            -   Fixed an issue where the formula indicators breakdown selector did not show the “is one of” operator.
            -   Fixed an issue where View source showed the metric as Count when the chart was calculating an Average.
            -   Fixed an issue where the Edit Sources filter showed a relative date window that was recalculated each time it was opened. The filter now matches the window used to generate the answer.
        -   Add to exploration flow:
            -   Fixed an issue where Add to exploration did not add items when started from a classic list.
            -   Fixed an issue where Add to exploration did not add items to an exploration that was open in a different browser tab.
        -   Fixed an issue where AI Data Explorer skills appeared disabled in a child domain after the skill was edited there.
        -   Fixed an issue where the chart resize handle was unresponsive on a newly rendered chart until the page was refreshed.
        -   Fixed an issue where the Additional insights section displayed “undefined” when insights could not be generated. The section is now hidden in that case.
-   **Version 5.2.7 - September 2026**

    Fixed: Action recommendations in AI Data Explorer no longer get incorrectly blocked when triggered.

-   **Version 5.2.6 - August 2026**
    -   Changed:
        -   UI improvements for data source view information
        -   Otto rebranding for AI Data Explorer experience
        -   AI Data Explorer skills made compatible with Default activation of Out-of-box skills in Now Assist Admin Console
-   **Version 5.1.6 - July 2026**

    New: Delivered support for automated indicators in AI Data Explorer. You can ask questions or add to AI Data Explorer any data visualization based on an automated indicator.

-   **Version 5.0.8 - June 2026**
    -   Improved keyboard navigation in explorations:
        -   Navigate explorations fully via keyboard, including text and action buttons.
        -   Move up/down buttons have been added under the drag-and-drop icon.
    -   The data visualization sparkle icon is no longer shown for data sources in a non-supported secure scope.
-   **Version 4.1.5 - May 2026**
    -   Added support for exploration of data from secure scopes
    -   Enhanced query generation capabilities such as:
        -   Support for global OR conditions
        -   Improved filtering on class field of CMDB tables \(support for InstanceOf operator\)
        -   Added ability to filter by sys\_created\_by/sys\_updated\_by fields
        -   Semantic segment tuning improvements \(ability to disable specific segment types\)
    -   Administration enhancements:
        -   Added module for AI Data Explorer logs \(includes error and performance logs\)
        -   Added module for workspace configuration for AI Data Explorer
-   **Version 4.0.5 - March 2026**
    -   New: Action recommendations skill added - allows you to instantly generate action recommendation base on exploration goal and content.
    -   Changed:
        -   All AI Data explorer skills are enabled by default upon plugin activation. Customer can deactivate skills if required.
        -   Minor usability and UI improvements
-   **Version 3.0.14 - March 2026**
    -   Added Compatibility with Australia release
        -   AI Data Explorer application to allow users to ask questions in natural language and see them turned into documented insights and visualizations.
        -   Easily edit or add your own insights and organize findings
        -   Suggested and open prompt followup questions
        -   Allow users to ask questions directly from the context of the application: any data visualization \(Next Experience\) or list \(Next Experience  or CoreUI\)
        -   Allow users to share explorations with other users with view and edit rights
        -   Real time collaboration
        -   Email notifications when a user is tagged or has an exploration shared with them
        -   Summarize explorations with help of AI
        -   Refine texts in exploration with the help of AI \(change tone, shorten, elaborate etc\)
        -   Advanced analysis options with record level analysis and extended analysis mode. New option bring you beyond just simple answers based in data visualization, and bringing to the user insights that are hidden in data to help make analysis more efficient.
        -   Support more data sources:
            -   Workflow data fabric: allows you analyse data that are not stored in ServiceNow instance
            -   Database views: allow answer more complex questions that requires join of the tables
        -   Allow save charts to a dashboard
        -   Duplication of the content and explorations
        -   Extended support for multi-table queries: related list conditions and subqueries
-   **Version 1.12.6 - January 2026**

    AI Data Explorer is an AI-powered exploration tool that helps business users seamlessly explore data, document findings, and collaborate on insights to drive data-informed decisions more effectively.


**Parent Topic:**[ServiceNow Store - Platform Analytics version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-air.md)

