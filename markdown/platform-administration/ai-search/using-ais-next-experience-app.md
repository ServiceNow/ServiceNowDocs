---
title: Using global search with AI Search for Next Experience
description: Global search enables you to search multiple record types at once from the Next Experience Unified Navigation search field. You can switch between global search results and results from workspace applications that you have access to.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/ai-search/using-ais-next-experience-app.html
release: australia
product: AI Search
classification: ai-search
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 11
breadcrumb: [AI Search for Next Experience, ServiceNow Store applications and integrations, AI Search, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# Using global search with AI Search for Next Experience

Global search enables you to search multiple record types at once from the Next Experience Unified Navigation search field. You can switch between global search results and results from workspace applications that you have access to.

## Search in the Unified Navigation search field

To use global search, enter your search query in the Unified Navigation search field, then select **View all results for "&lt;search-query&gt;"** or press Enter.

\[Omitted image "pol-nav-global-search.png"\] Alt text: Unified Navigation search field.

\[Omitted image "unified-nav-ai-search-terms.png"\] Alt text: Unified Navigation search field with search terms entered, showing the View results link.

The search results page displays a list of previews for records that match your search query. You can open any search result record in a new browser tab by selecting its preview in the list. Your search remains open in your original browser tab, so you can return to it and refine it.

**Note:** Administrators and AI Search administrators can configure search results to open in the same browser tab as the search. This configuration can be specified at the global level, for an individual search application, or for an individual search result type. For details on the available configuration options, see these topics:

-   **Global setting \(changes default behavior for all applications and search result types\)**

    [Specify which browser tab to open Genius Result and search result links in by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/specify-link-browser-tab-global.md)

-   **Individual application setting \(overrides default setting for a single search application\)**

    [Specify which browser tab to open a search application's search result links in](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/specify-link-browser-tab-search-application.md)

-   **Individual search result type \(overrides default and application settings for a single search result type\)**

    [Configure EVAM display settings for search results in AI Search applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/configure-search-result-card-opts.md)


\[Omitted image "unified-nav-ai-search-results.png"\] Alt text: Global search results page showing search results for a service desk search query.

**Note:** When you search with a search query, the system only displays results for records included in the AI Search index. Search queries won't match records that have never been indexed or records that have been purged from the index by a retention policy. AI Search administrators can configure indexing and retention policy settings. For details on these settings, see [Indexing content from AI Search indexed sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/indexing-content-ais.md) and [Indexed source retention policies and filter conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/retention-policies-conditions-ais.md).

AI Search administrators can customize the index fields displayed on search result previews. For details, see the customization section found in this topic.

## Narrow your search by source on the search results page

You can narrow your search to display only results from a particular search source. When you select one or more of the search results page's source facet bucket options, the page shows only those matching records that come from the selected sources. To return to viewing matching records from all sources, clear the selected source facet bucket options or select **Clear** in the Sources list.

\[Omitted image "unified-nav-ai-search-source-facet-buckets.png"\] Alt text: Detail of global search results page with Incident source facet bucket option selected, showing only incident search results.

AI Search administrators can configure display settings for source facet buckets. For details, see [Configure source facet buckets in an AI Search application configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/config-nav-tabs-ais.md).

## Narrow your search by field value on the search results page

After you select one or more source facet buckets, you may see a Filters list. Each facet filter in this list indicates a field from your selected search source\(s\). The filter displays the field's values that are found on one or more of your currently displayed search result records. When you select a facet filter value, your search narrows to show only those matching records that include the specified field value.

For example, suppose you select the **Incident** source facet bucket to view only Incident records that match your search query. The Filters list appears, displaying facet filters for Incident fields such as **Priority**, **State**, **Category**, and **Assignment Group**. Selecting the **In Progress** value from the **State** facet filter narrows your search to show only matching records for Incidents that are in progress.

\[Omitted image "unified-nav-ai-search-facets.png"\] Alt text: Detail of global search results page with Incidents source facet bucket and State: In Progress facet bucket selected and filters list showing additional facet filter options.

To remove an applied facet filter, select **Clear** by the facet field name, or **Clear all** to remove all applied filters at once. You can hide the Filters list by selecting **Hide filters**.

AI Search administrators can define facets in search application configurations. For details, see [Create a facet in an AI Search application configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/create-facet-ais.md).

In the base system, facets don't appear in the Filters list until you select a source facet bucket. Administrators can override this behavior and show all available facets in the Filters list by creating a **glide.ui.ais.show\_all\_facets** system property record and setting its value to **true**. For more details on this system property, see [AI Search for Next Experience properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/ai-search-next-experience-properties.md).

The Filters list defaults to displaying a count of matching search results for each facet bucket. Search administrators can configure this behavior in search application configurations. To learn more about result counts for facets, see [Show search result counts for facets on the results page for a search application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/display-result-counts-ais.md).

## Sort your search results

By default, AI Search displays the most relevant search results first. To change the display order for records on the search results page, select a sort option from the sort menu.

\[Omitted image "unified-nav-ai-search-sort-results.png"\] Alt text: Detail of global search results page with search results sort order menu highlighted.

AI Search administrators can configure search result sort options. For details, see [Search result sort options in AI Search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/sort-options-srch-app-cfg-ais.md).

## Return to your starting point from the search results page

To return to the page where you initiated your search, select the link with a left arrow that appears on the search results page. The title of this link indicates the page it returns you to. For example, if you searched from the Home page, the link text would be **Home**, but if you searched from the Dashboards page, the link text would be **Dashboards Overview**.

\[Omitted image "unified-nav-ai-search-return-link.png"\] Alt text: Detail of global search results page with Dashboards Overview return link highlighted.

## Search suggestions in the Unified Navigation search field

AI Search displays auto-complete suggestions to help you get directly to the results you need. Suggestions may include recent search queries, recently viewed search results, or search queries or results that match the terms you're typing into the search field.

Some suggestion types appear when you initially select the search field.

\[Omitted image "unified-nav-ai-search-suggs-click.png"\] Alt text: Unified Navigation search field showing Recent Searches auto-complete suggestions.

Other suggestion types appear when you begin typing your search query into the search field.

\[Omitted image "unified-nav-ai-search-suggs-type.png"\] Alt text: Unified Navigation search field showing Suggested Queries and Suggested Results auto-complete suggestions.

AI Search administrators can configure auto-complete suggestions. For details, see [Auto-complete suggestions in AI Search applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/auto-complete-ais.md).

## Search for a specific record using Exact Match

Enter a record number into the Unified Navigation search field but don't press Enter or select **View results**. The search field displays a preview of the record with an **Exact Match** tag. Select the preview to go directly to the matching record, bypassing the search results page.

\[Omitted image "unified-nav-ai-search-exact-match.png"\] Alt text: Global search field displaying exact match record preview.

**Note:** When you search for a record by number, the system displays the matching record regardless of whether it's included in the AI Search index or not.

Exact matching returns results from tables with a prefix defined in the Number \[sys\_number\] table. If the search includes a single term that starts with the table's prefix, AI Search returns an exact match result from the table if one exists. As an example, searching for the single term `INC3263827` returns an exact match from the Incident \[incident\] table. This occurs because the search term starts with the INC prefix defined for the table.

If more than one record has a **Number** field value that exactly matches your search, AI Search displays the first exact match. An informational message reports the total number of exact matches and provides links to the other exact matches.

Search administrators can override the default exact match behavior by configuring custom search matchers. For details on this procedure, see [Create a custom search matcher for global search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/create-search-matcher-ais.md).

## View results for your search in an available workspace application

If you have access to search in workspace applications, an arrow appears at the right of the Unified Navigation search field after you search. Select this arrow to switch between search results in global search and search results in your workspace applications.

\[Omitted image "pol-search-context.png"\] Alt text: Global search field displaying search context menu.

As an example, if **CSM/FSM Configurable Workspace** appears in the context menu, you can select it to view results for your search in CSM/FSM Configurable Workspace.

Exact matches open in the selected workspace application. For example, if you selected **CSM/FSM Configurable Workspace**, entered a record number, and selected the record preview in the search results, the record would open in CSM/FSM Configurable Workspace.

Only workspaces that you have access to appear in the context menu.

## Customize display fields for your search result previews

Search result previews display a default set of AI Search index fields. If you have the ais\_admin role, you can customize the set of index fields a search result preview displays by modifying its EVAM view configuration. For information on EVAM view configurations, see [Entity View Action Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/exploring-entity-view-action-mapper.md).

When customizing a search result preview's EVAM view configuration, you can reference the AI Search index fields that exist on the previewed search result. To add a new AI Search index field to search results from an indexed source, define a **map\_to** field setting. This field setting populates the index field on each affected search result with the value of a field you specify from the search result's source record or document. For an overview of mapping source fields to AI Search index fields, see [Field settings for AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/field-settings-ais.md). To create a new **map\_to** field setting for one of your indexed sources, see [Create a field setting for an AI Search indexed source](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/create-field-setting-ais.md).

## ServiceNow Otto® for Virtual Agent enhanced chat entry point

If ServiceNow Otto for Virtual Agent enhanced chat is activated in the ServiceNow Otto panel, the search field in global and workspace search displays a search icon and `Search or ask ServiceNow Otto®` placeholder text. When you enter search terms, the search field displays ServiceNow Otto suggestions. Selecting a ServiceNow Otto suggestion takes you to enhanced chat in the dynamic window.

**Note:**

To see this enhanced chat entry point behavior, your instance must satisfy all of the following conditions:

-   [ServiceNow Otto for AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/now-assist-ais.md) is installed.
-   Enhanced chat is activated via the ServiceNow Otto panel. For details on activating enhanced chat, see [Activate ServiceNow Otto panel enhanced chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/now-assist-panel-enhanced-activate.md).

If these conditions aren't satisfied, the search field in global and workspace search doesn't display the icon and placeholder text or show ServiceNow Otto suggestions.

To learn about ServiceNow Otto for Virtual Agent enhanced chat, see [Enhanced chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/conversational-interfaces/nava-enhanced-chat.md).

**Parent Topic:**[AI Search for Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/ai-search/ais-next-experience-app.md)

