---
title: Query Generation error messages
description: This document lists all errors that appear in Query Generation logs in alphabetical order.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/now-intelligence/query-gen-error-messages.html
release: australia
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 7
breadcrumb: [Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
---

# Query Generation error messages

This document lists all errors that appear in Query Generation logs in alphabetical order.

Every message explanation includes a severity, a reason, and an action. The severities are as follows:

-   **Hard error**

    The query did not return a response. If you correct the error, the user can repeat the query and get an expected response. Hard error messages are often combined with a more general user message. For more information, see [Query Generation user messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/querygen-user-messages.md).

-   **Warning \(soft error\)**

    A problem with the query caused the system to use a default backup value or behavior. A response is returned, but it might not be the response that was expected.


The Reason paragraph explains what the message means and what the system does after issuing it.

The Action paragraph describes what, if anything, you need to do in response to this error.

-   **[Query Generation user messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/querygen-user-messages.md)**  
User messages are not the same as error messages. User messages are less specific, user-friendly messages often sent with an error message, but only for errors that prevent a response \(Severity: Hard error\).
-   **[Additional entitlement is required](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/entitlement-error.md)**  
Additional entitlement is required to use this Now Assist feature. Please contact your account team for assistance.
-   **[AI Search is not enabled on this instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/ai-search-not-enabled.md)**  
AI Search is not enabled on this instance
-   **[Analytics Data API Response Error](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/analytics-data-api-response-error.md)**  
Analytics Data API Response Error
-   **[API query extraction failed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/missing-api-query-tag.md)**  
API query extraction failed: \{details\}
-   **[Both Indicator and Table skills failed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/both-skills-failed.md)**  
Both Indicator and Table skills failed.
-   **[Capability execution was not successful](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/unsuccessful-capability-execution.md)**  
Capability execution was not successful.
-   **[Capability response was not found in results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-capability-response.md)**  
Capability response was not found in results.
-   **[Capability results were not found in LLM response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-capability-results.md)**  
Capability results were not found in LLM response
-   **[Chart type defaulted](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/minimum-group-by-for-chart-type.md)**  
Chart type defaulted. Minimum number of group by fields required for requested chart type:
-   **[Chart type defaulted](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/minimum-trend-by-for-chart-type.md)**  
Chart type defaulted. Minimum number of trend by fields required for requested chart type:
-   **[Composite path is unsupported for this operation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/composite-path-unsupported.md)**  
Composite path is unsupported for this operation
-   **[Configurations are invalid](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-configurations.md)**  
Configurations are invalid
-   **[Could not parse API query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-api-query.md)**  
Could not parse API query:
-   **[Could not resolve glide list value for field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/glide-list-resolution-failed.md)**  
Could not resolve glide list value for field \{\{fieldName\}\}: \{\{reason\}\}
-   **[Could not resolve user for system user field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/system-user-field-resolution-failed.md)**  
Could not resolve user for system user field \{\{fieldName\}\}: \{\{reason\}\}
-   **[Driving table must be passed in](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/field-parser-driving-table-argument-error.md)**  
Driving table must be passed in
-   **[Error analyzing result for query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-analysis-error.md)**  
Error analyzing result for query
-   **[Error building configurations for query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-query-error.md)**  
Error building configurations for query
-   **[Error fetching table name for entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-table.md)**  
Error fetching table name for entity:
-   **[Error processing LLM outputs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/process-outputs.md)**  
Error processing LLM outputs
-   **[Error while parsing insights response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/parse-insights-response.md)**  
Error while parsing insights response
-   **[Error while parsing search results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/parse-search-result.md)**  
Error while parsing search results in semantic filter service: \{error\}
-   **[Error while retrieving request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/retrieve-request.md)**  
Error while retrieving request in semantic filter service: \{error\}
-   **[Failed to execute data analysis steps async](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-data-analysis-error.md)**  
Failed to execute data analysis steps async.
-   **[Failed to generate follow ups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-followup-generation-error.md)**  
Failed to generate follow ups.
-   **[Failed to generate insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-insights-generation-error.md)**  
Failed to generate insights.
-   **[Failed to generate query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-query-generation-error.md)**  
Failed to generate query.
-   **[Failed to generate summary](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-summary-generation-error.md)**  
Failed to generate summary.
-   **[Field is not in the database context](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/hallucination.md)**  
Field is not in the database context:
-   **[Filter condition for field was dropped because it is invalid](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/skip-invalid-filter-conditions.md)**  
Filter condition for field \{\{fieldLabel\}\} was dropped because it is invalid: \{\{reason\}\}
-   **[From search results, user does not have access to columns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-dimension-access.md)**  
From search results, user does not have access to the column\(s\)
-   **[From search results, user does not have access to tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-entity-access.md)**  
From search results, user does not have access to the table\(s\)
-   **[Group by fields omitted as these many fields not supported](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/omitted-group-by-for-chart-type.md)**  
Group by fields omitted as these many group bys are not supported for the chart type: \{chart type\}
-   **[Hidden insights are disabled for Workflow Data Fabric tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/hidden-insights-disabled-for-wdf.md)**  
Hidden insights are disabled for Workflow Data Fabric tables
-   **[Indicator had no data but the table is also unavailable](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-fallback-table-unavailable.md)**  
Indicator had no data but the table fallback is also unavailable.
-   **[Invalid aggregation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-aggregation-non-numeric.md)**  
Invalid aggregation. Defaulting to COUNT. Non-numeric field: \{field\}
-   **[Invalid Aggregation on FX Currency field detected](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-currency2-aggregation.md)**  
Invalid Aggregation on FX Currency field detected. Try including a currency code in your request.
-   **[Invalid chart type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-chart-type.md)**  
Invalid chart type:
-   **[Invalid date value](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-date.md)**  
Invalid date value:
-   **[Invalid field for entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-field.md)**  
Invalid field for entity:
-   **[Invalid field to field comparison](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-field-to-field-comparison-type.md)**  
Invalid field to field comparison for field \{\{fieldLabel\}\} to value field \{\{valueFieldLabel\}\}
-   **[Invalid model output format](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-model-output.md)**  
Invalid model output format. Unable to parse JSON.
-   **[Invalid OR condition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-or-condition.md)**  
Invalid OR condition:
-   **[Invalid query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-query.md)**  
Invalid query:
-   **[Invalid trend minute interval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-trend-minute-interval.md)**  
Invalid trend minute interval. Defaulting to 1 minute. Invalid value:
-   **[Invalid value for field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-value.md)**  
Invalid value for field:
-   **[LLM request was not successful](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/unsuccessful-llm-request.md)**  
LLM request was not successful.
-   **[Model output was not found in capability response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-model-output.md)**  
Model output was not found in capability response.
-   **[No active or valid entities were found for the LLM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-entity.md)**  
No active or valid entities were found for the LLM selected entity:
-   **[No dimensions are returned from semantic filter service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/empty-dimensions.md)**  
No dimensions are returned from semantic filter service
-   **[No entities are returned from semantic filter service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/empty-entities.md)**  
No entities are returned from semantic filter service
-   **[No indicator supports the requested configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-config-unsupported-fallback-to-table.md)**  
No indicator supports the requested configuration. Showing table results instead.
-   **[No indicator supports the requested configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/technical-override.md)**  
No indicator supports the requested configuration. Showing table results instead.
-   **[No matching indicator was found for this query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-intent-unmet.md)**  
No matching indicator was found for this query. Showing table results instead.
-   **[No matching records found for glide list field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/glide-list-no-match-fallback.md)**  
No matching records found for glide list field \{\{fieldName\}\}. Using display value as fallback.
-   **[No matching table was found for this query](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/table-intent-unmet.md)**  
No matching table was found for this query. Showing indicator results instead.
-   **[Path must be of non empty string](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/field-parser-path-argument-empty.md)**  
Path must be of non empty string
-   **[Path must be of type string](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/field-parser-path-argument-error.md)**  
Path must be of type string
-   **[Query execution failed due to remote data source](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/data-source-error.md)**  
Query execution failed due to a problem with the remote data source.
-   **[Related list condition had malformed inner conditions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/malformed-rlc-conditions.md)**  
Related list condition had malformed inner conditions; filters were dropped
-   **[Relationship condition dropped for entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/relationship-condition-dropped.md)**  
Relationship condition dropped for entity \{\{tableName\}\}: the relationship field is not valid or not present in the database context
-   **[Request Tokens breached the maximum](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/max-request-tokens-breached.md)**  
Request Tokens \{\{prompt\_length\}\} breached the maximum of \{\{model\_max\}\}. Reduce the content.
-   **[Requested metric cannot be computed and was replaced](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/unsupported-metric.md)**  
Requested metric cannot be computed and was replaced with a count: \{\{reason\}\}
-   **[Response Tokens breached the maximum](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/max-response-tokens-breached.md)**  
Response Tokens breached the maximum of \{\{model\_max\}\}. The output has been truncated.
-   **[Source parameter is required](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/source-parameter-required.md)**  
Source parameter is required
-   **[Switching chart type for group by fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/switched-chart-type-for-group-by.md)**  
\{\{chartType\}\} supports a maximum of \{\{max\}\} group by fields. Switching to \{\{compatibleChartType\}\}.
-   **[Table is not present to check permissions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/table-not-found.md)**  
Table is not present to check permissions:
-   **[The Analysis cannot be completed on empty list](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/empty-query-context-for-analysis-error.md)**  
The Analysis cannot be completed on an empty list of query contexts.
-   **[The resolved table cannot be queried](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/table-not-queryable.md)**  
The resolved table cannot be queried.
-   **[The resolved table is not opted in for record-level analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/table-not-eligible.md)**  
The resolved table is not opted in for record-level analysis.
-   **[This indicator has no data for the selected time range](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-no-data-fallback-to-table.md)**  
This indicator has no data for the selected time range. Results are shown using a table data source.
-   **[Too many matching records for glide list field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/glide-list-too-many-results.md)**  
Too many matching records for glide list field \{\{fieldName\}\}. Please provide a more specific value.
-   **[Unable to determine relevant tables due to an ambiguous request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/ambiguous-query-need-more-information.md)**  
Unable to determine relevant tables due to an ambiguous request. Please provide more details or specify keywords related to the data you need.
-   **[Unable to fetch data for the indicator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-data-fetch-failed-fallback-to-table.md)**  
Unable to fetch data for the indicator. Results are shown using a table data source.
-   **[Unable to generate chart](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/analytics-data-fetch-minute-interval-error.md)**  
Unable to generate chart. The data is too large for minute interval. Please try again later.
-   **[Unsupported field type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/unsupported-field-type.md)**  
Unsupported field type: \{\{fieldType\}\} for field: \{\{fieldLabel\}\} \(\{\{fieldName\}\}\)
-   **[User does not have permission to execute this skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/skill-access-error.md)**  
User does not have permission to execute this skill.
-   **[You do not have read access to the resolved table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/table-not-readable.md)**  
You do not have read access to the resolved table.

**Parent Topic:**[Query Generation reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/query-generation-reference.md)

