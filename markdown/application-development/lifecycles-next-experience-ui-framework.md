---
title: Next Experience UI Framework component lifecycles
description: UI Framework components dispatch actions when web component and custom lifecycle callbacks, such as connectedCallback, execute. You handle lifecycle actions the same way you handle your own custom actions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/lifecycles-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 4
keywords: [lifecycle action handlers, COMPONENT\_CONNECTED, COMPONENT\_ERROR\_THROWN, UI Framework on Next Experience]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework component lifecycles

UI Framework components dispatch actions when web component and custom lifecycle callbacks, such as `connectedCallback`, execute. You handle lifecycle actions the same way you handle your own custom actions.

You can handle lifecycles just like you handle your own custom actions: add an action handler under the `actionHandlers` key in the component configuration. UI Framework exports the lifecycle names from `@servicenow/ui-core` under the `actionTypes` export.

```
import {createCustomElement, actionTypes} from '@servicenow/ui-core';
const {COMPONENT_RENDERED} = actionTypes;

createCustomElement('example-something', {
	//...
	actionHandlers: {
		[COMPONENT_RENDERED]: {
			effect({state, host}) {
				console.log(state, host);
			}
		}
	}
});
```

**Note:** Lifecycle action handlers contain all the same action handler coeffects as other action handlers.

## Previous state and properties

`COMPONENT_DOM_READY`, `COMPONENT_DOM_TREE_READY`, `COMPONENT_RENDER_REQUESTED`, `COMPONENT_RENDERED`, and `COMPONENT_TREE_RENDERED` have two additional fields in their `action.payload`: `previousRenderProperties` and `previousRenderState`. These fields contain the values from the last render. In `COMPONENT_RENDER_REQUESTED`, that means the most recent render that occurred. In `COMPONENT_DOM_READY`, `COMPONENT_DOM_TREE_READY`, `COMPONENT_RENDERED`, and `COMPONENT_TREE_RENDERED`, that means the render previous to the one that just happened. The initial value for both fields is an empty object.

For lifecycles that include previous state and properties, the `action.meta` object also includes the boolean field `firstRenderOnConnect`. This field indicates whether this is the first lifecycle call since the component connected.

## Lifecycle actions

The following list describes all the lifecycle actions.

`COMPONENT_CONNECTED`

UI Framework dispatches `COMPONENT_CONNECTED` when an element is appended into a document-connected element. It can be dispatched more than once.

-   The view is not guaranteed to have been rendered.
-   Initial properties have been set.

`COMPONENT_BOOTSTRAPPED`

UI Framework dispatches `COMPONENT_BOOTSTRAPPED` once, after an element is initially connected and bootstrapped. Use this lifecycle action to run setup code, such as fetching resources.

-   The view is not guaranteed to have been rendered.
-   Initial properties have been set.

`COMPONENT_DOM_READY`

UI Framework dispatches `COMPONENT_DOM_READY` once a component has connected and rendered. In this effect handler, the view is guaranteed to exist, so this is where you should perform any DOM retrieval or manipulation.

`COMPONENT_DOM_TREE_READY`

Next Experience UI Framework dispatches `COMPONENT_DOM_TREE_READY` once a component has connected, rendered, and all child components have also connected and rendered. In this effect handler, the view is guaranteed to exist along with any child components. Perform DOM measurements here if you have child Next Experience UI Framework components rendered.

`COMPONENT_PROPERTY_CHANGED`

UI Framework dispatches `COMPONENT_PROPERTY_CHANGED` when a property value is set after the initial bootstrapping.

`COMPONENT_PROPERTY_CHANGED` includes a few extra values in its action payload. You can use these values to determine which property changed and how it changed:

-   `name` - The name of the property that changed.
-   `previousValue` - The value of the property before the change.
-   `value` - The new value of the property.

`COMPONENT_RENDER_REQUESTED`

UI Framework dispatches `COMPONENT_RENDER_REQUESTED` before a component's `view()` is called. Within this lifecycle action handler, you can prevent the upcoming render from occurring by calling `coeffects.action.preventDefault()`.

`COMPONENT_RENDERED`

UI Framework dispatches `COMPONENT_RENDERED` after a component's `view()` is called and the DOM has been patched with the new render content.

`COMPONENT_TREE_RENDERED`

UI Framework dispatches `COMPONENT_TREE_RENDERED` after a component's `view()` is called, the DOM has been patched with the new render content, and all child components have also finished patching their DOM.

`COMPONENT_DISCONNECTED`

UI Framework dispatches `COMPONENT_DISCONNECTED` when an element is disconnected from the document's DOM. Just like `COMPONENT_CONNECTED`, this lifecycle can be dispatched more than once.

-   The view is not guaranteed to still exist.
-   The component has been removed from the DOM.

`COMPONENT_ERROR_THROWN`

UI Framework dispatches `COMPONENT_ERROR_THROWN` when an error occurs as a result of executing component author code.

```
import {createCustomElement, actionTypes} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const {COMPONENT_ERROR_THROWN} = actionTypes;
const view = (state, {dispatch, updateProperties, updateState}) => {
	return <div>Hello World</div>;
};

createCustomElement('example-foo', {
	renderer: {type: snabbdom},
	view,
	actionHandlers: {
		[COMPONENT_ERROR_THROWN]: ({action: {payload}}) => {
			// Do something when an error happens
			console.log(payload);
		}
	}
});
```

The payload of `COMPONENT_ERROR_THROWN` has the following properties:

-   `host` - The host element where the error happened.
-   `location` - Where the error was thrown.
-   `details` - Additional details about the error and the location.
-   `error` - The caught `Error` object.

## Error locations

UI Framework on Next Experience provides error locations to identify where an error occurred. You can import these error locations, which are passed to the payload of `COMPONENT_ERROR_THROWN`, from `@servicenow/ui-core`.

```
import {errorLocations} from '@servicenow/ui-core';
const {EVENT, LIFECYCLE} = errorLocations;
```

The following error locations are available:

-   `EFFECT`
-   `EVENT`
-   `INITIAL_STATE`
-   `INTERCEPTOR`
-   `LIFECYCLE`
-   `PROPERTY`
-   `RENDERER`
-   `TRANSFORM_STATE`
-   `VIEW`

The following example shows where UI Framework threw an error from an event handler effect. The component uses `COMPONENT_ERROR_THROWN` to handle the error.

```
import {createCustomElement, actionTypes, errorLocations} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const {COMPONENT_ERROR_THROWN} = actionTypes;
const view = (state, {dispatch, updateProperties, updateState}) => {
	return <div>Hello World</div>;
};

createCustomElement('example-foo', {
	renderer: {type: snabbdom},
	view,
	actionHandlers: {
		[COMPONENT_ERROR_THROWN]: ({action}) => {
			const {
				payload: {location, error, details}
			} = action;
			if (location === errorLocations.EVENT) {
				// Do something here
				console.log('Error in event handler: ', {error, details});
			}
		}
	},
	eventHandlers: [
		{
			events: ['click'],
			effect(coeffects) {
				throw new Error('Error in event handler');
			}
		}
	]
});
```

