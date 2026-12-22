---
title: Checklist example
description: Build a checklist app that adds, edits, completes, and deletes items backed by the vtb\_task table. This example covers computed properties, actions and dispatch, HTTP effects, coeffects, and RTL behaviors.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/checklist-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 4
keywords: [checklist example, computed property, actions and dispatch, HTTP effect, coeffects, behaviors]
breadcrumb: [Examples, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Checklist example

Build a checklist app that adds, edits, completes, and deletes items backed by the vtb\_task table. This example covers computed properties, actions and dispatch, HTTP effects, coeffects, and RTL behaviors.

This advanced-level example builds on Main Concepts and the Counter example. It creates a checklist app. An end user can perform the following operations:

-   Add a new item
-   Mark an item as complete or incomplete
-   Edit the label of an item by double-clicking the label
-   Delete an item from the list
-   Filter the list using the action buttons in the footer

This example uses HTTP effect APIs to request items from the `vtb_task` table using Table APIs, and Now Design System components to give it an attractive appearance.

The finished checklist displays a list of task items with checkboxes and labels, and an input for adding new items. The footer shows the count of remaining items and filter buttons.

## Specs

The design is divided into two main components:

-   `example-checklist` — the main component for the checklist app.
-   `example-checklist-item` — renders individual items using props received from `example-checklist`.

```
// The main component, exported and added to the document
// Look at src/checklist-example/index.js
<example-checklist/>

// Receives the props and renders the items in the checklist
// Look at src/checklist-example/example-checklist/view.js
<example-checklist-item
	key={item.itemId}
	itemId={item.itemId}
	label={item.short_description}
	active={item.active}
/>
```

The spec diagram shows the checklist component broken out to a single item row. It highlights the label, the active checkbox, and the delete control that `example-checklist-item` renders for each item.

## Set up the example

The example components are available in the UI Framework on Next Experience repository. Follow the steps in the repository's README to set up and run `checklist-example` locally:

```
npm run start:checklistExample
```

## Using computed property

To show the number of incomplete items in the footer, the example defines a property called `itemsLeft` that computes the number of items marked incomplete. Every time an item is marked complete or incomplete, `itemsLeft` is re-evaluated on render with the updated value.

```
properties: {
	itemsLeft: {
		computed({items = []}) {
			return items.filter(item => !item.active).length;
		}
	}
	...
},
```

## Adding styles

To make the app look attractive, add styles to the component by importing the SCSS files created for each component and passing them to the `createCustomElement` configuration.

The `checklist.js` example does this as follows:

```
import styles from './checklist.scss';

createCustomElement('example-checklist', {
	// ...
	styles
	// ...
});
```

## Actions and dispatch

In the `actions.js` file for each component, define `actions` and `actionHandlers`. When an action is dispatched, it notifies the app that an event occurred, and the handlers associated with that action respond.

For example, in the checklist app, the `CHECKLIST_LOAD_REQUESTED` action is dispatched from `COMPONENT_BOOTSTRAPPED` of the `example-checklist` component. The action handler defined in `actions.js` responds by making an HTTP request to get the current user's details using the `api/now/ui/user/current_user` API.

```
export default {
	actionHandlers: {
		[actionTypes.COMPONENT_BOOTSTRAPPED]: ({dispatch}) => {
			dispatch(CHECKLIST_LOAD_REQUESTED);
		},
		[CHECKLIST_LOAD_REQUESTED]: createHttpEffect(URL_CURRENT_USER, {
			startActionType: CHECKLIST_LOAD_STARTED,
			successActionType: CHECKLIST_LOAD_SUCCEEDED
		})
		// ...
	}
};
```

## HTTP effect

The example uses HTTP effect to connect to the instance and perform CRUD operations on `vtb_task` using Table APIs. It also uses the `current_user` API to get the details of the currently logged-in user.

The `CHECKLIST_LOAD_REQUESTED` handler uses `createHttpEffect` to fetch the current user's details. On success, `CHECKLIST_LOAD_SUCCEEDED` is dispatched, which uses `user_sys_id` from the response to dispatch another action that fetches the tasks assigned to the user.

```
{
	// ...
	[CHECKLIST_LOAD_SUCCEEDED]: ({
		action: {
			payload: {result = {}}
		},
		dispatch,
		updateState
	}) => {
		const {user_sys_id: userSysId} = result;
		if (userSysId) {
			updateState({userSysId});
			dispatch(FETCH_ITEM_REQUESTED, {
				sysparm_fields: 'sys_id,short_description,active,assigned_to',
				sysparm_query: `assigned_to=${userSysId}^ORDERBYDESCsys_created_on`
			});
		} else {
			updateState({isLoading: false});
		}
	},
	[FETCH_ITEM_REQUESTED]: createHttpEffect(URL_TASK_TABLE, {
		queryParams: ['sysparm_fields', 'sysparm_query'],
		errorActionType: FETCH_ITEM_FAILED,
		successActionType: FETCH_ITEM_SUCCEEDED
	})
}
```

## Update state

The example updates state with the items fetched from the `vtb_task` table. The action handler for `FETCH_ITEM_SUCCEEDED` uses the response in the payload to update `items` in state with a declarative state update.

```
{
	//...
	[FETCH_ITEM_SUCCEEDED]: ({action, updateState}) => {
			const {
				payload: {result = []}
			} = action;
			updateState({isLoading: false});
			updateState({
				path: 'items',
				operation: declarativeOperations.CONCAT,
				value: result.map(item => ({
					short_description: item.short_description,
					active: item.active === 'true',
					itemId: item.sys_id
				}))
			});
		}
	//...
}
```

## Using coeffects

Action handlers receive `coeffects` as the last argument. The example uses coeffects to get the item from the action payload, updates state with it, and then dispatches an action to update the `vtb_task` table.

```
// destructures state, action, updateState and dispatch from coeffects to update
// the state with the item received in the payload and dispatch an action
// to update the item in the vtb_task table
[CHECKLIST_ITEM_UPDATED]: ({action, updateState, state, dispatch}) => {
	const {payload} = action;
	updateState({
		items: state.items.map(item =>
			item.itemId === payload.itemId
				? {
					...item,
					...action.payload
					}
				: {...item}
		)
	});
	dispatch(UPDATE_ITEM_REQUESTED, {
		data: {...payload},
		id: payload.itemId
	});
}
```

## Using behaviors

The example app includes the `@servicenow/behavior-rtl` behavior to support right-to-left languages in the app.

```
import rtlBehavior from '@servicenow/behavior-rtl';

// Register the behavior with example-checklist
createCustomElement('example-checklist', {
	//...
	behaviors: [{behavior: rtlBehavior}]
	//...
});
```

