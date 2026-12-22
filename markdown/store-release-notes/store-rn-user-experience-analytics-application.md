---
title: Usage Insights application release notes
description: Version history for the Usage Insights application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-user-experience-analytics-application.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 7
breadcrumb: [ServiceNow Store - Platform Analytics version history release notes, ServiceNow Store version history release notes]
---

# Usage Insights application release notes

Version history for the Usage Insights application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 6.5.5 - December 2026**
    -   Fixes:
        -   Dashboard Rendering: Fixed intermittent issues where filters and scorecards failed to load and display values correctly on the Usage Insights dashboard.
        -   Date Filtering: Fixed an issue where the default Yesterday date filter did not work and display the expected data on the widgets when selected.
        -   Usage Insights in Data Visualizations: Fixed an issue where event properties did not load correctly on the Group by configuration when using the Group By configuration on creating multi-dimensional visualizations on the PAR dashboard creation functionality.
        -   Localization and Accessibility: Addressed localization inconsistencies and accessibility issues.
        -   Metric Sorting: Fixed sorting issues affecting the "Percentage of Row" and "Resolutions per Week" metrics.
        -   Funnel Analytics: Corrected inaccurate values when switching between session-based and user-based views.
        -   Page Insights: Fixed metric calculation errors to improve data accuracy.
        -   Retention Analytics: Corrected calculation issues that caused retention values to exceed 100%.
        -   Tables: Fixed incorrect messages displayed when no records were available.
        -   Country Code Display: Fixed an issue where records with empty or missing country codes were incorrectly labelled, ensuring accurate representation of location data.
        -   UI Consistency: Improved wording consistency across the application.
-   **Version 6.5.2 - November 2026**

    Added additional querying support for application, event properties, funnel, retention, Usage Insights MCP features.

-   **Version 6.3.14 - September 2026**

    Fixed the chat provider filter in the Usage Insights dashboard's conversation menu to support all chat providers.

-   **Version 6.4.2 - September 2026**
    -   Page properties support to get granular insights of pages.
    -   Answers business questions like:
        -   How many password-reset requests were submitted by people who visited the password-reset catalog page?
        -   How many comments were added to the knowledge article titled “Usage Insights MCP”?
        -   Which dashboards did people visit last quarter, listed by name?
    -   Page properties are now available across User Experience Analytics. A page property is a named, filterable attribute captured from a page's URL parameters or record metadata on every page view — so pages that previously shared a single page ID \(a dashboard, a knowledge article, a catalog item\) can now be distinguished by the resource a person actually viewed. Page properties behave like event properties wherever properties already appear.
    -   What's new:
        -   Filters now support pages. The filter panel previously surfaced event properties only; you can now select a page and filter by its page properties alongside events.
        -   Page-property distribution in the Properties section. Each page property's value distribution renders as a pie chart, matching how event-property distributions are already shown.
        -   Dedicated page properties in the Pages menu. The Pages menu now includes a dedicated page-properties view, letting you filter by an individual page property.
        -   Page properties in Advanced filters. When you select a page in advanced filters, you can choose that page's properties from a dropdown to refine the query.
        -   Page-property filtering in Funnels. When a funnel step is set to a page, page properties become available for that step, so you can filter the step by page property.
-   **Version 6.3.10 - August 2026**
    -   What's new?
        -   Conversations — A dedicated view of chat activity from chat assistants like Now asisst virtual agent, including total chat users, live agent transfers, and the full sequence of chat events from conversation start to response. Analyze trends over time and drill into any individual conversation.
        -   Cross-application conversion funnels — Build funnels where each step can belong to a different application, so you can follow a user journey as it spans multiple workspaces and portals.
        -   Session-based and user-based funnels — Choose whether steps must complete within one session \(time-to-value\) or across multiple sessions over time \(overall task completion\).
        -   Previous period comparison in conversion funnel — Compare completion rate, step conversion, and transition timing against a prior period. Each metric shows its delta, and a step comparison table breaks down engaged users, sessions, and conversion time side by side — turning a snapshot into an adoption trend.
-   **Version 6.3.9 - July 2026**
    -   What's new?
        -   Conversations — A dedicated view of chat activity from chat assistants like Now asisst virtual agent, including total chat users, live agent transfers, and the full sequence of chat events from conversation start to response. Analyze trends over time and drill into any individual conversation.
        -   Cross-application conversion funnels — Build funnels where each step can belong to a different application, so you can follow a user journey as it spans multiple workspaces and portals.
        -   Session-based and user-based funnels — Choose whether steps must complete within one session \(time-to-value\) or across multiple sessions over time \(overall task completion\).
        -   Previous period comparison in conversion funnel — Compare completion rate, step conversion, and transition timing against a prior period. Each metric shows its delta, and a step comparison table breaks down engaged users, sessions, and conversion time side by side — turning a snapshot into an adoption trend.
-   **Version 6.2.2 - June 2026**
    -   Added AI Native Experience channel with metric support and a dedicated Conversations page.
    -   Custom dashboard creation extended to Zurich customers
    -   Events editing enabled on Zurich
    -   Conversation analytics surfaced for Zurich and Australia; data populates after upgrade to Zurich Patch 9 or Australia Patch 3.
    -   User Experience Analytics dashboard renamed to Usage Insights dashboard on Zurich.
-   **Version 6.1.12 - March 2026**
    -   User Experience Analytics has been renamed to Usage Insights. Usage insights can be accessed via the navigation menu by searching for Usage Insights as opposed to User Experience Analytics.
    -   The Usage Insights dashboard has been updated to meet A11Y accessibility standards. Screen readers, keyboard navigation, and contrast requirements are now fully supported, ensuring the dashboard experience is accessible to all users in compliance with WCAG guidelines.
        -   Tag and create new events, and update event descriptions. Increase the visibility and clarity of your created events
        -   Track events directly in the Usage Insights UI with no coding necessary. Create custom events without code directly in your application.
        -   View funnels you create in Usage Insights directly in Platform Analytics.
        -   Create dashboards for Platform Analytics directly in Usage Insights.
-   **Version 5.1.2 - February 2026**

    Not needed.

-   **Version 5.0.8 - August 2025**
    -   Fixed:
        -   Advanced filters - Delete a saved filter in advanced filters is not working
        -   Events Details Page - if no data \(score cards showing 0, the trends charts load\) the even properties charts keep loading endlessly
        -   Customer are not able to see all the event property values when exporting event property data
    -   Users and Sessions Page
        -   The export icon in the Users and Sessions Breakdown Analysis chart is displaying an orange dot notification icon
        -   User property filters should be available even when MTLS is disabled
        -   Customers are seeing incorrect dates \(often one day earlier\) in trend chart visualizations, leading to inconsistencies with the selected date range filter
        -   Cross-App overview - Usage per application table is loading infinitely
        -   Customers are seeing unselected columns appear in the Events table when an error occurs during column selection
        -   \[UXA Dashboard\]Export in Retention for Average weekly sessions per user and Average time between sessions \| In Pages for Prev Page and Next Page is not working
-   **Version 4.0.22 - July 2025 \(Yokohama\)**
    -   Fix for:
        -   App version filter is throwing error for mobile applications
        -   Customer are not able to see all the event property values when exporting event property data
        -   Customer are not able see Usage Data on the dashboard due to date format issue
        -   Customer is presented with incorrect "Total Page views by users" value on the UXA Dashboard
        -   The exported file from the Session's Page Groupby chart shows inconsistent column names that don't match the labels seen in the dashboard
        -   Customers are seeing unselected columns appear in the Events table when an error occurs during column selection
        -   Exported page names in Pages table are not consistent with display names shown in the UI
        -   Sorting the "Name" column in the Pages table doesn't sort the data as expected
        -   Page names shown in funnel/cohort visualizations are inconsistent with those shown during steps creation
-   **Version 4.0.17 - March 2025**
    -   Changed:
        -   Pages section on NextGen dashboard-&gt;performance:
            -   Grouped by NavigationType of performance data
            -   Message presented on Page Performance Data Graph Since it is not does not support filter by different properties
    -   Fixed:
        -   EventProperty Name will not be displayed when event property is not applicable for given filter - it will present that no data available
        -   Session Analysis breakdown of Hourly Usage
        -   Filters values
-   **Version 4.0.16 - February 2025**

    User Experience Analytics application provides an easy way to monitor usage analytics of your ServiceNow applications.


**Parent Topic:**[ServiceNow Store - Platform Analytics version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-air.md)

