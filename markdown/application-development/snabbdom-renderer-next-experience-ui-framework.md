---
title: Snabbdom renderer
description: The default renderer for Next Experience UI Framework is a small virtual DOM library that lets component authors express a component's view as a function of state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/snabbdom-renderer-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 7
keywords: [snabbdom, virtual DOM, JSX, hooks, refs, unit testing]
breadcrumb: [Additional resources, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Snabbdom renderer

The default renderer for Next Experience UI Framework is a small virtual DOM library that lets component authors express a component's view as a function of state.

The default renderer is a small virtual DOM library that allows component authors to express their component's view as a function of state.

## API

## createElement

`createElement(tag, [props], [children])` ⇒ `vnode`

Creates a vnode for the virtual DOM.

-   **tag**

    \[Function \| String\] Name of the tag or a functional component.

-   **props**

    \[Object\] Properties/State.

-   **children**

    \[Array\] Optional array of child elements.


## dangerouslyCreateElementFromString

`dangerouslyCreateElementFromString(html)` ⇒ `vnode`

Creates a vnode for the virtual DOM from a string of HTML.

**Note:** This method does not sanitize the HTML string passed to it. If you use this method, you might be vulnerable to XSS attacks if you do not take the right precautions.

-   **html**

    \[String\] String of HTML to parse and convert to a vnode.


## createRef

`createRef()` ⇒ `Object{current:Node}`

Creates a React-like ref.

## createSlot

`createSlot(children, name)` ⇒ `vnode`

Creates a slot vnode.

-   **children**

    \[Array\] Children of the slot element.

-   **name**

    \[String\] Optional name of the slot.


## disconnect

`disconnect(element)` ⇒ `void`

Patches an empty vnode to the element so hooks and cleanup run.

-   **element**

    \[HTMLElement\] Element the view is being disconnected from.


## render

`render(element, handler, props, dispatch)` ⇒ `vnode`

Renders a view to the DOM.

-   **element**

    \[HTMLElement\] Element to render the view to.

-   **handler**

    \[Function\] View function.

-   **props**

    \[Object\] Optional properties object.

-   **dispatch**

    \[Function\] Function for dispatching actions.


## JSX

Like React and most other virtual DOM libraries, nodes can be created by calling `createElement(name, props, children)`. This method follows the `React.createElement` spec and can be used with the `transform-react-jsx` babel plugin.

This table explains how many kinds of common values are handled along with error cases to be aware of.

|Type|JSX example|Commonly for|Considerations|
|----|-----------|------------|--------------|
|✅ strings|`{'hello world'}`, `{state.stringValue}`|Text content.|Cannot be root of component view: `Cannot create property 'elm' on string`|
|✅ numbers|`{123.456}`, `{state.numberValue}`|Outputting numerical values from state or properties.|Cannot be root of component view: `Cannot create property 'elm' on number`. Should use formatted string.|
|✅ HTML elements|`<div />`| | |
|✅ custom elements|`<sn-foo />`|Building components by composing other components.|Sometimes better to use helper functions for performance.|
|✅ arrays of values|`['a', 'b', 'c']`, `{state.arrayValue.map(…)}`|Mapping over arrays.|If used as root of component view, then elements must be supported at the root \(no strings or numbers\). Use `<Fragment />` if static children. Add `key`s if same type.|
|✅ `true`/`false`|`{state.falseValue && <div />}`|Conditional rendering.|If the values are complex, should refactor out of return from view.|
|✅ `null`/`undefined`|`{state.falsy ? <div /> : null}`|Conditional rendering.|If the values are complex, should refactor out of return from view.|
|⚠️ snabbdom functional component|Definition: `function Name(props, children)`. Usage: `<Name />`|Helper functions that can be embedded in a larger view as tags.|`<Fragment />` is one provided with snabbdom renderer. Must start with capital letter because JSX. `<Fragment />` at the root of component view has the same limitations as array at the root \(no strings or numbers\).|
|⚠️ objects|`{state.objectValue}`|Forgetting to add `.property` access.|Renders `undefined`.|
|⚠️ functions|`{functionName}`|Forgetting to call a helper function.|Renders `undefined`.|
|⚠️ symbols|`{symbolValue}`|Unknown.|Is not rendered.|

## Props and Attributes

By default, values assigned through JSX are treated as properties being assigned to nodes. If you need to specifically set attributes, prefix them with `attr-`. Values set with a `data-` or `aria-` prefix are also treated as attributes.

## Styles

Styles can be set either by assigning an object to the `style` attribute or by assigning a string to an attribute prefixed with `style-`.

Here's an example of assigning an object:

```
const render = () => <div style={{color: 'red'}}>Foo</div>;
```

Here's an example of assigning a value to a prefixed style property:

```
const render = () => <div style-color="red">Foo</div>;
```

## Classes

Class provides an easy way to dynamically toggle classes on elements. It expects an object in the class data property. The object should map class names to booleans that indicate whether or not the class should stay or go on the vnode.

```
const render = ({disabled}) => <div class={{disabled: disabled}}>Foo</div>;
```

## Event Listeners

Event listeners are normal DOM events triggered by user interaction.

Here's an example click event:

```
const render = () => <button on-click={event => console.log('clicked', event)}>Submit</button>;
```

## Hooks

Hooks are a way to hook into the lifecycle of DOM nodes. Unlike React, where hooks are at the component level, hooks here are available at the node level.

## init hook

This hook is invoked during a render when a new virtual node has been found. The hook is called before a DOM element is attached to the document.

```
const render = () => <div hook-init={vnode => console.log('initialized', vnode)}>Foo</div>;
```

## insert hook

This hook is invoked after the DOM element for a vnode has been inserted into the document. DOM measurements \(like using [getBoundingClientRect](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)\) are safe to perform in this hook. No elements change after insertion that could affect the position of the inserted elements.

```
const render = () => (
	<div hook-insert={vnode => console.log('inserted', vnode.elm.getBoundingClientRect())}>Foo</div>
);
```

## update hook

This hook is invoked when an element is being updated.

```
const render = () => (
	<div hook-update={(oldVnode, vnode) => console.log('updated', vnode)}>Foo</div>
);
```

## remove hook

Allows you to hook into the removal of an element. The hook is called once a vnode is to be removed from the DOM. The handling function receives both the vnode and a callback. You can control and delay the removal with the callback. The callback should be invoked once the hook is done doing its business, and the element is only removed once all `remove` hooks have invoked their callback.

The hook is only triggered when an element is to be removed from its parent — not if it is the child of an element that is removed. For that, see the `destroy` hook.

```
const render = () => (
	<div
		hook-remove={(vnode, removeCallback) => {
			setTimeout(() => {
				removeCallback();
				console.log('removed', vnode);
			}, 3000); // For example you can remove after a fancy 3 second animation.
		}}
	>
		Foo
	</div>
);
```

## destroy hook

This hook is invoked on a virtual node when its DOM element is removed from the DOM or if its parent is being removed from the DOM.

```
const render = () => (
	<div hook-destroy={vnode => console.log('parent destroyed', vnode)}>
		<div hook-destroy={vnode => console.log('child destroyed', vnode)}>Foo</div>
	</div>
);
```

## Refs

References to DOM elements are typically accessed through hooks. For easier transition, the default renderer also supports React-like refs. Like React's refs, refs can be obtained through `createRef` or through a callback.

Here's an example using `createRef`:

```
import {createRef} from '@servicenow/ui-renderer-snabbdom';

const render = () => {
	const buttonRef = createRef();
	return (
		<div ref={buttonRef}>
			<button on-click={() => console.log('I can do something with a ref here', buttonRef.current)}>
				Submit
			</button>
		</div>
	);
};
```

Here's an example using a callback:

```
const render = () => {
	let buttonRef = null;
	return (
		<div ref={element => (buttonRef = element)}>
			<button on-click={() => console.log('I can do something with a ref here', buttonRef)}>
				Submit
			</button>
		</div>
	);
};
```

Here's an example using parent and child components. The child component is re-rendered automatically, without re-render of the parent component, when `ref.current` is updated.

```
import {createRef} from '@servicenow/ui-renderer-snabbdom';
createCustomElement('now-sample-child', {
	properties: {
		ele: {
			default: null,
			resolveRef: true
		}
	},
	view(){
		...
	}
});
createCustomElement('now-sample-parent', {
	view(state){
		const parentRef = createRef();
		return (
			<div ref={parentRef}>
				<now-sample-child ele={parentRef} />
			</div>
		)
	}
});
```

## Unit Testing

Currently, the [Jest](https://jestjs.io) framework is used for executing tests. The [Chai](http://www.chaijs.com) assertion library is also available. One of the main hurdles when testing virtual DOM is traversing the result from a render function. To solve this, an enzyme adapter \(`@servicenow/ui-enzyme-adapter`\) can be used. The following is an example component and test.

`src/button.js`:

```
export default () => {
	return (
		<div class="button-container">
			<button class="btn btn-primary">Submit</button>
			<button class="btn btn-danger">Delete</button>
		<div>
	);
};
```

`src/__tests__/button.js`:

```
import {expect} from 'chai';
import Enzyme, {mount} from 'enzyme';
import {UIEnzymeAdapter} from '@servicenow/ui-enzyme-adapter';
import view from '../button.js';

Enzyme.configure({adapter: new UIEnzymeAdapter()});

describe('button', () => {
	it('should have a primary button', () => {
		const vnode = view();
		const wrapper = mount(vnode);
		expect(wrapper.find('.btn-primary')).to.have.length(1);
	});

	it('should have a danger button', () => {
		const vnode = view();
		const wrapper = mount(vnode);
		expect(wrapper.find('.btn-danger')).to.have.length(1);
	});
});
```

