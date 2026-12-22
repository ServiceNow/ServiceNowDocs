---
title: Next Experience UI Framework event handlers
description: Native event handlers execute effects in response to DOM events. You define them as part of a component's configuration, and the default target is host.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/event-handlers-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 1
keywords: [event handlers, capture, UI Framework on Next Experience]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework event handlers

Native event handlers execute effects in response to DOM events. You define them as part of a component's configuration, and the default target is `host`.

Native event handlers execute effects in response to DOM events. You define them as part of the component configuration. The default target is `host`. You can optionally define a target node or a query selector that selects a node from the `document`.

```
import {createCustomElement} from '@servicenow/ui-core';

createCustomElement('example-something', {
	eventHandlers: [
		{
			events: ['click'],
			effect({
				action: {
					payload: {event, host}
				}
			}) {
				console.log(event);
			}
		},
		{
			events: ['mousemove', 'mouseup'],
			effect({
				action: {
					payload: {event, host}
				}
			}) {
				console.log(event);
			},
			target: document
		}
	]
});
```

## Capture

`eventHandlers` can define a capture property with a value of `true` for instructing UI Framework on Next Experience to add the event listener, passing a `useCapture` argument of `true` to [addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener).

```
import {createCustomElement} from '@servicenow/ui-core';

createCustomElement('example-something', {
  eventHandlers: [{
    events: ['click'],
    effect({action: {payload: {event, host}}}) {
      console.log(event);
    },
    target: document,
    capture: true
  }]
});
```

For an example of event handler usage, see the shared behaviors recipe.

