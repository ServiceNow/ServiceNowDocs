---
title: Next Experience UI Framework components
description: Create a Next Experience UI Framework component and configure its options, including the createCustomElement function that defines it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/component-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 1
keywords: [UI Framework, component, createCustomElement]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework components

Create a Next Experience UI Framework component and configure its options, including the `createCustomElement` function that defines it.

## Creating a component

You create a Next Experience UI Framework component by calling `createCustomElement` with a tag name and an options configuration object. The following sections describe the available options and show a complete `createCustomElement` example.

## Component options

The options for configuring a new component include:

|Option|Description|
|------|-----------|
|`view`|The view to be rendered in the DOM.|
|`transformState`|Shapes state data before it is passed into the view.|
|`setInitialState`|Returns the initial state object for the component.|
|`properties`|Creates component properties.|
|`actions`|Specifies the type and behavior for actions dispatched by the component.|
|`actionHandlers`|Specifies handlers for dispatched actions.|
|`behaviors`|Registers behaviors for the component.|
|`renderer`|Specifies a rendering engine other than the default.|

## createCustomElement

Each component is created with `createCustomElement` from `core`. Call `createCustomElement` with two arguments: a tag name and an options configuration object.

The tag name is used as the name of the web component. For valid naming conventions, see the [HTML Web Component spec](https://html.spec.whatwg.org/multipage/custom-elements.html#valid-custom-element-name).

```
import {createCustomElement, actionTypes} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';
const {COMPONENT_PROPERTY_CHANGED} = actionTypes;

createCustomElement('my-tag', {
    view(state, {updateProperties}) {
        const {tally} = state;
        return (
            <div>
                <h2>Click Counter</h2>
                <span>
                    <button type="button" on-click={() => updateProperties({tally: tally + 1})}>
                        Increment
                    </button>
                </span>
                <span>
                    <button type="button" on-click={() => updateProperties({tally: 0})}>
                        Clear
                    </button>
                </span>
                <div>Value: {tally}</div>
            </div>
        );
    },
    transformState(state) {
        const {properties} = state;
        return properties;
    },
    renderer: {type: snabbdom},
    properties: {
        tally: {default: 0}
    },
    actionHandlers: {
        [COMPONENT_PROPERTY_CHANGED]({dispatch, properties: {tally}}) {
            dispatch('TALLY_CHANGED', {tally});
        }
    }
});
```

`createCustomElement` creates a web component that you can export and include on a page with other UI Framework components.

