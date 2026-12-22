---
title: Interceptors
description: Interceptors are functions you can use to isolate cross-cutting concerns when executing effects and to simplify effect functions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/interceptors-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [interceptors, coeffects, effects, context object]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Interceptors

Interceptors are functions you can use to isolate cross-cutting concerns when executing effects and to simplify effect functions.

Interceptors are functions you can use to isolate cross-cutting concerns when executing effects and to simplify effect functions. They wrap the effect with before and after functions that build up the `coeffects` object or add effects to the pipeline dynamically.

## The context object

Interceptor functions take a single argument, `context`.

```
{
    // coeffects will be passed as the last argument to each effect in the array
    coeffects: Object,
    // an array of effects to be executed
    effects: Array<Effect>
}
```

The return value of each interceptor function is a new context object. These objects let you isolate randomness from the effect function for things like timestamps and GUIDs by creating them inside the interceptor and adding them to the `coeffects` object. Coeffects are the last argument passed into the effect.

The following example logs a timestamp using an interceptor that creates the timestamp and passes it to the effect through `coeffects`.

```
// Effect function to log a timestamp
function logTimestamp(logFn, coeffects) {
	const {timestamp} = coeffects;
	logFn(timestamp);
}

// Interceptor that creates a timestamp and passes it to the effect via coeffects
function addTimestampInterceptor(context) {
	return {
		...context,
		coeffects: {
			...context.coeffects,
			timestamp: Date.now()
		}
	};
}

createCustomElement('my-component', {
	/* ...component configuration */
	actionHandlers: {
		TIMESTAMP_LOGGED: {
			effect: logTimestamp,
			args: [console.log],
			interceptors: [addTimestampInterceptor]
		}
	}
});
```

This approach also makes testing effect functions simpler.

## Interceptor pipeline

Interceptors passed into the effect can also be an object with two properties: before and after.

```
{
    // Before effect function is added to the effects array
    before: context => ({...context}),
    // After effect function is added to the effects array
    after: context => ({...context})
}
```

The main effect is wrapped in an interceptor that adds the effect function to the array of effects to be processed. Writing after interceptors lets you conditionally add effects to, or remove them from, the array.

Before and after interceptors, along with the effect, create the interceptor pipeline.

```
(Int1:before) -> (Int2:before) -> (AddEffectInt) -> (Int2:after) -> (Int1:after)
```

