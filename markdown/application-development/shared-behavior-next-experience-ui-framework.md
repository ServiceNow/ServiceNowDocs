---
title: Shared behaviors
description: Decouple functionality that more than one component needs, such as drag-and-drop, into shared behaviors that any component can add through configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/shared-behavior-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [shared behaviors, behaviors, drag and drop, eventHandlers, actionHandlers]
breadcrumb: [Recipes, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Shared behaviors

Decouple functionality that more than one component needs, such as drag-and-drop, into shared behaviors that any component can add through configuration.

To reduce redundancy and increase maintainability, decouple functionality that is used in more than one component and move it out of that component.

Behaviors in Next Experience UI Framework enable you to decouple features and similar behaviors from your component and use them in different components while maintaining just one code base.

This recipe shows how you can decouple a drag-and-drop feature from a component and convert it into shareable behaviors that you can add to new components through configuration.

## Creating shared behaviors

Create two behaviors named `dragBehavior` and `dropBehavior`. This example uses the `eventHandlers` configuration hook to add event handlers to the host element. For more information about behaviors, see the Behaviors topic in the Advanced section of this guide.

```
export const DRAGGED_OVER = 'DRAGGED_OVER';
export const DROPPED = 'DROPPED';
export const DRAG_STARTED = 'DRAG_STARTED';

export const dropBehavior = {
	name: 'dropBehavior',
	eventHandlers: [
		{
			events: ['dragover'],
			effect({
				dispatch,
				action: {
					payload: {event}
				}
			}) {
				dispatch(DRAGGED_OVER, {event});
			}
		},
		{
			events: ['drop'],
			effect({
				dispatch,
				action: {
					payload: {event}
				}
			}) {
				dispatch(DROPPED, {event});
			}
		}
	]
};

export const dragBehavior = {
	name: 'dragBehavior',
	properties: {draggable: {default: 'true', reflect: true}},
	eventHandlers: [
		{
			events: ['dragstart'],
			effect({
				dispatch,
				action: {
					payload: {event}
				}
			}) {
				dispatch(DRAG_STARTED, {event});
			}
		}
	]
};
```

The shared behaviors are now ready for components to use.

## Adding behaviors to components

Use `actionHandlers` to handle actions dispatched by the `eventHandlers` defined in the behaviors. Create the `draggable` and `dropzone` components.

```
createCustomElement('example-draggable-component', {
	// ...
	behaviors: [
		{
			behavior: dragBehavior
		}
	],
	actionHandlers: {
		[DRAG_STARTED]({
			action: {
				payload: {event}
			}
		}) {
			console.log(event);
		}
	}
});

createCustomElement('example-dropzone-component', {
	// ...
	behaviors: [
		{
			behavior: dropBehavior
		}
	],
	actionHandlers: {
		[DROPPED]({
			action: {
				payload: {event}
			}
		}) {
			console.log(event);
		},
		[DRAGGED_OVER]({
			action: {
				payload: {event}
			}
		}) {
			console.log(event);
		}
	}
});
```

