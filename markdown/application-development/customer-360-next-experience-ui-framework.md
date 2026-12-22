---
title: Customer 360 example
description: Build a customer-360 card component that fetches caller details for an incident using an HTTP effect, for use as a Workspace ribbon component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/customer-360-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [customer 360 example, HTTP effect, incident table, Workspace ribbon]
breadcrumb: [Examples, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Customer 360 example

Build a customer-360 card component that fetches caller details for an incident using an HTTP effect, for use as a Workspace ribbon component.

This advanced-level example builds on main concepts and the counter example. The component accepts `table` and `sysid` as properties. When the table is `incident`, the component uses the `caller_id` field to fetch the caller's details and display them in a card. You can configure the card component as a ribbon component on the Workspace form.

HTTP effect is used to fetch the user's details using Table APIs, and Now Design System components give the card an attractive appearance.

The finished component displays a card with the caller's name, along with supporting details retrieved from the user record.

## Specs

`example-customer-360` is the main component for rendering the customer-360 card.

```
// The main component, exported and added to the document
// Look at src/customer-360-example/customer360.js
<example-customer-360 table="incident" sysid="85071a1347c12200e0ef563dbb9a71c1" />
```

The spec diagram shows the card layout: an avatar area at the top followed by the caller's name and contact details pulled from the user record.

## Set up the example

The example components are available in the UI Framework on Next Experience repository. Follow the steps in the repository's README to set up and run `customer360Example` locally:

```
npm run start:customer360Example
```

## HTTP effect

In this example, the `getHttpEffect` factory function returns the action handler object produced by `createHttpEffect`. The `successActionType` and `errorActionType` are passed to `createHttpEffect` from different custom action handlers defined in the component.

```
const getHttpEffect = ({successActionType, errorActionType}) => {
	return createHttpEffect('/api/now/table/:table/:sysId', {
		pathParams: ['sysId', 'table'],
		successActionType,
		errorActionType
	});
};
```

The following snippet shows how `INCIDENT_FETCH_REQUESTED` is dispatched with `sysId` and `table`. The action handler then executes, which triggers the HTTP effect already created by `getHttpEffect`.

```
{
	[actionTypes.COMPONENT_BOOTSTRAPPED]: ({
		dispatch,
		updateState,
		properties
	}) => {
		const {table, sysid} = properties;

		if (table === INCIDENT_TABLE && sysid) {
			updateState({isLoading: true});
			dispatch(INCIDENT_FETCH_REQUESTED, {sysId: sysid, table});
		}
	},
	[INCIDENT_FETCH_REQUESTED]: getHttpEffect({
		successActionType: INCIDENT_FETCH_SUCCEEDED,
		errorActionType: INCIDENT_FETCH_FAILED
	}),
	[INCIDENT_FETCH_SUCCEEDED]: ({dispatch, action, updateState}) => {
		const {
			payload: {result}
		} = action;

		if (result && result.caller_id && result.caller_id.value) {
			dispatch(USER_FETCH_REQUESTED, {
				sysId: result.caller_id.value,
				table: USER_TABLE
			});
		} else {
			updateState({isLoading: false});
		}
	}
}
```

