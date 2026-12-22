---
title: Specify which browser tab to open Genius Result and search result links in by default
description: Configure search result links and Genius Result answer links to open in the existing browser tab where your search results appear, instead of opening in a new browser tab. This setting applies globally but can be overridden for individual search applications or Search Result EVAM cards.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/specify-link-browser-tab-global.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 2
breadcrumb: [Configure, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Specify which browser tab to open Genius Result and search result links in by default

Configure search result links and Genius Result answer links to open in the existing browser tab where your search results appear, instead of opening in a new browser tab. This setting applies globally but can be overridden for individual search applications or Search Result EVAM cards.

## Before you begin

Role required: admin

## About this task

By default, when you select a search result link or a Genius Result answer link in your search results, AI Search opens the link in a new browser tab. This behavior keeps your search results available in the original tab and makes it easier to compare results by switching between tabs.

Administrators can configure the **glide.search.open\_result\_in\_new\_tab** system property to make AI Search open search result links and Genius Result links in the existing search results browser tab. This is a global setting and affects all search applications and search result types on your instance by default.

**Note:** Search administrators can override this global setting for search results in individual search applications or for individual Search Result EVAM \(Entity View Action Mapping\) cards:

-   To override the global setting for search results in an individual search application, set the **open\_result\_in\_new\_tab** attribute to **true** or **false** for the relevant search application configuration. This per-application setting overrides the global setting and is overridden by individual Search Result EVAM card settings. It doesn't affect Genius Result answer links.

    For details on setting the search application attribute, see [Specify which browser tab to open a search application's search result links in](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/specify-link-browser-tab-search-application.md).

-   To override the global setting for a specific search result type, set the **forceNewTab** property to **true** or **false** on the relevant Search Result EVAM card. This Search Result EVAM card setting overrides the global setting and the per-application setting.

    For more information on defining properties on Search Result EVAM cards, see [Configure EVAM display settings for search results in AI Search applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/configure-search-result-card-opts.md).


## Procedure

1.  Navigate to the System Property \[sys\_properties\] table's list view.

    1.  Select **All**.

    2.  In the navigation filter, enter `sys_properties.list`.

    3.  Press Enter.

2.  Select **New**.

3.  On the System Property form, fill in the fields.

    |Field|Value|
    |-----|-----|
    |Name|glide.search.open\_result\_in\_new\_tab|
    |Type|true \| false|
    |Value|false|

    When this system property isn't defined, the system treats it as though it were set to **true**.

4.  Select **Submit**.


## Result

AI Search applications default to opening Genius Result answer links and search result card links in the existing search results browser tab. This setting may be overridden for search results at the application level or the individual Search Result EVAM card level.

To revert this change, you can set the value of the **glide.search.open\_result\_in\_new\_tab** system property to **true** or delete the record for this system property.

**Parent Topic:**[Configuring AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/configuring-ais.md)

