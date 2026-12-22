---
title: Zing matches derived words with stemming
description: Convert any multiple-character search keyword to its stem form to find derived versions of the word.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/search-administration/stemming-matches-derived-words.html
release: brazil
product: Search Administration
classification: search-administration
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Zing text indexing and search engine, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Zing matches derived words with stemming

Convert any multiple-character search keyword to its stem form to find derived versions of the word.

Stemming removes a variety of common word inflections, such as plurals and past tense forms. Zing treats all words with a common stem as synonyms of the original search term. Stemming doesn't apply to searches involving single-character words such as Chinese and Japanese pictograms.

Zing uses the [Porter Stemming Algorithm](https://tartarus.org/martin/PorterStemmer/), which is most effective for English text, but supports stemming in these languages.

-   English
-   French
-   German

The stemming language determines how the system generates indexes of record data. The system only supports one stemming language at a time regardless of how many languages the instance supports. When you change the stemming language, the system creates any new index entries based on the new language stemming rules, but doesn't regenerate any existing index records. You must manually regenerate indexes for tables you want to use the new stemming language.

**Parent Topic:**[Zing text indexing and search engine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/search-administration/c_ZingTextSearch.md)

**Related topics**  


[Features of Zing text indexing and search engine]()

[Available search options]()

[Global search finds records from multiple tables]()

[Zing generates search results in four phases]()

[Zing filters search results with access controls]()

[Zing computes document scores using three components]()

[Zing indexes words]()

[Zing can include attachments in search results]()

[Zing removes stop words from queries]()

[Zing can expand search results with synonyms]()

[Zing displays search suggestions as users enter search terms]()

[Verify that user roles have access to your searchable tables]()

[Installed with Zing]()

