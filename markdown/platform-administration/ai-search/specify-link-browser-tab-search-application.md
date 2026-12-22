---
title: Specify which browser tab to open a search application's search result links in
description: Configure your search application's search result links to open in the existing browser tab where its search results appear, instead of opening in a new browser tab. This setting overrides the global setting that controls where search result links open, but can be overridden for individual Search Result EVAM cards.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/specify-link-browser-tab-search-application.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 3
breadcrumb: [Search application configurations, Configure, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Specify which browser tab to open a search application's search result links in

Configure your search application's search result links to open in the existing browser tab where its search results appear, instead of opening in a new browser tab. This setting overrides the global setting that controls where search result links open, but can be overridden for individual Search Result EVAM cards.

## Before you begin

Role required: ais\_admin

## About this task

By default, when you select a search result link or a Genius Result answer link in your search results, AI Search opens the link in a new browser tab. This behavior keeps your search results available in the original tab and makes it easier to compare results by switching between tabs.

Administrators can override this default behavior and make all AI Search applications default to opening search result links and Genius Result links in the existing search results browser tab. For details on this procedure, see [Specify which browser tab to open Genius Result and search result links in by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/specify-link-browser-tab-global.md).

Search administrators can override the global browser-tab behavior for search results an individual search application by setting the **open\_result\_in\_new\_tab** attribute for the relevant search application configuration. This per-application setting doesn't override the default behavior for Genius Result answer links.

**Note:** The per-application setting can be overridden by the **forceNewTab** property setting for an individual Search Result EVAM \(Entity View Action Mapping\) card. To learn about setting Search Result EVAM card properties, see [Configure EVAM display settings for search results in AI Search applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/configure-search-result-card-opts.md).

## Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **Search Experience** &gt; **Search Applications**.

2.  Edit the record for the search application configuration that you want to override the default browser-tab behavior for.

3.  If prompted to switch scopes, select the link in the message to switch to the correct scope for editing the record.

4.  In the Search Application Attribute Configurations related list, select **New**.

5.  On the Search Application Attribute Configuration form, perform the following steps:

    1.  In the **Attribute** field, enter `open_result_in_new_tab` or use the Lookup using list icon \[Omitted image "icon-lookup-using-list.png"\] Alt text: to select this attribute.

    2.  In the **Value** field, enter `true` or `false`.

        Setting the attribute's value to **true** makes the application open search result links in new browser tabs. Setting the value to **false** makes the application open search result links in the existing search results browser tab.

6.  Select **Submit**.

    The new attribute and value appear in the Search Application Attribute Configurations related list.


## Result

The search application opens search result card links as specified by your chosen attribute value. This behavior overrides the global setting but may be overridden for some search result types by individual Search Result EVAM card settings.

To revert this change, you can edit the value of the **open\_result\_in\_new\_tab** attribute for the search application or delete the attribute record from the Search Application Attribute Configurations related list.

**Parent Topic:**[Search application configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/defining-search-app-cfgs-ais.md)

