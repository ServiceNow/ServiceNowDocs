---
title: Next Experience UI Framework component view
description: A component's view function returns the JSX that UI Framework renders to the DOM, using the state and helper functions passed as arguments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/view-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 5
keywords: [UI Framework, view, JSX, lifecycle hooks, refs]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework component view

A component's `view` function returns the JSX that UI Framework renders to the DOM, using the state and helper functions passed as arguments.

Next Experience UI Framework components render the value returned by the `view` function. By default, the view function is called with two arguments: `state` and helpers.

`state` represents the persisted and computed state of the component instance on the page.

Helpers contains the `dispatch`, `updateState`, and `updateProperties` functions, and the `logger` class, as properties:

-   `dispatch` -- Used to emit actions when users interact with a component.
-   `updateState` -- Used to perform declarative state updates.
-   `updateProperties` -- Used to update component properties.
-   `logger` -- Used for logging.

**Note:** The view is not guaranteed to be called every time that `updateState` or `updateProperties` is called. Make sure that your components do not have that implicit dependency, because it results in unexpected behavior.

```
import {createCustomElement, declarativeOperations} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

createCustomElement('example-something', {
    renderer: {type: snabbdom},
    view(derivedState, {dispatch, updateState, updateProperties}) {
        return (
            <div>
                <a
                    href="#"
                    on-click={e => {
                        updateState({
                            operation: declarativeOperations.SET,
                            path: 'some.long.path',
                            value: 'I was clicked.'
                        });
                    }}
                >
                    Update State
                </a>
                <a
                    href="#"
                    on-click={e => {
                        updateProperties({clicked: true});
                    }}
                >
                    Update Properties
                </a>
            </div>
        );
    }
});
```

**Note:** If the `createCustomElement` configuration `renderer.coeffects` is set to `true`, then a `coeffects`-shaped object, `{state, properties, context, host, dispatch, updateState, updateProperties, updateContext}`, is passed to the view function instead of the default `state` and helpers arguments.

## JSX

JSX is a syntax extension to the JavaScript language. It provides a way to write HTML/XML structures within JavaScript code. UI Framework on Next Experience components are rendered using JSX. A component's `view` function returns a tree of elements that are rendered to the DOM.

The following example shows a JS function returning markup.

```
const getList = () => (
    <ul>
        <li>foo</li>
        <li>bar</li>
        <li>baz</li>
    </ul>
);
```

In this example, `getList` returns a JSX representation of a `ul` with three `li` child elements.

## Render dynamic data

To render dynamic data in your component, use `{ }` around the data within your JSX:

```
view() {
    return <div>Hello, {state.firstName}</div>;
}
```

You can also conditionally render content using either an `if` statement or an inline ternary operator:

```
view() {
    // Using an if statement
    if (state.firstName) {
        return <div>Hello, {state.firstName}</div>;
    } else {
        return <div>Hello, Guest</div>;
    }

    // Using a ternary operator
    return (
        <div>
            {state.firstName ? `Hello, ${state.firstName}` : 'Hello, Guest'}
        </div>
    );
}
```

## Event handlers

Event handlers are normal DOM events triggered by user interaction. Add an attribute with the event's name prefixed with `on-` to a node to attach an event handler to it.

For example, the `click` event:

```
const view = () => <button on-click={event => console.log('clicked', event)}>Submit</button>;
```

You can listen to any [DOM event](https://developer.mozilla.org/en-US/docs/Web/Events) this way.

## Slots

Slots provide a way to compose components containing template code. Slots enable a component to receive child content that is rendered dynamically in a specific location.

```
// View for my-component
const view = () => (
    <div>
        <h1>My Component</h1>
        <div>
            <slot/>
        </div>
    <div>
)
```

In this example, `my-component` accepts a template that is replaced with `slot`.

```
// using slots
const view = () => (
    <my-component>
        <p>Child elements added dynamically</p>
    </my-component>
);
```

## Lists and keys

-   **Lists**

    When rendering lists, transform an array or collection using the native `map()` or a helper such as lodash's `map()`. This transforms state into virtual nodes that the renderer can analyze and apply to the DOM.

    ```
    const items = items.map(item => <li>{item}</li>);
    ```

-   **Keys**

    Keys help identify nodes in the DOM that the renderer should reuse for a particular node in the virtual DOM. This helps eliminate extra patching the renderer might otherwise need to do when items are added, removed, or updated in a list. For example, removing the first item in a keyless list causes the renderer to reuse and patch every node down the list. The first node is not removed from the DOM — the last node is.

    ```
    const view = () => {
        const items = ['foo', 'bar', 'baz'];
        return (
            <ul>
                {items.map(item => (
                    <li key={item}>{item}</li>
                ))}
            </ul>
        );
    };
    ```

    The best keys are a primitive type that uniquely identifies the item. Keys serve only as a hint to the renderer and are not passed to the component.


## Lifecycle hooks \(DOM\)

Lifecycle hooks provide a way to plug into DOM changes. Unlike React, where hooks are at the component level, lifecycle hooks here are available at the node level.

-   **init**

    The `init` hook is invoked during a render when a new virtual node has been found. The hook is called before a DOM element is attached to the document.

    ```
    const view = () => <div hook-init={vnode => console.log('initialized', vnode)}>Foo</div>;
    ```

-   **insert**

    The `insert` hook is invoked once the DOM element for a vnode has been inserted into the document. DOM measurements \(such as `getBoundingClientRect()`\) are safe in this hook because no elements change afterward in a way that could affect the position of the inserted elements.

    ```
    const view = () => (
        <div hook-insert={vnode => console.log('inserted', vnode.elm.getBoundingClientRect())}>Foo</div>
    );
    ```

-   **update**

    The `update` hook is invoked when an element is being updated.

    ```
    const view = () => <div hook-update={(oldVnode, vnode) => console.log('updated', vnode)}>Foo</div>;
    ```

-   **remove**

    The `remove` hook lets you hook into the removal of an element. The hook is called once a vnode is to be removed from the DOM. The handling function receives both the vnode and a callback. You can control and delay the removal with the callback. Invoke the callback once the hook finishes operating; the element is removed only after all `remove` hooks have invoked their callback.

    This hook triggers only when an element is removed from its parent, not when it is the child of an element that is removed. For that case, see the `destroy` hook.

    ```
    const view = () => (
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

-   **destroy**

    The `destroy` hook is invoked on a virtual node when its DOM element is removed from the DOM, or when its parent is being removed from the DOM.

    ```
    const view = () => (
        <div hook-destroy={vnode => console.log('parent destroyed', vnode)}>
            <div hook-destroy={vnode => console.log('child destroyed', vnode)}>Foo</div>
        </div>
    );
    ```


## References to DOM nodes

References \(refs\) to DOM elements are typically accessed through the lifecycle hooks described in this topic. You can obtain refs through `createRef` or through a callback.

-   **createRef**

    ```
    import {createRef} from '@servicenow/ui-renderer-snabbdom';
    
    const view = () => {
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

-   **callback**

    ```
    const view = () => {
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


