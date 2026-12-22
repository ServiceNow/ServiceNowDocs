---
title: Next Experience UI Framework component state
description: Next Experience UI Framework component instance manages its own internal state, which is made up of the component's persisted state and its properties.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/state-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 4
keywords: [state, setInitialState, updateState, transformState, declarative state updates]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework component state

Next Experience UI Framework component instance manages its own internal state, which is made up of the component's persisted state and its properties.

Each Next Experience UI Framework component instance within an application is responsible for managing its own internal state. The component's state is made up of its persisted state and its properties. This aggregate state is then passed into an optional `transformState` function, and the result is passed into the component's view as an argument.

## Initial state

Use the `setInitialState` config option to provide the default, non-property data as an object. It runs on a per-instance basis, when the instance is connected. `setInitialState` passes you the component's `host`, `properties`, and `context`, so that you can base the initial state on anything in those values. The initial state is available on the first render.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const view = ({theme}, dispatch) => (
    <link-bar theme={theme.type} />;
);

createCustomElement('nav-bar', {
    renderer: {type: snabbdom},
    view,
    setInitialState({host, properties, context}) {
        return {
            theme: {
                type: 'dark'
            }
        };
    }
});
```

## State updates

UI Framework on Next Experience provides a helper function called `updateState`, which you should use for making any updates to the immutable state. This helper is available in the view and action handlers coeffects.

```
setInitialState() {
    return {
        firstName: 'John',
        lastName: 'Doe'
    };
}

updateState({
    firstName: 'Fred',
    lastName: 'Luddy'
})
```

## Declarative state updates

The `updateState` helper also provides a way to update nested state for many common use cases. It uses an object that declaratively describes the desired update using `path`, `value`, and `operation` values.

-   `path` -- The path of the potentially nested state property to update. Supports dot-walking and arrays, for example `a[0].b.c`.
-   `value` -- The optional value associated with the update.
-   `operation` -- The update operation to perform.

The following operations are accepted for a declarative state update.

-   Operations for an `Object` type
    -   `assign` -- Shallow-merges the object value into the existing state. This is the default operation for state updates that do not include an operation.
    -   `set` -- Overwrites the potentially nested state value as-is, without performing a merge. Usually used for primitive values.
    -   `merge` -- Deep-merges the object value into the existing state.
-   Operations for an `Array` type
    -   `pop` -- Works the same as `Array.prototype.pop()`.
    -   `push` -- Works the same as `Array.prototype.push()`.
    -   `shift` -- Works the same as `Array.prototype.shift()`.
    -   `unshift` -- Works the same as `Array.prototype.unshift()`.
    -   `splice` -- Works the same as `Array.prototype.splice()`, using the additional properties `start` \(defaults to 0\), `deleteCount` \(defaults to 0\), and `addItems` \(an array of items, defaults to an empty array\).
    -   `concat` -- Works the same as `Array.prototype.concat()`.

The following example uses a sample state to perform a merge operation.

```
import {declarativeOperations} from '@servicenow/ui-core';

setInitialState() {
    return {
        contact : {
            name: 'John Doe',
            address: {
                state: 'CA'
            }
        }
    };
}

updateState({
    path: 'contact',
    value: {address: {zip: '12345'}},
    operation: declarativeOperations.MERGE
})
```

The following example uses a sample state to perform some array operations.

```
import {declarativeOperations} from '@servicenow/ui-core';

setInitialState() {
    return {
        animals: {
            cats: []
        }
    };
}

// Push a new value to cats array
updateState({
    path: 'animals.cats',
    value: 'Whiskers',
    operation: declarativeOperations.PUSH
});
// animals.cats is now ["Whiskers"]

// Use concat to add another array of cats at the end
updateState({
    path: 'animals.cats',
    value: ['Jasper', 'Blossom'],
    operation: declarativeOperations.CONCAT
});
// animals.cats is now ["Whiskers","Jasper","Blossom"]

// Removes the first value from the cats array
updateState({
    path: 'animals.cats',
    operation: declarativeOperations.SHIFT
});
// animals.cats is now ["Jasper","Blossom"]

// Adds a value to the beginning of the cats array
updateState({
    path: 'animals.cats',
    value: 'Oliver',
    operation: declarativeOperations.UNSHIFT
});
// animals.cats is now ["Oliver","Jasper","Blossom"]
```

**Note:** If you are using the internal action type `STORE_UPDATED` for making updates to the state, refactor your code to use `updateState` instead.

## Batched updates

You can apply multiple state updates by passing an array of declarative updates or helper updaters, from helpers, to `updateState`. All the updates in the array are applied before the render is scheduled.

```
import {declarativeOperations} from '@servicenow/ui-core';

updateState([
    {
        path: 'foo',
        value: 1,
        operation: declarativeOperations.SET
    },
    {
        path: 'bar',
        value: 1,
        operation: declarativeOperations.SET
    }
]);
```

## Update state and rendering

There might be use cases where you do not want to trigger a render after making an update to the state using `updateState`. You can achieve this by setting `shouldRender` to `false`.

**Note:** This option is currently only available when making declarative state updates.

```
import {declarativeOperations} from '@servicenow/ui-core';
updateState({
    path: 'a.b.c',
    value: 'foo',
    operation: declarativeOperations.ASSIGN,
    shouldRender: false
});
```

## Transform state

The `transformState(state)` function on the custom element config allows for any data transformations that need to be made right before the component's render method is called. The `state` argument is an aggregate of any persisted state \(component state and properties\) and dynamic state \(computed properties\). The return value is then passed into the component's view.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';
import {createUser} from './users';

const view = ({user}) => (
    <user-badge initials={user.initials} level={user.level} />;
);

createCustomElement('user-avatar', {
    renderer: {type: snabbdom},
    view,
    transformState(state) {
        return {
            ...state,
            user: createUser(state.user)
        };
    }
});
```

