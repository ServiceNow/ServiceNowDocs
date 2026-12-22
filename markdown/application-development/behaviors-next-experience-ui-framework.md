---
title: Behaviors
description: Add reusable features such as key-bindings or resizing to a component at design time through the behaviors configuration property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/behaviors-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 4
keywords: [behaviors, state.behaviors, ui-behavior-post-message, ui-behavior-local-storage]
breadcrumb: [Advanced, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Behaviors

Add reusable features such as key-bindings or resizing to a component at design time through the **behaviors** configuration property.

Behaviors are features that you add to a component at design time through the **behaviors** configuration property. Use behaviors to apply features such as key-bindings, resizing, and similar cross-cutting concerns without duplicating logic in every component that needs them.

A behavior definition uses a configuration shape similar to **createCustomElement**, as shown in the following example.

## Sample behavior definition

```
/* Sample Behavior */
export const fooBehaviorVariable = {
    name: 'fooBehavior',
    properties: {...}
    setInitialState: () => ({
        foo: 'state-from-behavior'
    }),
    actionHandlers: {...},
    eventHandlers: {...}
};
```

## Sample behavior consumption

A component registers a behavior through the **behaviors** property, then reads the behavior's state from **state.behaviors.&lt;behavior-name&gt;.&lt;state-name&gt;** alongside its own component state.

```
createCustomElement('behavior-example', {
    setInitialState: () => ({
        bar: 'state-from-component'
    }),
    view: state => {
        return (
            <div>
                <div> Access behavior state  | {state.behaviors.fooBehavior.foo} </div>
                <div> Access component state | {state.bar} </div>
            </div>
        );
    },
    behaviors: [{behavior: fooBehaviorVariable}],
});
```

**Note:**

Setting the default value of a property within a behavior definition overrides the default value set in the component configuration.

State from a behavior is namespaced under **state.behaviors**. Access it using the pattern **state.behaviors.&lt;behavior-name&gt;.&lt;state-name&gt;**.

## Registering behaviors

There are two ways to register a behavior with your element.

The shorthand way is to include just the behavior in the **createCustomElement** config.

```
createCustomElement('my-element', {
    behaviors: [fooBehavior]
});
```

Alternatively, you can register the behavior with **options**. The available options vary by behavior. When you write a behavior, the framework passes the **options** argument as part of the payload and meta. All lifecycle action handlers and user-defined action handlers receive this argument.

```
const fooBehavior = {
    actionHandlers: {
        [COMPONENT_CONNECTED]({action: {payload: {options}}}) {
            // Do stuff with options.bar
        },
        [USER_DEFINED_ACTION]({action: {payload: {options}}}) {
            // Do stuff with options.bar
        }
    }
};

createCustomElement('example-foo', {
    behaviors: [{
        behavior: fooBehavior
        options: {
            bar: 'baz'
        }
    }]
});
```

The **host** element is available as part of the payload of every lifecycle action handler defined in the behavior.

```
const fooBehavior = {
    actionHandlers: {
        [COMPONENT_CONNECTED]({
            action: {
                payload: {host}
            }
        }) {
            // host will be `example-foo`
        }
    }
};

createCustomElement('example-foo', {
    behaviors: [fooBehavior]
});
```

## Provided behaviors

UI Framework on Next Experience ships the following behaviors.

The @servicenow/ui-behavior-post-message package provides a behavior that helps you communicate with iframes.

```
import {createPostMessageBehavior, postMessageActions} from '@servicenow/ui-behavior-post-message';

const {POST_MESSAGE, MESSAGE_RECEIVED, SET_TARGET_WINDOW} = postMessageActions;

const postMessageBehavior = createPostMessageBehavior({
    targetOrigin: 'http://localhost:8080'
});

createCustomElement('postmessage-parent', {
    renderer: {
        type: snabbdom,
        view: (state, {dispatch}) => {
            return (
                <div>
                    <button on-click={() => dispatch(POST_MESSAGE, {value: 'hello'})}>send message to iframe</button>
                    <iframe
                        src="http://localhost:8080/iframe"
                        ref={element => dispatch(SET_TARGET_WINDOW, {targetWindow: element && element.contentWindow}}))}
                    ></iframe>
                </div>
            );
        }
    },
    behaviors: [postMessageBehavior],
    actionHandlers: {
      [MESSAGE_RECEIVED]({state, action}) {
        console.log('parent received message from iframe! message:', action.payload)
      }
    }
});
```

**Note:** This behavior can't be used more than once in a single component with the same **targetWindow** and **targetOrigin**. This is a rare edge case that you will probably never encounter. If you do, try splitting your component into separate components that each have a single responsibility.

**createPostMessageBehavior\(config\)** accepts the following configuration properties.

-   **__config.targetOrigin__**

    Required. The origin you expect the target to be from. See the [MDN documentation on postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) for more information.

-   **__config.setTargetWindowAction__**

    Optional. The action to dispatch to set the target window. You must dispatch this action with a valid target window before you can send or receive messages. Pass the target window in the action payload under the key **targetWindow**. Defaults to `postMessageActions.SET_TARGET_WINDOW`.

-   **__config.postMessageAction__**

    Optional. The action to dispatch to trigger a message to post to the target window. Defaults to `postMessageActions.POST_MESSAGE`.

-   **__config.messageReceivedAction__**

    Optional. The action that the behavior dispatches when it receives a message from the target window. The message is in the action payload. Defaults to `postMessageActions.MESSAGE_RECEIVED`.


The @servicenow/ui-behavior-local-storage package provides a behavior to interact more easily with **localStorage**.

**createLocalStorageBehavior\(config\)** accepts the following configuration properties.

-   **__config.key__**

    Required. The key to set in **localStorage**.

-   **__config.stateKey__**

    Optional. The key under which the behavior places the value from **localStorage** within the component's state. Defaults to the value of **key**.

-   **__config.behaviorKey__**

    Optional. The name of the behavior. Defaults to `localStorage`.

-   **__config.parse__**

    Optional. Set to `true` to have the behavior call `JSON.stringify` when setting the value to **localStorage** and `JSON.parse` when retrieving it. Make sure the value you use can be parsed and stringified; otherwise the behavior logs an error and doesn't work. Defaults to `false`.

-   **__config.setKeyName__**

    Optional. By default, the behavior namespaces your value under your component's name. For example, if you set **config.key** to `foobar` and your component's name is `my-component`, the key in **localStorage** is `MY-COMPONENT_foobar`. This avoids collisions in **localStorage** across many components. To change how the key is generated, pass a function to **setKeyName**. The function receives an object of `{key, properties, host}` and must return a string that the behavior uses as the key in **localStorage**.


```
import {createCustomElement} from '@servicenow/ui-core';
import {createLocalStorageBehavior, LOCAL_STORAGE_SET} from '@servicenow/ui-behavior-local-storage';

const behavior = createLocalStorageBehavior({key: 'myValue', parse: true});

createCustomElement('local-storage-behavior-example', {
    view(state, {dispatch}) {
        const myValue = state.behaviors.localStorage.myValue || 0;

        return (
            <button on-click={() => dispatch(LOCAL_STORAGE_SET, {value: myValue + 1})}>
                Value: {myValue}
            </button>
        );
    },
    behaviors: [behavior]
});
```

