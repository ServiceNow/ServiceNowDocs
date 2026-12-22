---
title: HTTP effect API
description: The HTTP effect API provides createHttpEffect, an effect that makes an HTTP request and dispatches actions at relevant points in the request life cycle.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/effect-http-next-experience-ui-framework.html
release: brazil
topic_type: reference
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [HTTP Effect API, createHttpEffect, streaming, successActionType, errorActionType]
breadcrumb: [API reference, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# HTTP effect API

The HTTP effect API provides `createHttpEffect`, an effect that makes an HTTP request and dispatches actions at relevant points in the request life cycle.

`createHttpEffect` makes an HTTP request and dispatches actions at relevant parts of the life cycle:

-   Before the request is sent
-   After the request has returned, whether success or error
-   Upload progress updates

The success and error action types that are returned also contain a `meta` property with helpful information for debugging, including the response headers.

## createHttpEffect

`createHttpEffect(url, options)`. Kind: global function. Returns an `Object` — the HTTP effect descriptor.

|Parameter|Type|Description|
|---------|----|-----------|
|`url`|`String`|URL to the endpoint.|
|`options`|`Object`|Options for the HTTP request.|
|`options.method`|`String`|Request method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. Default: `GET`.|
|`options.headers`|`Object`|Request headers.|
|`options.headerList`|`Array<Object>`|Dynamic HTTP request headers.|
|`options.batch`|`Boolean`|Enable or disable batching for requests made by this effect. Default: `true`.|
|`options.encodeURIComponent`|`Boolean`|Encode the URL. Default: `true`.|
|`options.dataParam`|`String`|Property in the dispatched action to map to the `data` property of the HTTP request.|
|`options.pathParams`|`Array<String>`|Array of properties in the dispatched action to map to dynamic path variables \(for example, `api/users/:id`\).|
|`options.queryParams`|`Array<String>`|Array of properties in the dispatched action to map to URL query string variables \(for example, `api/users?id=abc123`\).|
|`options.startActionType`|`String`|Action to dispatch when the HTTP request has been issued.|
|`options.streaming`|`Object`|Describes how to handle data when a streaming \(`multipart/mixed`\) response is expected.|
|`options.streaming.partReceivedActionType`|`String`|Action to dispatch when a streaming data part has been received.|
|`options.streaming.parsePartsAsJson`|`Boolean`|Parse each received data part as JSON. Default: `true`.|
|`options.streaming.emitCompletedResponse`|`Boolean`|Also emit the full response payload through `successActionType`. Default: `true`.|
|`options.progressActionType`|`String`|Action to dispatch when `onprogress` is triggered during the HTTP request.|
|`options.successActionType`|`String`|Action to dispatch when the HTTP request has successfully completed. The response data is available as the payload, which is of type `object` for `application/json` content-type and `String` for other content types.|
|`options.errorActionType`|`String`|Action to dispatch when the HTTP request has failed.|
|`options.showUxfTxnStatus`|`Boolean`|Flag to disable transaction status tracking for long-running requests. Default: `true`. Priority chain: `options.showUxfTxnStatus` &gt; `metaData.showUxfTxnStatus` &gt; `payload.showUxfTxnStatus`.|

Example:

```
import {createHttpEffect} from '@servicenow/ui-effect-http';

const USER_FETCH_SUCCESS = 'USER_FETCH_SUCCESS'

const fetchUserEffect = createHttpEffect('api/users/:id', {
     method: 'POST'
     headers: {},
     pathParams: ['id']
     dataParam: 'data',
     successActionType: USER_FETCH_SUCCESS
});

// Register with component action handlers:
{
    actionHandlers: {
        'USER_FETCHED': fetchUserEffect,
        [USER_FETCH_SUCCESS]: ({action, updateState}) => {...}
    }
}
```

