---
title: Append to meta
description: Use the append-to-meta property to identify which instance of a repeated component dispatched a shared action.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/append-to-meta-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [append-to-meta, meta.appended, action handlers]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Append to meta

Use the **append-to-meta** property to identify which instance of a repeated component dispatched a shared action.

A single complex component or application can contain multiple instances of the same component, for example when rendering a list of inputs or other shared components. These component instances can dispatch the same action as a result of a meaningful user interaction, and the parent needs to handle that action. When you define **actionHandlers** at the parent, you can't determine which instance dispatched the action just from the action type, because the type is the same for every instance.

When you add **append-to-meta** to a component instance, the framework sets the value you assign to that property on the **appended** field within the **meta** of every action that instance dispatches. Component and application authors can then read that value inside an action handler to identify which instance dispatched the action.

**Note:** Values that you set with **append-to-meta** override any values already present in **meta.appended** under the same key.

## Example

This example renders three instances of the same text input component, each tagged with a different **field** value through **append-to-meta**. The parent's action handler reads **action.meta.appended.field** to determine which input changed.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';
import {FANCY_INPUT_VALUE_CHANGED} from '@fancyComponents/textInput';

const view = state => (
    <form>
        <fancy-text-input label="First Name" append-to-meta={{field: 'firstName'}} />
        <br />
        <fancy-text-input label="Last Name" append-to-meta={{field: 'lastName'}} />
        <br />
        <fancy-text-input label="Age" append-to-meta={{field: 'age'}} />
    </form>
);

createCustomElement('my-form', {
    renderer: {type: snabbdom},
    view,
    actionHandlers: {
        [FANCY_INPUT_VALUE_CHANGED]: ({action, updateState}) => {
            const {value} = action.payload;
            const {field} = action.meta.appended;

            updateState({
                path: field,
                value: value
            });
        }
    }
});
```

