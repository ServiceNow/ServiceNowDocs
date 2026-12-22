---
title: Configure AI search profiles with ServiceNow Otto for PSDS
description: You can enable AI Search users to search content and metadata from documents in all or part of the knowledge bases, external repositories, and remote tables.Create a new search profile to store search experience settings for ServiceNow Otto for PSDS AI Search.Link search sources to a search profile to specify the content that a government service agent can search through that profile.Publish a search profile to make its settings, and any pending changes to its settings, active in search queries.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/now-assist-psds-config-ais-profiles.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [AI Search, Activate ServiceNow Otto skills, Configure, ServiceNow Otto for PSDS, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure AI search profiles with ServiceNow Otto for PSDS

You can enable AI Search users to search content and metadata from documents in all or part of the knowledge bases, external repositories, and remote tables.

ServiceNow Otto for PSDS supports additional configuration for AI Search, such as search profile configuration.

AI Search for ServiceNow Otto for Public Sector Digital Services \(PSDS\) stores search experience settings in search profiles. Define a search profile for each unique search experience that you want to offer users in a ServiceNow AI Platform application. Create and populate synonym and stop word dictionaries. Configure typo handling dictionary settings. Define Genius Results and result improvement rules.

A search profile contains settings that determine how AI Search generates search results for a given search. The search application's configuration specifies which search profile to use, and also determines how the generated results are displayed to users.

For more information on AI search profiles, see [Search profiles in AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/defining-search-profiles-ais.md).

## Create a search profile using ServiceNow Otto for PSDS

Create a new search profile to store search experience settings for ServiceNow Otto for PSDS AI Search.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **Search Experience** &gt; **Search Profiles**.

2.  Select **New**.

3.  On the Search Profile form, fill in the fields.

    For a description of the field values, see [Search Profile form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/search-profile-form-ais.md).

4.  Select **Submit**.


### Result

The new search profile appears in the AI Search Search Profiles list with **State** set to **New**. An informational message and an alert triangle icon \(\[Omitted image "icon-alert-triangle.png"\] Alt text: Alert triangle icon.\) indicate that the new search profile has never been published.

### What to do next

Your new search profile includes sample synonym and stop word dictionaries and a default typo handling dictionary. For more details on configuring and populating these dictionaries, see [Synonyms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/synonyms-ais.md), [Stop words](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/stop-words-ais.md), and [Typo handling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/typo-handling-ais.md).

To make content searchable using your new search profile, link one or more search sources to it.

## Link a search source to a search profile in ServiceNow Otto for Public Sector Digital Services \(PSDS\)

Link search sources to a search profile to specify the content that a government service agent can search through that profile.

### Before you begin

Role required: admin

### About this task

Linking a search source to a search profile makes its filtered content available for searches using that search profile. AI Search only indexes and uses content from the search profile's linked search sources when finding and generating standard search results and Genius Result answers.

### Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **Search Experience** &gt; **Search Profiles**.

2.  Open the search profile that you want to link the search source to.

    To configure single-turn AI Search for use in the ServiceNow Otto Panel, select the **\[CSM AIS\] Configurable Workspace Search Config** search profile,

3.  In the Search Sources related list, select **Link Existing**.

    To configure single-turn AI Search, select the Genius Results related list, then select **Link Existing**.

4.  On the Search Profile-Search Source Mapping form, fill in the fields.

    To configure single-turn AI Search, enter **ServiceNow Otto Q&amp;A** in the Genius Result Configuration field, and set the order to **1**.

    For a description of the field values, see [Search Profile - Search Source Mapping form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/search-prof-src-mapping-form-ais.md).

5.  Select **Submit**.

    \[Omitted image "search-profile-related-list-na-psds.png"\] Alt text: Search profile related list showing linked ServiceNow Otto Q&amp;A configuration


### Result

The new search source appears in the Search Sources or Genius Results related list. Search query results immediately reflect changes to the set of records searchable through the search profile.

### What to do next

To make a search profile's settings active in search queries, you must publish it.

## Publish a search profile in ServiceNow Otto for Public Sector Digital Services \(PSDS\)

Publish a search profile to make its settings, and any pending changes to its settings, active in search queries.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **Search Experience** &gt; **Search Profiles**.

    **Note:** Search profiles with the **New** state display an alert triangle icon \(\[Omitted image "icon-alert-triangle.png"\] Alt text: Alert triangle icon.\). An informational message notifies you to publish these search profiles.

2.  Open the search profile that you want to publish.

3.  Select **Publish**.


### Result

The search profile appears in the AI Search Search Profiles list with **State** set to **Published**, and can be used to filter what search sources are being indexed by the ServiceNow Otto for PSDS AI Search.

