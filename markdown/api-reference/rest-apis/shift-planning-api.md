---
title: Shift Planning API
description: The Shift Planning Scripted REST API provides an endpoint that returns the number of agents scheduled to work in each time bucket for an assignment group. Use it to plot scheduled staffing alongside forecast demand.Returns the number of agents scheduled to work in each time bucket, for each assignment group requested. Buckets are 15, 30, or 60 minutes long.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/api-reference/rest-apis/shift-planning-api.html
release: brazil
product: REST APIs
classification: rest-apis
topic_type: concept
last_updated: "2026-11-20"
reading_time_minutes: 6
keywords: [shift planning, coverage, scheduled staff, workforce optimization, staffing chart]
breadcrumb: [REST API reference, API reference, API implementation and reference]
---

# Shift Planning API

The Shift Planning Scripted REST API provides an endpoint that returns the number of agents scheduled to work in each time bucket for an assignment group. Use it to plot scheduled staffing alongside forecast demand.

Workforce managers compare the staff they have scheduled against the demand they expect. The Shift Planning API returns the scheduled side of that comparison: for each assignment group and each time bucket in a date range, the number of agents who are scheduled to be working. A chart or other client can request these counts and plot them as a Scheduled series next to a Required series.

The counts come from agent schedules, including schedules that haven't yet been published to agents. An agent is counted in a bucket when a work shift covers part of that bucket, and is left out when time off or a break covers the whole of it. Because the API reads the same schedule data as the Team Calendar, the counts it returns match what a manager sees on the calendar.

## Access and authentication

This API is provided in the sn\_shift\_planning scope. Requests must be authenticated and are subject to ACL authorization.

Callers need the sn\_shift\_planning.user role. The endpoint applies the API's default ACL, Scripted REST Shift Planning API - Default, which requires that role. The sn\_shift\_planning.agent, sn\_shift\_planning.manager, and sn\_shift\_planning.admin roles all include it.

External users, such as portal users and customer contacts, can't call this API. Internal users can, including a customer's own employees.

## Assignment group scope

A caller can only retrieve coverage for the assignment groups that they manage. When a request names assignment groups, every group named must be one that the caller manages, or the request fails. When a request names no assignment groups, the API returns coverage for all of the groups that the caller manages. A caller who manages no groups receives an error rather than an empty result.

A caller manages a group when they're the group's manager. When WFO Common is installed, a caller also manages a group when they're assigned as an additional manager of that group in Workforce Optimization.

**Parent Topic:**[REST API reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-apis/api-rest.md)

## Shift Planning - GET /api/sn\_shift\_planning/shift\_planning/coverage

Returns the number of agents scheduled to work in each time bucket, for each assignment group requested. Buckets are 15, 30, or 60 minutes long.

The requested date range must divide evenly into the interval, so that the last bucket ends exactly at the end of the range. For example, a range of 08:00:00 to 12:00:00 works with a 15, 30, or 60 minute interval, but a range of 08:00:00 to 09:30:00 fails with a 60 minute interval.

**Note:** This endpoint returns JSON only. Send `Accept: application/json`. Requesting `application/xml` or `text/xml` returns a response that XML parsers reject, because the response keys become element names and group sys\_ids and bucket timestamps aren't valid element names.

### URL format

Default URL: `/api/sn_shift_planning/shift_planning/coverage`

### Supported request parameters

|Name|Description|
|----|-----------|
|None| |

<table class="rest_api_query_parameters"><thead><tr><th>

Name

</th><th>

Required

</th><th>

Description

</th></tr></thead><tbody><tr><td>

assignment\_groups

</td><td>

Optional

</td><td>

Comma-separated sys\_id values of the assignment groups to return coverage for. Every group listed must be a group that the caller manages. Default: all of the assignment groups that the caller manages.

Data type: String

</td></tr><tr><td>

start

</td><td>

Required

</td><td>

Start of the date range. The first bucket begins at this time.Data type: String

Format: YYYY-MM-DD hh:mm:ss

</td></tr><tr><td>

end

</td><td>

Required

</td><td>

End of the date range, exclusive. The last bucket ends at this time, so no bucket starts at it. Must be later than **start**.Data type: String

Format: YYYY-MM-DD hh:mm:ss

</td></tr><tr><td>

interval

</td><td>

Required

</td><td>

Length of each time bucket, in minutes.Valid values:

-   15
-   30
-   60

Data type: Number

</td></tr><tr><td>

timezone

</td><td>

Optional

</td><td>

Time zone used to interpret **start** and **end** and to label the returned buckets.Default: the time zone of the caller's session.

Data type: String

</td></tr></tbody>
</table>|Name|Description|
|----|-----------|
|None| |

### Headers

The following request and response headers apply to this HTTP action only, or apply to this action in a distinct way. For a list of general headers used in the REST API, see [Supported REST API headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

|Header|Description|
|------|-----------|
|Accept|Data format of the response body. Supported value: `application/json`.|

|Header|Description|
|------|-----------|
|None| |

### Status codes

The following status codes apply to this HTTP action. For a list of possible status codes used in the REST API, see [REST API HTTP response codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/rest-api-explorer/c_RESTAPI.md).

<table><thead><tr><th>

Status code

</th><th>

Description

</th></tr></thead><tbody><tr><td>

200

</td><td id="entry-200-status-code">

Successful. The request was successfully processed.

</td></tr><tr><td>

400

</td><td>

Bad Request. The response message names the reason. Possible causes include:

 -   A missing **start**, **end**, or **interval** value.
-   An **interval** value other than 15, 30, or 60.
-   A **start** or **end** value that isn't a valid date and time.
-   An **end** value that isn't later than **start**.
-   A date range that isn't a whole multiple of the interval.
-   An assignment group that the caller doesn't manage.
-   No **assignment\_groups** value when the caller manages no groups.

 Response body: `{"error": {"message": "<reason>"}}`

</td></tr><tr><td>

500

</td><td>

Internal Server Error. The request failed for a reason other than validation.

 Response body: `{"error": {"message": "<reason>"}}`

</td></tr></tbody>
</table>### Response body parameters \(JSON\)

The response body wraps the coverage data in a **result** object.

<table><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

result.&lt;assignment group sys\_id&gt;

</td><td>

One property for each assignment group in the request, named with the sys\_id of that group. The value is the list of time buckets in the requested range, in chronological order. Every interval from **start** to **end** is present, including buckets with a count of 0.Data type: Array of Objects

</td></tr><tr><td>

result.&lt;assignment group sys\_id&gt;.&lt;bucket start time&gt;

</td><td>

Each bucket is an object with a single property, named with the start time of the bucket in the requested time zone. The value is the number of agents in the group who are scheduled to work during that bucket.Data type: Number

Format of the property name: YYYY-MM-DD hh:mm:ss

</td></tr></tbody>
</table>### How agents are counted

An agent counts toward a bucket when a work shift overlaps any part of the bucket and the agent isn't blocked for the whole of it. Time off and breaks are treated as exclusions: when exclusions cover a bucket completely, whether singly or together, the agent isn't counted for that bucket. A shift that covers only part of a bucket still counts as one agent for that bucket, and each agent is counted at most once per bucket, however many shifts they have.

Shifts that cross midnight are counted in the buckets they actually cover on both days. For example, a shift from 22:00 to 06:00 counts in the buckets from 22:00 to 23:00 on the first day and in the buckets from 00:00 to 05:00 on the next. A shift that started before **start** is included.

Counts include schedules that haven't been published to agents yet, the same as the Team Calendar.

### cURL request

The following example requests hourly coverage for one assignment group across a four-hour range.

```
curl "https://instance.servicenow.com/api/sn_shift_planning/shift_planning/coverage?assignment_groups=0123456789abcdef0123456789abcdef&start=2026-06-21%2008:00:00&end=2026-06-21%2012:00:00&interval=60" \
    --request GET \
    --header "Accept: application/json" \
    --user 'username':'password'
```

Response body. Each bucket gives the number of agents scheduled during that hour.

```
{
  "result": {
    "0123456789abcdef0123456789abcdef": [
      {"2026-06-21 08:00:00": 1},
      {"2026-06-21 09:00:00": 2},
      {"2026-06-21 10:00:00": 1},
      {"2026-06-21 11:00:00": 1}
    ]
  }
}
```

