---
title: Using action modifiers
description: Use action modifiers to regulate how frequently an action's effect handler runs when the action is dispatched at a high rate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/action-modifiers-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 4
keywords: [action modifiers, debounce, throttle, action handlers]
breadcrumb: [Recipes, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Using action modifiers

Use action modifiers to regulate how frequently an action's effect handler runs when the action is dispatched at a high rate.

When a dispatched action is invoked at a high frequency and you want to regulate how often its effect handler runs, use action modifiers.

In summary:

-   Use `debounce` to delay the invocation of an effect handler and batch the action metadata for when it eventually executes.
-   Use `throttle` to limit how often an effect handler runs within a given period of time.

## Sample component

The following example demonstrates the behavior of the `debounce` and `throttle` action modifiers. It covers these use cases:

-   No action modifier specified
-   `debounce` action modifier with no `delay`
-   `debounce` action modifier with a 1000 ms `delay`
-   `debounce` action modifier with a 2000 ms `delay`
-   `debounce` action modifier with a 2000 ms `delay` and a `maxWait` of 1000 ms
-   `debounce` action modifier with a 2000 ms `delay` and a `maxWait` of 2000 ms
-   `debounce` action modifier with a 2000 ms `delay` and a `maxWait` of 3000 ms
-   `throttle` action modifier with a `limit` of 1000 ms
-   `throttle` action modifier with a `limit` of 2000 ms
-   `throttle` action modifier with a `limit` of 3000 ms

Each use case adds a button with an on-click behavior that dispatches an action with the corresponding modifier, along with an effect handler for that action. Each time you click a button, the component dispatches the action five times at an interval of 900 ms.

Both the dispatch calls and the effect handlers log the invocation time to the browser console. Use these observations to apply the behavior to your own use cases.

Use the following code sample in your local setup:

```
import { createCustomElement } from "@servicenow/ui-core";
import snabbdom from "@servicenow/ui-renderer-snabbdom";

/* ACTION TYPES */
const NO_MODIFIER = "NO_MODIFIER";
const DEBOUNCE_DELAY_0 = "DEBOUNCE_DELAY_0";
const DEBOUNCE_DELAY_1000 = "DEBOUNCE_DELAY_1000";
const DEBOUNCE_DELAY_2000 = "DEBOUNCE_DELAY_2000";
const DEBOUNCE_DELAY_2000_MAX_1000 = "DEBOUNCE_DELAY_2000_MAX_1000";
const DEBOUNCE_DELAY_2000_MAX_2000 = "DEBOUNCE_DELAY_2000_MAX_2000";
const DEBOUNCE_DELAY_2000_MAX_3000 = "DEBOUNCE_DELAY_2000_MAX_3000";
const THROTTLE_LIMIT_1000 = "THROTTLE_LIMIT_1000";
const THROTTLE_LIMIT_2000 = "THROTTLE_LIMIT_2000";
const THROTTLE_LIMIT_3000 = "THROTTLE_LIMIT_3000";
const getTime = () => {
	const time = new Date(Date.now());
	return `time::${time.getHours()}:${time.getMinutes()}:${time.getSeconds()}.${time.getMilliseconds()}`;
};
const customLog = (content) => console.log(`%c${content}`, "color:#b0e1ce");
const effect = ({ action: { type }, collated }) => {
	customLog(`- : * : EFFECT HANDLER  : ${type} :: ${getTime()} `);
	collated &&
		customLog(
			`COLLATED ACTION PAYLOAD:\n${JSON.stringify(collated, null, `\t`)}`
		);
};
const modifier = { name: "debounce", collate: true };
/* VIEW Function */
const view = (state, { dispatch }) => {
	/** testDispatch: Takes action types & number of times it needs be
	 * called at an interval
	 * @param  {} type : type of the action
	 * @param  {} counter=5 : number of times it needs to be invoked
	 * @param  {} interval=900 : interval in milliseconds at which successive dispatch needs to be invoked
	 */
	const testDispatch = (type, counter = 5, interval = 900) => {
		if (counter > 0) {
			setTimeout(() => {
				console.log(
					`+ : ${6 - counter} : ACTION DISPATCH : ${type} :: ${getTime()}`
				);
				dispatch(type, { date: Date.now() });
				testDispatch(type, counter - 1);
			}, interval);
		}
	};
	return (
		<div>
			<p>
				{" "}
				Please check the results in the <strong>console</strong>
			</p>
			<button
				id="btn0"
				on-click={() => {
					console.clear();
					testDispatch(NO_MODIFIER);
				}}
			>
				{" "}
				Click for No Modifier
			</button>
			<br />
			<br />
			<button
				id="btn0"
				on-click={() => {
					console.clear();
					testDispatch(DEBOUNCE_DELAY_0);
				}}
			>
				{" "}
				Click for Debounce: Delay 0
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(DEBOUNCE_DELAY_1000);
				}}
			>
				{" "}
				Click for Debounce: Delay 1
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(DEBOUNCE_DELAY_2000);
				}}
			>
				{" "}
				Click for Debounce: Delay 2
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(DEBOUNCE_DELAY_2000_MAX_1000);
				}}
			>
				{" "}
				Click for Debounce: Delay 2 & MaxWait 1
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(DEBOUNCE_DELAY_2000_MAX_2000);
				}}
			>
				{" "}
				Click for Debounce: Delay 2 & MaxWait 2
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(DEBOUNCE_DELAY_2000_MAX_3000);
				}}
			>
				{" "}
				Click for Debounce: Delay 2 & MaxWait 3
			</button>
			<br />
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(THROTTLE_LIMIT_1000);
				}}
			>
				{" "}
				Click for Throttle: limit 1
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(THROTTLE_LIMIT_2000);
				}}
			>
				{" "}
				Click for Throttle: limit 2
			</button>
			<br />
			<button
				on-click={() => {
					console.clear();
					testDispatch(THROTTLE_LIMIT_3000);
				}}
			>
				{" "}
				Click for Throttle: limit 3
			</button>
		</div>
	);
};

createCustomElement("sn-action-modifier-demo", {
	renderer: { type: snabbdom },
	view,
	actionHandlers: {
		[NO_MODIFIER]: {
			effect,
		},
		[DEBOUNCE_DELAY_0]: {
			effect,
			modifier: { ...modifier, delay: 0 },
		},
		[DEBOUNCE_DELAY_1000]: {
			effect,
			modifier: { ...modifier, delay: 1000 },
		},
		[DEBOUNCE_DELAY_2000]: {
			effect,
			modifier: { ...modifier, delay: 2000 },
		},
		[DEBOUNCE_DELAY_2000_MAX_1000]: {
			effect,
			modifier: { ...modifier, delay: 200, maxWait: 1000 },
		},
		[DEBOUNCE_DELAY_2000_MAX_2000]: {
			effect,
			modifier: { ...modifier, delay: 2000, maxWait: 2000 },
		},
		[DEBOUNCE_DELAY_2000_MAX_3000]: {
			effect,
			modifier: { ...modifier, delay: 2000, maxWait: 3000 },
		},
		[THROTTLE_LIMIT_1000]: {
			effect,
			modifier: { name: "throttle", limit: 1000 },
		},
		[THROTTLE_LIMIT_2000]: {
			effect,
			modifier: { name: "throttle", limit: 2000 },
		},
		[THROTTLE_LIMIT_3000]: {
			effect,
			modifier: { name: "throttle", limit: 3000 },
		},
	},
});

```

