---
title: Define a query filter for Knowledge base articles Genius Results
description: Define a Java regular expression pattern that a search must match to be eligible for triggering Knowledge base articles Genius Results. Searches that don't match this pattern don't return Genius Result answers from Knowledge base articles Genius Results.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/define-qry-fltr-now-assist-qna-gr.html
release: brazil
product: AI Search
classification: ai-search
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Knowledge base articles Genius Results, Configuring ServiceNow Otto for AI Search, ServiceNow Otto for AI Search, ServiceNow Store applications and integrations, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Define a query filter for Knowledge base articles Genius Results

Define a Java regular expression pattern that a search must match to be eligible for triggering Knowledge base articles Genius Results. Searches that don't match this pattern don't return Genius Result answers from Knowledge base articles Genius Results.

## Before you begin

The ServiceNow Otto for AI Search ServiceNow® Store application must be installed on your instance. For details on installing this application, see [Install ServiceNow Otto for AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/install-now-assist-ais.md).

Make sure that you're familiar with Java's regular expression pattern syntax. To learn about the regular expression pattern syntax, see [the Javadoc for the java.regex.util.Pattern class](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html).

Role required: admin

## About this task

Knowledge base articles Genius Results send eligible knowledge article search results to the LLM for answer generation.

By default, the system only sends knowledge article results to the LLM when the search satisfies all of these conditions.

-   The search application is Service Portal, Virtual Agent, Employee Center, or global search.
-   The user's session language is English.
-   The search contains two or more terms.
-   The search matches the Java regular expression pattern defined by the **sn\_ais\_assist.u\_question\_regex** system property's value. This system property has no value set in the base system, so by default all search queries satisfy this condition.

You can customize the pattern match condition by defining your own Java regular expression pattern for use by Knowledge base articles Genius Result configurations.

## Procedure

1.  Navigate to the System Property \[sys\_properties\] table's list view.

    1.  Select **All**.

    2.  In the navigation filter, enter `sys_properties.list`.

    3.  Press Enter.

2.  Open the record for the **sn\_ais\_assist.u\_question\_regex** system property by selecting it from the list.

    If the system prompts you to change the application scope so that you can edit the record, select the provided link.

3.  In the system property's **Value** field, enter a Java regular expression pattern that you want Knowledge base articles search queries to match.

    The Java regular expression match is case-insensitive. As an example, to restrict Knowledge base articles answer expansion to search queries that start with a question keyword, you can set the property's value to `^(what|where|when|why|who|whom|which|how)\b`.

4.  Select **Update**.


## Result

Knowledge base articles Genius Results don't send knowledge article search results to the LLM for Knowledge base articles answer generation unless the search query matches your Java regular expression pattern.

**Parent Topic:**[Knowledge base articles Genius Results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/now-assist-qna-genius-results.md)

