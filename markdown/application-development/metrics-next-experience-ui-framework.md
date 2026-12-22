---
title: Metrics API
description: The Metrics API provides functions for defining custom metrics and marking Next Experience performance markers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/metrics-next-experience-ui-framework.html
release: brazil
topic_type: reference
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [Metrics API, defineMetric, getInteractionId, mark, performance marker]
breadcrumb: [API reference, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Metrics API

The Metrics API provides functions for defining custom metrics and marking Next Experience performance markers.

The Metrics API provides three functions: `defineMetric` to define a custom metric, `getInteractionId` to retrieve the interaction ID from an action, and `mark` to record a Seismic-friendly performance marker.

## defineMetric

`defineMetric(name, level)` defines a custom metric. Kind: global function.

|Parameter|Type|
|---------|----|
|`name`|`String`|
|`level`|`Number`|

Example:

```
import {defineMetric} from '@servicenow/ui-metrics';

export const initCustomMetrics = () => {
		if (shouldPersistMetrics) {
			setInteractionId();
			window.addEventListener('unload', () => {
				persistMetrics();
			});

			defineMetric('NAVIGATE', 4);
			persistAtInterval(intervalDuration);
		}
};
```

## getInteractionId

`getInteractionId(meta)` retrieves the interaction ID from an action. Kind: global function.

|Parameter|Type|Description|
|---------|----|-----------|
|`meta`|`Object`|The metadata from the action object.|

Example:

```
import {getInteractionId} from '@servicenow/ui-metrics';

const captureClickEvent = (coeffects, target) => {
	 const {action, host} = coeffects;

  mark(host, getInteractionId(action.meta), 'CLICK_EVENT', {eventTarget: target});
}
```

## mark

`mark(context, interactionId, event, options, type)` marks a Seismic-friendly performance marker. Kind: global function.

|Parameter|Type|Description|
|---------|----|-----------|
|`context` \(optional\)|`Object`|Context object to attach the mark to.|
|`interactionId`|`String`|The ID of the action that triggered the mark. Helps track client transactions during the interaction.|
|`event`|`String`|The metric type you are marking. Custom metrics must be defined first.|
|`options` \(optional\)|`Object`|Typically the label or type of the mark. Labels should be `:` delimited.|
|`type` \(optional\)|`String`|The category of the metric. Defaults to `performance`. Other common options are `usage || both`.|

Example:

```
import {mark} from '@servicenow/ui-metrics';

actionHandlers: {
		[COMPONENT_TREE_RENDERED]({host, action: {meta}}) {
			if (hasFetched && !loading && !interactive) {

				// Mark a custom defined metric and flip interactive
				// Initial interactive state is false
				mark(host, getInteractionId(meta), metrics.HERO_INTERACTIVE);
				updateState({
					shouldRender: false,
					path: 'interactive',
					value: true,
					operation: 'set'
				});
			}
		}
}
```

