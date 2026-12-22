---
title: Flash card example
description: Build a flash-card placeholder component using three named slots that consumers fill with their own markup, and learn how to style slotted content.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/flash-card-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 3
keywords: [flash card example, slots, Fragment, ::slotted, styles]
breadcrumb: [Examples, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Flash card example

Build a flash-card placeholder component using three named slots that consumers fill with their own markup, and learn how to style slotted content.

This intermediate-level example builds on Main Concepts and the Counter example. It creates a flash-card placeholder component using slots that consumers can fill with their own markup.

The finished flash cards display a title, a description, and an optional list of attributes rendered as a description list.

## Specs

The example has two main custom elements:

-   `<example-card-list>` — renders a list of cards.
-   `<example-flash-card>` — the main flash-card component that uses slots to create cards.

The `example-flash-card` component needs three named slots:

-   `<slot name="title">` — a placeholder for the flash card's title. In the example, the word `canvas` is provided to the `title` slot.
-   `<slot name="desc">` — a placeholder for a description of the element.
-   `<slot name="attr">` — a placeholder for attribute information about the element. You can fill this slot with any layout; the example uses a description list \(`<dl>`\) to add attributes. This slot also has a default of `<p>None</p>` when there are no attributes.

The spec diagram shows a single flash card broken into its three slot regions: the title at the top, the description in the middle, and the attributes list at the bottom.

## Set up the example

The example components are available in the UI Framework on Next Experience repository. Follow the steps in the repository's README to set up and run `flash-card-example` locally:

```
npm run start:flashCardExample
```

## Initial state of the component

The example uses `setInitialState` in the `createCustomElement` configuration to feed in the list of cards to build for this example. The `cards` property can then be destructured off `state` in the view.

```
//..
import {CARDS} from '../constants';

createCustomElement('example-card-list', {
	//..
	setInitialState() {
		return {
			cards: CARDS
		};
	}
	//..
});
```

Use `setInitialState` only to feed in the default configuration for a component. Define properties for anything that will be updated and trigger a rerender.

## Using Fragment

Use `Fragment` to group multiple components as one and return them without introducing a new node in the DOM. This pattern is common when returning multiple sibling nodes.

In the example, the `renderAttributes` function returns a list of `<dt>` and `<dd>` elements for the description list `<dl slot="attr">`.

```
import {Fragment} from '@servicenow/ui-renderer-snabbdom';
const renderAttributes = attributes => (
	<dl slot="attr">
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

export default ({cards}) => (
	<div className="card-list">
		{cards.map(card => (
			<example-flash-card>
				<span slot="title">{card.title}</span>
				<span slot="desc">{card.description}</span>
				{card.attributes && card.attributes.length && renderAttributes(card.attributes)}
			</example-flash-card>
		))}
	</div>
);
```

## Using slots

Slots are placeholders inside a component that consumers can fill with their own markup. The flash-card component needs to expose more than one placeholder, for title, description, and attributes. For these cases, `<slot>` has a special attribute, `name`, that you use to define additional slots.

The following code is from `example-flash-card/view.js`:

```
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

This example uses the three named slots defined in the specs. Consumers can use the `example-flash-card` component to create multiple flash cards.

## Styling slotted content

Content provided to fill a slot lives outside the shadow root of your component. This means the consumer providing the slot markup can also style it as needed.

In `example-card-list/view.js`, the attribute description list that replaces `slot="attr"` in `example-flash-card` is created as follows:

```
import {Fragment} from '@servicenow/ui-renderer-snabbdom';
const renderAttributes = attributes => (
	<dl slot="attr">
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
```

The styles are provided by adding `styles` to `example-card-list`:

```
//...
import styles from './card-list.scss';

createCustomElement('example-card-list', {
	//...
	styles
});
```

This is the SCSS from `example-card-list/card-list.scss`:

```
.card-list {
	display: flex;
}
dt {
	margin-bottom: 5px;
	span {
		background: lightgrey;
		padding: 2px 5px;
		border-radius: 2px;
	}
}
dd {
	margin-bottom: 10px;
}
```

You can also style elements that a consumer slots into your component. The `::slotted()` pseudo-element lets the component author select a slotted element and apply styles to it. The following styles from `example-flash-card/flash-card.scss` style the `<dl>` element that gets slotted in:

```
//...

::slotted(dl) {
	padding-left: 10px;
}
```

