---
title: Agent assist example
description: Build an agent-assist component that searches the kb\_knowledge table for matching articles using an HTTP effect, for use in a Workspace contextual side panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/agent-assist-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [agent assist example, HTTP effect, kb\_knowledge, Workspace contextual side panel]
breadcrumb: [Examples, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Agent assist example

Build an agent-assist component that searches the kb\_knowledge table for matching articles using an HTTP effect, for use in a Workspace contextual side panel.

This advanced-level example builds on Main Concepts and the Counter example. It creates a simple agent-assist component that searches for articles in the `kb_knowledge` table. You can place the component on a Workspace form using the contextual side panel; the value from the short description field is used as the search term.

HTTP effect is used to request items from the `kb_knowledge` table using Table APIs, and Now Design System components give it an attractive appearance.

The finished agent-assist component displays a search field and a scrollable list of matching knowledge articles. Each article shows a short description and a snippet of the article body.

## Specs

The design is divided into two main components:

-   `example-agent-assist` — the main component for agent assist.
-   `agent-assist-item` — renders individual items using props received from `example-agent-assist`.

```
// The main component, exported and added to the document
// Look at src/agent-assist-example/agent-assist/agentAssist.js
<example-agent-assist/>

// Receives the props and renders the items
// Look at src/agent-assist-example/agent-assist-item/agentAssistItem.js
<agent-assist-item
	article-short-description={item.short_description}
	article-body={item.text}
	item-id={item.sys_id}
	ref={item.sys_id}
/>
```

The spec diagram shows the search input at the top of the panel and a repeating item template below it. The short description renders as a heading and the article body renders as supporting text.

## Set up the example

The example components are available in the UI Framework on Next Experience repository. Follow the steps in the repository's README to set up and run `agent-assist-example` locally:

```
npm run start:agentAssistExample
```

## HTTP effect

In this example, the `SEARCH_REQUESTED` action is dispatched with `searchString` in the payload. The handler builds the query to use and updates `searchString` in state using the `updateState` helper.

The `KB_KNOWLEDGE_FETCH_REQUESTED` action is then dispatched with a payload containing `table`, `sysparm_query`, and `sysparm_limit`, which are used as `pathParams` and `queryParams` in `createHttpEffect`.

`KB_KNOWLEDGE_FETCH_STARTED` is dispatched when the request starts, and is used to set the loading indicator. On success, `KB_KNOWLEDGE_FETCH_SUCCESS` is dispatched, which copies the result from the response payload into `result` in state.

If the request fails, `KB_KNOWLEDGE_FETCH_FAILED` is dispatched, which logs the failure to the console and resets the `loading` and `result` values in state.

```
[SEARCH_REQUESTED]: ({dispatch, updateState, action}) => {
		const {
			payload: {searchString}
		} = action;
		const sysparm_query = `short_descriptionLIKE${searchString}^ORtextLIKE${searchString}`;
		updateState({searchString});
		dispatch(KB_KNOWLEDGE_FETCH_REQUESTED, {
			table: KB_KNOWLEDGE_TABLE,
			sysparm_query,
			sysparm_limit: NUMBER_OF_RECORDS_FETCH
		});
	},
	[KB_KNOWLEDGE_FETCH_REQUESTED]: createHttpEffect(KB_KNOWLEDGE_REST_URL, {
		pathParams: ['table'],
		queryParams: ['sysparm_query', 'sysparm_limit'],
		startActionType: KB_KNOWLEDGE_FETCH_STARTED,
		successActionType: KB_KNOWLEDGE_FETCH_SUCCESS,
		errorActionType: KB_KNOWLEDGE_FETCH_FAILED
	}),
	[KB_KNOWLEDGE_FETCH_STARTED]: ({updateState}) => {
		updateState({isLoading: true});
	},
	[KB_KNOWLEDGE_FETCH_SUCCESS]: ({action, updateState}) => {
		const {
			payload: {result = []}
		} = action;
		updateState({
			isLoading: false,
			result
		});
	},
	[KB_KNOWLEDGE_FETCH_FAILED]: ({action, updateState}) => {
		const {
			type,
			payload: {
				statusText,
				data: {
					error: {message}
				}
			}
		} = action;
		console.error(`[${type}] ${statusText}: ${message}!`); // eslint-disable-line no-console
		updateState({isLoading: false, result: []});
	}
```

