---
title: Composing components with user markup
description: Use the slot feature to create simple or named slots in your component. Users can replace slots with their own markup and style it from either side of the shadow boundary.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/user-markup-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [slots, named slots, light DOM, slotted]
breadcrumb: [Recipes, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Composing components with user markup

Use the slot feature to create simple or named slots in your component. Users can replace slots with their own markup and style it from either side of the shadow boundary.

As a component author, you will often need your component to render dynamic content that users define, so that users can customize it.

The `<slot>` feature enables you to create a simple slot or a named slot in your component that is replaced by user-provided markup.

This recipe shows how to use slots to create a `flash-card` component. The `flash-card` component uses named slots that users replace with their own version.

## Creating the flash-card component with slots

Like any other UI Framework on Next Experience component, create a new element using the `createCustomElement` API.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';
import styles from './flash-card.scss';
import view from './view';

createCustomElement('example-flash-card', {
	renderer: {type: snabbdom},
	view,
	styles
});
```

Create the view with named slots, and assign the following values to the `flash-card` component:

-   Title - Title of the card
-   Description - Description of the element
-   Attributes - Attributes of the element, if any

```
// view.js
export default () => (
	<div className="card">
		<summary>
			<span className="card-title">
				<slot name="title" />
			</span>
			<span>
				<slot name="desc" />
			</span>
		</summary>
		<div className="card-attributes">
			<h4>
				<span>Attributes</span>
			</h4>
			<slot name="attr">
				<p>None</p>
			</slot>
		</div>
	</div>
);
```

This creates the layout of the `example-flash-card` component, with slots where the user fills in details.

Default slot markup can be provided in the content that gets replaced by the markup the user provides. For example, `<slot name="attr">` has a default of `<p>None</p>`.

## Using slots

Use the component to create a new flash card. Users can provide markup using the named slots by adding `slot=<name>` to their element, which replaces the default slot when the component renders.

```
//view.js

import {Fragment} from '@servicenow/ui-renderer-snabbdom';
const renderAttributes = attributes => (
	<dl slot="attr">
		// renders atttibutes provided
		{attributes.map(attr => {
			return (
				<Fragment>
					<dt>
						<span>{attr.title}</span>
					</dt>
					<dd>{attr.description}</dd>
				</Fragment>
			);
		})}
	</dl>
);

// cards is an array of cards
export default ({cards}) => (
	<div className="card-list">
		{cards.map(card => (
			<example-flash-card>
				// Passing in the name of the card replacing
				<span slot="title">{card.title}</span>
				// Passing in the description of the card
				<span slot="card-description">{card.description}</span>
				// if attributes are provided, render the attributes list
				{card.attributes && card.attributes.length && renderAttributes(card.attributes)}
			</example-flash-card>
		))}
	</div>
);
```

The flash card that explains the `<canvas>` element is created. Slots are replaced with the markup in `example-flash-card` to add the title, description, and attributes.

## Slots and styles

There are two places to style the elements added to the slot:

-   The component where the elements are added, in the light DOM
-   The component that is defining the slot

In the first case, users can style the markup they provide to replace the slots. The user-provided markup is outside the shadow root of the component defining the slot and is the real child of that component. This markup replaces the slot in the light DOM.

In the second case, the component author can use the `::slotted()` pseudo-element to style the elements that have been placed into a slot.

## Example using slots

See the Flash cards example, which uses `slot`. This example also uses both approaches for styling the elements in a slot.

