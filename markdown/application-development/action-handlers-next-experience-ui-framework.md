---
title: Next Experience UI Framework action handlers
description: Action handlers enable you to respond to actions that are dispatched from a component. When a component dispatches an action, the component itself or any ancestor component in the DOM hierarchy can handle it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/action-handlers-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 6
keywords: [action handlers, effects, coeffects, action modifiers, UI Framework on Next Experience]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework action handlers

Action handlers enable you to respond to actions that are dispatched from a component. When a component dispatches an action, the component itself or any ancestor component in the DOM hierarchy can handle it.

You register action handlers under the `actionHandlers` configuration when you create a component:

```
createCustomElement('my-component', {
    /* ...component configuration */
    actionHandlers: {
        BUTTON_CLICKED: () => {
            console.log('A button was clicked!');
        }
    }
});
```

The keys in this object are the names of the actions you want to handle. The values describe action handlers: which effect or effects to run when the component receives that action.

## Action handler configuration

You can register each action handler as an object or a function.

## Object registration

`effect`

Type: Function.

The effect function to execute as a result of the action being received.

`args`

Type: Array.

Optional arguments to pass into the `effect` function before coeffects.

`interceptors`

Type: Array&lt;Function\|Object&gt;.

Optional array of interceptors to execute before or after the `effect`.

`modifier`

Type: Object.

Optional object that contains a modifier `name` and options.

`stopPropagation`

Type: Boolean.

Optional boolean that prevents the action from bubbling. When `true`, ancestor components do not receive this action.

```
'BUTTON_CLICKED': {
  effect: (message, isError, coeffects) => isError
    ? console.error(message)
    : console.log(message),
  args: ['foo', true],
  interceptors: [/* optional interceptors */],
  stopPropagation: true
}
```

When you register an object as an action handler, UI Framework executes the function assigned to the `effect` property with `args` as the arguments, and adds `coeffects` as the last argument.

## Function registration

The function notation for an action handler is a shorthand equivalent to specifying just the `effect` function. You cannot specify any other options:

```
actionHandlers: {
  'BUTTON_CLICKED': (coeffects) => console.log('A button was clicked!')
}
```

When you use a function as an action handler, UI Framework executes the function with the `coeffects` argument when the component dispatches `BUTTON_CLICKED`.

## Effects

Effects are the building blocks for handling actions that a component has dispatched. Effects are functions that accept arguments and perform imperative side effects without returning a value. They communicate completion by dispatching actions that other action handlers can optionally handle.

The goal of effect functions within UI Framework on Next Experience is to isolate code that interacts with the world outside the scope of a component.

## Coeffects and effect functions

UI Framework calls all main effect functions with the arguments defined by the `args` that are passed into it. In addition, all effect functions add `coeffects` as the last argument when executed. By default, `coeffects` contains the following properties:

```
{
    action, // The dispatched action
    dispatch, // Dispatch actions from the component handling the action
    host, // The host element that defined the action handler
    state, // Current state of the component handling the action
    properties, // Properties of the component handling the action
    updateState, // Function used to perform declarative state updates
    updateProperties, // Function used to update component properties
    logger; // Class used to collect and print logs
}
```

`coeffects.properties` contains the computed property values. The `coeffects` object can also contain any properties that interceptors add at runtime.

`coeffects.properties` contains the computed property values. `coeffects.state.properties` does not.

## Simple effect handler for making HTTP requests in response to a dispatched action

```
// Http Effect Function
// This will be executed when triggered by some action
async function httpEffect(url, options, coeffects) {
    const {action, dispatch} = coeffects;

    dispatch('FETCH_STARTED');
    try {
        const result = await fetch(url, options);
        dispatch('FETCH_SUCCEEDED', result);
    } catch (e) {
        dispatch('FETCH_FAILED', e, {} /* meta */, true /* error */);
    }
}

// Create Effect Handler
// Function that takes in some arguments and creates an effect handler
// This is generic and can be reused anywhere http requests are needed
function createHttpEffect(url, options) {
    return {
        effect: httpEffect,
        args: [url, options]
    };
}

// Create the effect handler for fetching a user
const fetchUserEffect = createHttpEffect('/api/users/1', {
    /* options */
});

// Handle when user fetch succeeded: log the result
const handleFetchUserSucceeded = ({action}) => console.log(action.payload);

// Handle when user fetch failed: alert failure message
const handleFetchUserFailed = ({action}) => alert('User fetch failed!');

// Component
createCustomElement('user-component', {
    /* ...component configuration */
    actionHandlers: {
        // This would be dispatched within the component's view or COMPONENT_CONNECTED action handler
        USER_FETCHED: fetchUserEffect,
        // This is dispatched from the effect on success, handle it here
        FETCH_SUCCEEDED: handleFetchUserSucceeded,
        // This is dispatched if the fetch failed, handle it here
        FETCH_FAILED: handleFetchUserFailed
    }
});
```

## Effects provided by UI Framework on Next Experience

UI Framework on Next Experience currently provides one effect that most component and application authors are likely to need.

-   HTTP effect - For making HTTP requests
-   `import {createHttpEffect} from '@servicenow/ui-effect-http'`

## Effect cleanup and avoiding memory leaks

Any effect function that stores state to make it available inside of the closure at a later point in time needs to clean it up before or during component disconnect.

## Preventing default action handlers

Preventable actions enable a component's action handler to prevent the default action handler for a component that dispatched an action from running. For example, the default action handler effect for `@servicenow/now-toggle` is mapped to `NOW_TOGGLE#CHECKED_SET`. You can provide an action handler for `NOW_TOGGLE#CHECKED_SET` and execute `action.preventDefault()` in the `effect`, which prevents the action handler in `@servicenow/now-toggle` from executing.

```
import {createCustomElement} from '@servicenow/ui-core';
import '@servicenow/now-toggle';

createCustomElement('example-something', {
    actionHandlers: {
        'NOW_TOGGLE#CHECKED_SET': {
            effect(
                {
                    state: {notGood}
                },
                {action}
            ) {
                if (notGood) {
                    action.preventDefault();
                }
            }
        }
    },
    view() {
        return (
            <div>
                <now-toggle />
            </div>
        );
    }
});
```

## Stopping action propagation

You can prevent an action from propagating further by calling `action.stopPropagation()` in an `effect` function or by setting `stopPropagation: true` in the actionHandler config. This prevents any ancestor components from being able to handle the same action.

**Note:** If you want to stop the propagation of an action that is originally dispatched by the same component, you must use the `stopPropagation: true` configuration of the action handler. The dynamic `action.stopPropagation()` call in an effect function does not work in this case. This is because UI Framework calls the action handler for the originating component after the action has finished propagating.

The dynamic `action.stopPropagation()` call does not work if you use a debouncer for that effect, because the action has already propagated by the time the function is called.

## Action modifiers

Action handlers can specify a `modifier` for instructing UI Framework on Next Experience to handle the execution of an effect when the associated action is rapidly dispatched. Action modifiers support the following values for `modifier`:

-   `modifierTypes.DEBOUNCE`
-   `modifierTypes.THROTTLE`
-   `modifierTypes.TAKE_LATEST`

## Debounce

This modifier delays invoking the effect handler until a given number of delay milliseconds after the dispatch operation or the last invocation, whichever is latest.

For `debounce`, you can provide the `modifier` property object in the action handler with more options to define how `debounce` works.

```
modifier: { name: modifierTypes.DEBOUNCE, delay: <number>, maxWait: <number>, collate: <boolean>}
```

-   `delay`: Delays invoking the effect handler until `delay` milliseconds after the `action` is dispatched. The default value is `0` milliseconds.
-   `maxWait`: Use this option along with the `delay` option. It specifies the maximum wait time, in milliseconds, that an effect handler can be delayed before it is invoked. The recommended value for `maxWait` is greater than `delay`.
-   `collate`: When set to `true`, the debounced action accumulates all previously dispatched payloads and passes them as the `coeffects.collated` parameter within the actionHandler when it executes.

## Throttle

This modifier limits the execution of an effect handler to only once per defined time interval.

For `throttle`, you can provide the `modifier` property object with the following option:

```
modifier: { name: modifierTypes.THROTTLE, limit: <number>}
```

`limit`: Specifies that the throttled effect handler is called at most once per every `limit` milliseconds.

```
import {createCustomElement, modifierTypes} from '@servicenow/ui-core';

createCustomElement('sn-something', {
    actionHandlers: {
        DEBOUNCE_SOMETHING: {
            modifier: {name: modifierTypes.DEBOUNCE, delay: 300, maxWait: 700, collate: true},
            effect() {}
        },
        THROTTLE_SOMETHING: {
            modifier: {name: modifierTypes.THROTTLE, limit: 300},
            effect() {}
        }
    }
});
```

Additionally, `@servicenow/ui-effect-http` action handlers can specify the `modifierTypes.TAKE_LATEST` modifier. This modifier instructs UI Framework on Next Experience to use the results from the latest HTTP request when multiple requests are in flight. This is useful for features like type-ahead.

## Lifecycle action handlers

UI Framework dispatches actions at key points of a component's lifecycle.

