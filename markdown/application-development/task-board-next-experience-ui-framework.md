---
title: Task board example
description: Build a simple task board with draggable cards and drop-target lanes, and learn how to share drag-and-drop behaviors across components.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/task-board-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 3
keywords: [task board example, initial state, properties, behaviors, drag and drop]
breadcrumb: [Examples, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Task board example

Build a simple task board with draggable cards and drop-target lanes, and learn how to share drag-and-drop behaviors across components.

This intermediate-level example builds on main concepts and the basic examples. It creates a simple task board where a user can drag a card and drop it on a different lane.

The finished task board displays a row of lanes, each with a header and a stack of draggable cards.

## Specs

The design has three components:

-   `example-task-board` — the main component for the task board.
-   `example-lane` — creates a lane with a title and renders the cards within itself.
-   `example-card` — renders a card with a title and defines its lane as a property.

The spec diagram shows the task board's lane columns side by side, each containing a header and a vertical stack of card components.

## Set up the example

The example components are available in the UI Framework on Next Experience repository. Follow the steps in the repository's README to set up and run `task-board-example` locally:

```
npm run start:taskBoardExample
```

## Initial state of the component

`setInitialState` in the `createCustomElement` configuration feeds in the default `lanes` and `cards` for the component.

```
import {LANES, CARDS} from '../constants';

createCustomElement('example-task-board', {
	//...
	setInitialState() {
		return {
			lanes: LANES,
			cards: CARDS
		};
	}
	//...
});
```

The values returned from `setInitialState` are available on `state` in the renderer. The example destructures `lanes` and `cards` off `state` in the view and uses them to render lanes and cards.

```
export default (state, {dispatch}) => {
	const {lanes, cards} = state;
	return (
		<div className="task-board">
			{lanes.map(lane => {
				return (
					<div className="lane-container">
						<example-lane
							key={lane.laneId}
							laneId={lane.laneId}
							title={lane.title}
							cards={cards.filter(card => card.lane === lane.laneId)}
						/>
					</div>
				);
			})}
		</div>
	);
};
```

Use `setInitialState` only to feed in the default configuration for a component. Define properties for anything that will be updated and trigger a rerender.

## Component properties

Properties for a component are defined in the options configuration when you create a new custom element.

The following code is from `example-card/card.js`:

```
createCustomElement('example-card', {
	//...
	properties: {
		cardId: {
			default: 0,
			reflect: false
		},
		title: {},
		lane: {}
	}
	//...
});
```

Each property for the element is defined as a key on the `properties` object. You can configure a property by providing options — for example, a `default` value, or setting `reflect` to `true` to reflect the property as an attribute on the component in the DOM.

Properties are passed from a parent component to a child component. In `example-lane/view.js`, the `example-card` component accepts properties such as `card-id`, `title`, and `lane`. These properties are passed to `example-card` from `example-lane` for each card in that lane's list of cards.

```
export default (state, {dispatch}) => {
	const {
		properties: {title, cards}
	} = state;
	return (
		<div className="lane">
			<header>{title}</header>
			{cards.map(card => (
				<example-card key={card.cardId} card-id={card.cardId} title={card.title} lane={card.lane} />
			))}
		</div>
	);
};
```

## Add drag-and-drop behavior

The example makes `example-card` draggable and `example-lane` the dropzone for cards. It does this by creating shared behaviors for the drag and drop components.

The following code is from `behaviors/dragDropBehaviors.js`:

```
export const dropBehavior = {
	name: 'dropBehavior',
	eventHandlers: [
		{
			events: ['dragover'],
			effect({
				action: {
					payload: {event}
				}
			}) {
				event.preventDefault();
			}
		},
		{
			events: ['drop'],
			effect(coeffects) {
				const {
					action: {
						payload: {options, event}
					}
				} = coeffects;
				const data = JSON.parse(event.dataTransfer.getData('application/json'));
				options.onDrop(data, coeffects);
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
			effect(coeffects) {
				const {
					action: {
						payload: {options, event}
					}
				} = coeffects;
				const data = options.getData(coeffects);
				event.dataTransfer.setData('application/json', JSON.stringify(data));
			}
		}
	]
};
```

The example applies `dragBehavior` to `example-card` so cards are draggable. The behavior attaches the `dragstart` event to the element, and `example-card` passes options to the behavior telling it what data to attach to the drag event:

```
createCustomElement('example-card', {
	// ...
	properties: {
		cardId: {
			default: 0,
			reflect: false
		},
		title: {},
		lane: {}
	},
	behaviors: [
		{
			behavior: dragBehavior,
			options: {
				getData({properties: {cardId, lane}}) {
					return {cardId, lane};
				}
			}
		}
	]
});
```

The example applies `dropBehavior` to `example-lane`, which attaches the `dragover` and `drop` events to the element. When `example-lane` applies the behavior, it passes options that configure what to do when a card is dropped onto the lane. The `onDrop` method receives the card data that `example-card` previously attached in its `getData` method.

```
import {dropBehavior, DROPPED} from '../behaviors/dragDropBehaviors';

createCustomElement('example-lane', {
	//...
	behaviors: [
		{
			behavior: dropBehavior,
			options: {
				onDrop(
					card,
					{
						dispatch,
						properties: {laneId}
					}
				) {
					// ...
				}
			}
		}
	]
});
```

