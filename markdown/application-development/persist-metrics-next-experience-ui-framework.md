---
title: Persisting metrics
description: Use the ui-metrics library to persist client interaction metrics to a Glide instance and relate them to Platform transactions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/persist-metrics-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 5
keywords: [metrics, ui-metrics, client interaction, syslog\_transaction, GraphQL]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Persisting metrics

Use the ui-metrics library to persist client interaction metrics to a Glide instance and relate them to Platform transactions.

You can persist metrics to a Glide instance with the added functionality of the `ui-metrics` library.

## How it works

Request headers are attached to outbound requests as they are made to the Glide platform. The `NOW-UX-INTERACTION` header is added to every API request that originates from the client. In addition, every Platform transaction is stored in the `syslog_transaction` table in the Platform. Connecting these two pieces of information creates a relationship between a page interaction and the transactions invoked by that interaction.

The steps on the client are as follows:

-   Define a custom metric that you want to track. For example, `defineMetric('NAVIGATE', 4);`.
-   Call `setInteractionId();` to create a new interaction ID that batches API transactions.
-   Mark the event with the custom metric you defined in the first step. For example: `mark(host, getInteractionId(action.meta), 'NAVIGATE', { referrer: url });`. The source of the interaction ID that you mark with is from the action in the most recent `coeffects` object. This prevents race conditions or other mutations that may occur in flight.
-   Iterate over the marks with `getMarks()`, looking for marks that correlate to client interactions you care about.
-   Persist those meaningful interactions to the Platform.

## Persisting interactions

Interactions are persisted through a GraphQL request. The following is the query used to persist interactions, along with an example of the variables to set.

Interaction query:

```
mutation ($interaction: global_metrics_ClientInteraction) {
        global {
            metrics {
                interaction(interaction: $interaction)
            }
        }
    }
```

Interaction variable example:

```
{
  "interactionId": "cafeolxi8ur7-668",
  "application": "UXR Workspace App Config",
  "name": "NOW-RECORD-LIST-CONNECTED",
  "type": "PAGE_LOAD",
  "referrer": "http://localhost:8080/now/uxrshell/demo/home",
  "uiPolicyTime": 0,
  "clientScriptsTime": 0,
  "timeToInteraction": 4880.170000018552,
  "pageLoadTime": 2.3849999997764826,
  "networkTime": 387.6500001642853
}
```

This example persists the `PAGE_LOAD` client interaction for the `NOW_RECORD_LIST_CONNECTED` component in the `UXR Workspace App Config` application. It also links any `syslog_transactions` with the `NOW-UX-INTERACTION` ID `cafeolxi8ur7-668` to that interaction.

Navigate to the Client Interactions table \(`sys_client_interactions_list.do`\) and filter to the interaction ID from the GraphQL request. The client interaction is persisted and has a related list of `syslog_transactions` attached to it.

## Persistence in action

An example of client interaction persistence can be found in the `sn-canvas-core` component. The `sn-canvas-core` router functionality marks when a page navigation has occurred. Persisting a client interaction requires the following steps:

1.  Define your custom metric.
2.  Set an interaction ID.
3.  Mark the event.
4.  Gather your marks.
5.  Persist the marks on the Platform.

## Defining a custom metric

In the case of the UXF canvas router, an `initCustomMetrics` function defines the custom metric and begins to persist custom metrics on an interval.

```
import {DEFAULT_INTERVAL, SYS_PROP_PERF_ENABLED, SYS_PROP_PERF_INTERVAL} from './constants';

const shouldPersistMetrics = SYS_PROP_PERF_ENABLED === 'true';
const intervalDuration = SYS_PROP_PERF_INTERVAL ? SYS_PROP_PERF_INTERVAL : DEFAULT_INTERVAL;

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

This code also adds an event listener for the `unload` event, which prevents the window from closing while any remaining metrics that still need to be processed are persisted.

This example keys off of two `sys_properties` stored in the Platform to toggle persistence on or off and to set the timing interval for persisting client interactions.

```
// Sys Props
export const SYS_PROP_PERF_INTERVAL =
	window.ux_globals.libuxf.sysprops['glide.uxf.lib.performance.monitoring.interval'];
export const SYS_PROP_PERF_ENABLED =
	window.ux_globals.libuxf.sysprops['glide.uxf.lib.performance.monitoring.enabled'];
```

**Note:** Glide system properties prefixed with `glide.uxf.lib.` are automatically added to the `window.ux_globals.libuxf.sysprops` object on UXF built experiences.

## Setting the interaction ID and marking the event

Next, set an interaction ID and mark the `NAVIGATE` event. In the case of the `sn-canvas-core` component, this happens when the URL is updated.

```
const updateUrl = (
	selectedContent,
	coeffects
) => {
	const url = getUrlFromSelectedContent(selectedContent);
	const { host, action } = coeffects;
    ...
	setInteractionId();
    mark(host, getInteractionId(action.meta), 'NAVIGATE', { referrer: url });
    ...
};
```

This example marks the event using the interaction ID from the `action.meta` that is destructured from the `coeffects` object, and not the interaction ID on the window object. This ensures that the right events are applied with the correct request headers.

## Gathering and persisting your interactions

The final step is to gather and persist the interactions you marked. In this example, you measure when a List or Form component \(the hero components\) become interactive. The two connected components, `now-record-form-connected` and `now-record-list-connected`, mark their own `HERO_INTERACTIVE` events after they finish fetching data and fully render their child components.

The following example filters marks down to only the ones you want to persist. It then formats the marks, pushes them into a results array, and persists them to the Platform.

```
let startIdx = 0;

const getInteractions = idx => {
	const marks = getMarks().filter(
		item => item.event === HERO_INTERACTIVE || item.event === NAVIGATE
	);
	const results = [];
	let mark = marks[idx];
	let navigation = false;
	let lastNotableIdx = startIdx;

	while (mark) {
		if (mark.event === metrics.HERO_INTERACTIVE) {
			if (getIsPageLoad()) {
				results.push({
					mark,
					type: PAGE_LOAD,
					interactionId: shiftInteractionStack()
				});
				setIsPageLoad(false);
				lastNotableIdx = ++idx;
			} else if (navigation) {
				results.push({
					mark,
					type: NAVIGATION,
					navigation: marks[lastNotableIdx],
					interactionId: shiftInteractionStack()
				});
				lastNotableIdx = ++idx;
			}
		}

		if (mark.event === NAVIGATE) {
			navigation = true;
			lastNotableIdx = idx;
		}

		mark = marks[++idx];
	}

	if (lastNotableIdx !== startIdx) startIdx = lastNotableIdx;

	return results;
};
```

## Persisting to the Platform

The final step is to persist the metrics to the Platform. The following is an example of the code used in the UXF router.

```
const createQueryFromInteractions = interactions => {
	return interactions.map(interaction => ({
		query: mutation,
		variables: {
			interaction: {
				interactionId: interaction.interactionId,
				application: window.ux_globals.pageSettings.name.displayValue
					? window.ux_globals.pageSettings.name.displayValue
					: 'UXF',
				name: interaction.mark.componentName,
				type: interaction.type,
				referrer: getReferrer(interaction),
				uiPolicyTime: 0,
				clientScriptsTime: 0,
				timeToInteraction:
					interaction.mark.markTime -
					((interaction.navigation && interaction.navigation.markTime) || 0),
				...getPageLoadTimes(interaction)
			}
		}
	}));
};

export default function persistMetrics(persistenceUrl = '/api/now/graphql') {
	const interactions = getInteractions(startIdx);

	if (!interactions.length) return;

	fetch(persistenceUrl, {
		keepalive: true,
		credentials: 'same-origin',
		method: 'POST',
		headers: {
			'Content-Type': 'application/json',
			'X-Transaction-Source': window.transaction_source,
			'X-UserToken': window.g_ck
		},
		body: JSON.stringify(createQueryFromInteractions(interactions))
	});
}
```

## Summary

Persisting client interactions helps analyze user behavior in your experiences. This example illustrates an end-to-end workflow for capturing user data efficiently. Although this case focuses on measuring page load times, you can use these APIs to perform A/B testing, test new UI layouts, or handle other client interactions.

