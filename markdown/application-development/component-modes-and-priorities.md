---
title: Component modes and priorities
description: Component modes and priorities let you optimize application performance by controlling how and when individual components render, respond to changes, and initialize.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/component-modes-and-priorities.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 3
keywords: [component modes, now-mode, nowMode, component priority, nowPriority]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Component modes and priorities

Component modes and priorities let you optimize application performance by controlling how and when individual components render, respond to changes, and initialize.

An application can consist of hundreds or thousands of components. In many cases, not all components are active at once, and some components are more critical to the application than others. You can use component modes and priorities to optimize application performance by skipping or deferring non-critical tasks.

## Modes

Component modes are instructions to the framework, driven by the attribute or property `now-mode`/`nowMode`, that change how the component responds to actions and property or state changes. For example, a component that renders multiple tabs might `suspend` tabs that are currently in the background.

## Active mode

This is the default mode for components, and the framework uses it when you omit `now-mode`/`nowMode`.

```
<some-component /> <some-component now-mode="active" />
```

## Suspend mode

A mode value of `suspend` tells the component not to render in response to a property or state change. A suspended component still responds to actions and property changes, running all related lifecycles. It does not re-render until you unsuspend the component by removing the attribute/property or setting the value to `active`. The previous `view` contents remain in the DOM while the component is suspended. When a component transitions from suspended to active, it renders and reflects all updates. Use this mode when a component needs to remain visible but does not need to actively update.

```
import {componentModes} from '@servicenow/ui-core';

<some-component now-mode={componentModes.SUSPEND} />;
```

## Detach mode

A mode value of `detach` removes the component's `view` contents from the DOM entirely. A detached component does not respond to actions dispatched by descendent components, and it does not re-render when a property or state value changes. Additionally, the `COMPONENT_PROPERTY_CHANGED` lifecycle only fires for the `nowMode` property. All other property change actions are deferred until the component becomes active again. When a component transitions from detached to active, it re-renders with the latest properties and state. Use this mode for a component that needs to maintain some local state but does not need to currently display anything, such as a backgrounded tab panel.

```
import {componentModes} from '@servicenow/ui-core';

<some-component now-mode={componentModes.DETACH} />;
```

## Responding to mode changes

Components can respond to mode changes by specifying a `COMPONENT_PROPERTY_CHANGED` lifecycle action handler and checking whether `action.payload.name` is `nowMode`. Use `action.payload.previousValue` and `action.payload.value` to check the previous and current component mode, respectively.

```
import {createCustomElement, actionTypes, componentModes} from '@servicenow/ui-core';
const {COMPONENT_PROPERTY_CHANGED} = actionTypes;

createCustomElement('my-element', {
	properties: {
		name: {default: 'Fred'}
	},
	view({properties: {name}}) {
		return <p>Hello {name}!</p>;
	},
	actionHandlers: {
		[COMPONENT_PROPERTY_CHANGED]({
			action: {
				payload: {name, value, previousValue}
			}
		}) {
			if (name === 'nowMode') {
				if (previousValue === componentModes.DETACH && value === componentModes.ACTIVE) {
					// do something in response to the component changing from detach to
					// active mode
				} else if (previousValue === componentModes.DETACH && value === componentModes.ACTIVE) {
					// do something in response to the component changing from suspend to
					// active mode
				}
			}
		}
	}
});
```

## Priority

Component priority allows the framework to schedule the initialization of higher-priority components before lower-priority components. This can help with perceived performance for scenarios such as initial page load, because more important content becomes visible to the user sooner. Components that are rarely visible or not critical to the user's workflow are good candidates for low priority. Examples include tooltips, modals, and decorative icons.

Component priority only defers the initialization and first render that happens when the component connects. All other actions and lifecycles for a low-priority component follow the same timing model as normal-priority components.

The priority for a component instance is determined by the `now-priority`/`nowPriority` property. If the value is `low`, the component is considered low priority and its initialization is deferred. If you omit the value or set it to `medium`, the component initializes normally.

In the following example, `second-component` initializes before `first-component`.

```
import {createCustomElement, nowPriorityLevels} from '@servicenow/ui-core';

<first-component now-priority={nowPriorityLevels.LOW} />
<second-component now-priority={nowPriorityLevels.MEDIUM} />
```

A component can specify a default priority value for all instances by adding a property configuration entry for `nowPriority`.

```
import {createCustomElement, nowPriorityLevels} from '@servicenow/ui-core';

createCustomElement('low-priority-component', {
	properties: {
		nowPriority: {
			default: nowPriorityLevels.LOW
		}
	},
	view({properties: {name}}) {
		return <p>Hello {name}!</p>;
	}
});
```

With this configuration, any `low-priority-component` instance is considered low priority by default unless you instantiate it with a different value for the `now-priority`/`nowPriority` property.

