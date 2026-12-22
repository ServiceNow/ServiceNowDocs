---
title: Query Generation user messages
description: User messages are not the same as error messages. User messages are less specific, user-friendly messages often sent with an error message, but only for errors that prevent a response \(Severity: Hard error\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/now-intelligence/querygen-user-messages.html
release: australia
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 3
breadcrumb: [Query Generation error messages, Reference, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
---

# Query Generation user messages

User messages are not the same as error messages. User messages are less specific, user-friendly messages often sent with an error message, but only for errors that prevent a response \(Severity: Hard error\).

|User message|Message text|When it's sent|
|------------|------------|--------------|
|AMBIGUOUS\_QUESTION|Unable to understand \{0\}. Try rephrasing or ask something else.|[EMPTY\_ENTITIES](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/empty-entities.md), [EMPTY\_DIMENSIONS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/empty-dimensions.md), [AMBIGUOUS\_QUERY\_NEED\_MORE\_INFORMATION](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/ambiguous-query-need-more-information.md), or [GENERAL\_QUERY\_ERROR](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-query-error.md). [GENERAL\_QUERY\_ERROR](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-query-error.md) is the code used by the executor catch blocks.|
|LLM\_BAD\_RESULT|Unable to understand \{0\}. Try rephrasing or ask something else.|In practice only [PARSE\_SEARCH\_RESULT](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/parse-search-result.md), and [INVALID\_ENTITY](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-entity.md) from the semantic search. The other mapped codes are masked as [PROCESS\_OUTPUTS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/process-outputs.md).|
|AIS\_NOT\_ENABLED|Not able to process your request as AIS not enabled. Contact your ServiceNow administrator for more information.|[AI\_SEARCH\_NOT\_ENABLED](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/ai-search-not-enabled.md).|
|GENERIC\_ERROR|Unable to process your request. Please try again later.|Every LLM, capability, and [PROCESS\_OUTPUTS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/process-outputs.md) failure, [SKILL\_ACCESS\_ERROR](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/skill-access-error.md), the insights errors, the codes that don't exist in ERROR\_CODES, any code not in the map, and [BOTH\_SKILLS\_FAILED](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/both-skills-failed.md).|
|DATA\_RETRIEVAL\_ERROR|An error occurred while retrieving data. Try again later.|Data fetch failures, [INVALID\_CONFIGURATIONS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/invalid-configurations.md), [RETRIEVE\_REQUEST](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/retrieve-request.md), and [GENERAL\_QUERY\_GENERATION\_ERROR](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/general-query-generation-error.md).|
|TOKEN\_ERROR|An error occurred. Please contact your Administrator.|[MAX\_REQUEST\_TOKENS\_BREACHED](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/max-request-tokens-breached.md).|
|ACCESS\_DENIED|You do not have access to the requested data. Please contact your administrator.|[NO\_ENTITY\_ACCESS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-entity-access.md), [NO\_DIMENSION\_ACCESS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/no-dimension-access.md), and INSIGHTS\_NO\_TABLE\_ACCESS.|
|ACL\_ERROR\_ON\_FIELD|ACL error on \{0\}. Please contact System Administrator|Used as the error message, not the user message, when the constitutor or `ConditionQueryBuilderSNC` hits an ACL exception. Also used in `ErrorHandlerSNC.handleAccessError`.|
|ACL\_ERROR\_GENERIC|ACL error. Please contact System Administrator|Same as ACL\_ERROR\_ON\_FIELD, when no field name can be extracted.|
|CALLER\_ACCESS\_ERROR|Caller access error when accessing table: \{0\}. Please contact System Administrator|`handleAccessError`, for caller-access exceptions.|
|DATA\_ACCESS\_ERROR|Error accessing table data: \{0\}|`handleAccessError`, for any other exception.|
|DATA\_FETCH\_ERROR|Error fetching data: \{0\}|`InsightsGeneratorPreProcessorSNC`, for an unknown fetch error.|
|INACTIVE\_QG\_SKILL|Analytics query generation skill is not activated. Please use the Now Assist Admin Console to activate the skill.|The Analytics query generation skill isn't activated.|
|INACTIVE\_INSIGHTS\_SKILL|Analytics insight generation skill is not activated. Please use the Now Assist Admin Console to activate the skill.|The Analytics insight generation skill isn't activated.|
|INACTIVE\_FOLLOWUP\_SKILL|Analytics follow up generation skill is not activated. Please use the Now Assist Admin Console to activate the skill.|The Analytics follow up generation skill isn't activated.|
|ENTITLEMENT\_ERROR|This Now Assist feature requires additional entitlement, Please contact you account team.|[ENTITLEMENT\_ERROR](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/entitlement-error.md).|

## Messages sent together

-   **Hard error plus its category message**

    Every hard error carries its error message in `error.message` and the category's user message in `error.userMessage`, as shown in the table.

-   **ACL failures send two messages**

    The `error.message` is ACL\_ERROR\_ON\_FIELD or ACL\_ERROR\_GENERIC, and the `userMessage` is ACCESS\_DENIED. The code is INSIGHTS\_NO\_TABLE\_ACCESS.

-   **Invalid aggregate field on a relationship path**

    INVALID\_FIELD and COMPOSITE\_PATH\_UNSUPPORTED can both fire for the same aggregate, sort, group-by, or trend field.

-   **Unsupported indicator configuration**

    INDICATOR\_CONFIG\_UNSUPPORTED\_FALLBACK\_TO\_TABLE is followed by TECHNICAL\_OVERRIDE.

-   **Indicator fallback suppresses the intent notice**

    INDICATOR\_NO\_DATA\_FALLBACK\_TO\_TABLE and INDICATOR\_DATA\_FETCH\_FAILED\_FALLBACK\_TO\_TABLE stop INDICATOR\_INTENT\_UNMET from being added.

-   **Both skills fail**

    [BOTH\_SKILLS\_FAILED](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/both-skills-failed.md) is sent with the GENERIC\_ERROR user message, and its `errors[]` array holds both underlying errors. That can include [INDICATOR\_FALLBACK\_TABLE\_UNAVAILABLE](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-fallback-table-unavailable.md).

-   **Soft errors beside a hard error**

    Soft errors can accumulate alongside the hard error in the `softErrors` array.


**Note:** Error messages that are not passed to the user are not described in this documentation.

**Parent Topic:**[Query Generation error messages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/query-gen-error-messages.md)

