---
title: General guidelines for component performance
description: Follow these general guidelines to decide between a Next Experience UI Framework component and a plain function, to render collections efficiently, and to cache expensive view renders.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/performance-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 4
keywords: [performance, UI Framework, Presentational Component, memoize, rendering collections]
breadcrumb: [General guidelines, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# General guidelines for component performance

Follow these general guidelines to decide between a Next Experience UI Framework component and a plain function, to render collections efficiently, and to cache expensive view renders.

## Decide between a component and a function

Use the following questions to decide whether to implement a UI Framework component or a plain function that returns JSX.

-   **Do you plan to share the component outside your project?**

    Implement the component as a UI Framework component.

-   **Are you sharing the component, but using only properties, dispatch, and styles?**

    Implement it as a Presentational Component instead of a standard component. A Presentational Component omits state, actionHandlers, and eventHandlers, which reduces the component's configuration overhead compared to a standard component. It supports behaviors only when a behavior does nothing more than add properties. If you are not sharing the component at all, consider using a plain function instead, which removes component overhead entirely.

    ```
    import {createPresentationalCustomElement} from '@servicenow/ui-core';
    
    export const BUTTON_CLICKED = 'BUTTON_CLICKED';
    
    createPresentationalCustomElement('my-button', {
        renderer: {type: snabbdom},
        view: ({properties}, {dispatch}) => {
            const {label} = properties;
    
            return <button on-click={() => dispatch(BUTTON_CLICKED)}>{label}</button>;
        },
        properties: {
            label: {
                default: 'Hello'
            }
        },
        styles
    });
    ```

    **Note:** Some options available on a standard component configuration are not available on `createPresentationalCustomElement`, including stylesheets and the second argument of `view()` being a dispatch function. In the helpers object passed to the view, only `dispatch` is available; `updateState` and `updateProperties` are not available.

-   **How many instances of this component are likely to exist on a page at once?**

    Each UI Framework component carries overhead for configuration, state, and lifecycle handling. When you render many instances at once, for example items in a large list or grid, this per-instance overhead accumulates across the page. In these cases, implement smaller, targeted functions that return JSX from a defined set of arguments, instead of a full component per item.

    ```
    // renderItemImage.js
    function renderItemImage() {
        return ...;
    }
    
    // renderItemText.js
    function renderItemText() {
        return ...;
    }
    
    // renderItem.js
    function renderItem(item) {
        return (
            <li>renderImage(item.image) - renderText(item.text)</li>
        );
    }
    
    // renderItems.js
    function renderItems(items) {
        return (
            <ul>
                return items.map(item => {
                    return renderItem(item);
                });
            </ul>
        );
    }
    
    // myList.js
    createCustomElement('my-list', {
        renderer: {type: snabbdom},
        view: ({properties}) =>  {
            const {items} = properties;
            return renderItems(items);
        },
        properties: {
            items: {
                default: []
            }
        }
    });
    ```

    If a child node needs to handle an event such as `on-click`, use one of these approaches:

    -   Pass the parent's `dispatch` as a function argument and add an action handler at the parent.
    -   Emit a custom event with the details needed to identify which element raised it, then add an event handler at the parent.
    Choose the approach based on the depth and complexity of the hierarchy.

-   **Does the component need to hook into component lifecycle handlers, such as COMPONENT\_BOOTSTRAPPED?**

    Implement it as a UI Framework component.

-   **Does the component need to maintain its own state?**

    If the component needs to manage state through actions and action handlers, implement it as a UI Framework component. You can often manage that state at a parent component instead, and have child components dispatch actions to it.

-   **What can you do if you must use a UI Framework component in a performance-sensitive context?**

    Defer rendering the component until it enters the viewport by using placeholders.


## Use keys when rendering collections

When you render a collection of items in a list, set the `key` property on each rendered item. The rendering engine uses this key to match each item to its existing DOM node during list reordering and re-rendering. This avoids destroying and re-creating a node for every item on every render.

```
function renderItems(items) {
    return items.map(item => {
        return <li key={item.id}>{item.text}</li>;
    });
}
```

## Cache expensive renders with memoize

If part of a component's view is expensive to render and renders repeatedly with the same arguments, use the `memoize` function from `@servicenow/ui-utils` to cache the result. When you call the memoized function again with arguments that match a previous call, `memoize` returns the cached result instead of calling the underlying function again.

**Note:** `memoize` works only when the component uses the default renderer, `@servicenow/ui-renderer-snabbdom`.

`memoize(fn, options) => Function`

|Param|Type|Description|
|-----|----|-----------|
|fn|function|The function to memoize.|
|options|Object|The options that configure the memoized function.|
|options.createCacheKey|function|Creates a cache key from `fn`'s arguments, to determine whether `fn` has already been called with those argument values. Has the same signature as `fn`. Default: `(arg1) => arg1`.|
|options.profileName|string|A unique string that identifies this `memoize` call for performance profiling.|
|options.snabbdom|boolean|Set to `true` when `fn` returns JSX or Vnodes and the component uses `@servicenow/ui-renderer-snabbdom`. Default: `false`.|

```
import {memoize} from '@servicenow/ui-utils';

const expensiveContent = memoize(
    (x, y) => <div>{/* Content that takes a long time to render */}</div>,
    {
        profileName: 'my-component-view',
        createCacheKey: (x, y) => `${x}:${y}`,
        snabbdom: true // Must be set to true if the function is returning JSX
    }
)

createCustomElement('my-component', {
    renderer: {type: snabbdom},
    view: ({properties}) =>  {
        const {x, y} = properties;

        return expensiveContent(x, y);
    },
    properties: {
        x: {default: null}
        y: {default: null}
    }
});
```

