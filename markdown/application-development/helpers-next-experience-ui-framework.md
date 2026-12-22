---
title: Next Experience UI Framework helpers
description: Next Experience UI Framework provides four helper functions and dispatch for use in views and effects: updateState, updateProperties, updateContext, and logger.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/helpers-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 5
keywords: [helpers, updateState, updateProperties, updateContext, logger, UI Framework on Next Experience]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework helpers

Next Experience UI Framework provides four helper functions and `dispatch` for use in views and effects: `updateState`, `updateProperties`, `updateContext`, and `logger`.

In addition to `dispatch` into views and action handler effects, Next Experience UI Framework provides four helper functions to simplify state updates, property updates, context updates, and logging: `updateState`, `updateProperties`, `updateContext`, and `logger`.

## updateState

A helper in the view and action handler coeffects that helps you update nested immutable state for many common use cases. It uses an object that declaratively describes the desired update.

```
setInitialState() {
  return {
    animals: {
      cats: []
    }
  };
}

updateState({
  path: 'animals.cats',
  value: 'Whiskers',
  operation: declarativeOperations.PUSH
});
```

## updateProperties

Aside from passing in new properties via JSX or attributes via HTML, a component can update properties internally by calling the `updateProperties` helper from a view or an effect.

```
import {createCustomElement} from '@servicenow/ui-core';
import snabbdom from '@servicenow/ui-renderer-snabbdom';

const view = ({properties: {name}}, {updateProperties}) => (
    <button on-click={e => updateProperties({name: 'Slartibartfast'})}>Hello {name}!</button>
);

createCustomElement('my-element', {
    renderer: {type: snabbdom},
    view,
    properties: {
        name: {default: 'Fred'}
    }
});
```

Avoid setting properties internally instead of passing them down externally. This functionality exists primarily for unmanaged primitive components and to support complex ARIA use cases.

## updateContext

A helper in the view and action handler coeffects for updating context values. It uses an object that declaratively describes the desired update.

```
updateContext({
  context: animalsContext,
  path: 'cats',
  value: 'Whiskers',
  operation: declarativeOperations.PUSH
});
```

## logger

A helper in the view and action handler coeffects that helps you collect and print logs for components. By default, collected logs print to the `console`. `logger` is an object that contains the following functions.

The following functions each take two parameters, `message` and `attributes`:

-   `debug` - Emits a `debug` message.
-   `info` - Emits an `info` message.
-   `warn` - Emits a `warn` message.
-   `error` - Emits an `error` message.

```
logger.info('This is an info message');
logger.debug('This is a debug message', {height: 50, tag: 'myTag'});
logger.error('This is an error message', {customAttribute: 'myAttribute'});
```

The following function takes two parameters, `message` and `options`:

`emit` - Emits a message with a custom level. The default level is `info`.

```
logger.emit('Emits an info message');
logger.emit('Emits a warning', {level: 'warn', attributes: {customAttribute: 'myAttribute'}});
```

## Helper updaters

All code in UI Framework is scheduled — it runs asynchronously. This includes the execution of the underlying implementation of helpers, such as `dispatch`, `updateState`, and `updateProperties`. When a helper executes, it pushes a task onto a scheduler queue. The operation is then scheduled to run based on priority and when the main thread has availability. The only guarantee the scheduler makes is that tasks of the same priority execute in the order in which they were added to the queue. Helper updaters guarantee that state, properties, and context are up-to-date at the time of execution.

Helper updaters are necessary when a helper argument references state, properties, or context. This is because the helper could execute multiple times in a closure before the state, properties, and context are updated. An example of this is an event listener in the view that calls a helper that relies on state, properties, or context. A user could repeatedly click or move their mouse rapidly. If a render doesn't patch or update the DOM before the next execution of the event listener, the view loses updated properties or state. The previous helper call's changes are discarded. The view then runs with stale data. As a result, any state, properties, or context the helper uses will not be up-to-date during the subsequent task execution.

This can also happen when the execution of code that calls a helper is scheduled outside of UI Framework. For example, when an event listener is debounced or throttled. Code that executes in a `setTimeout`, `requestAnimationFrame`, `requestIdleCallback`, or a similar API also needs to use helper updaters.

**Note:** If a helper argument references state, properties, or context, you must use an updater `function` to guarantee that state, properties, and context are up-to-date at the time of execution.

The following are a few example usages. Each updater returns a description of the action UI Framework should perform.

## dispatch dispatcher

A `dispatch` dispatcher should return an object with a description of what to dispatch at the time of execution: `type`, `payload`, `meta` \(optional\), and `error` \(optional\). The return value can optionally contain a `shouldDispatch` property, which instructs UI Framework whether to perform the dispatch at the time of execution.

```
dispatch(({properties, state}) => {
    return {
        type: 'NOW_CLICKY#CLICKED_SET',
        payload: properties.clicked,
        shouldDispatch: state.shouldIDoThis // optional; default is true
    };
});
```

## updateProperties updater

An `updateProperties` updater should return an object with a description of what to update at the time of execution. The description should use the declarative state update syntax. The return value can optionally contain a `shouldUpdate` property, which instructs UI Framework whether to perform the update at the time of execution.

```
updateProperties(({properties, state}) => {
    return {
        path: 'clickedCount',
        value: properties.clickedCount++,
        shouldUpdate: state.shouldIDoThis // optional; default is true
    };
});
```

## updateState updater

An `updateState` updater should return an object or an array of objects. Each object describes what to update at the time of execution, using the declarative state update syntax. The return value can optionally contain a `shouldUpdate` property, which instructs UI Framework whether to perform the update at the time of execution.

```
updateState(({state}) => {
    return {
        path: 'clicked',
        operation: declarativeOperations.SET,
        value: !state.clicked,
        shouldUpdate: state.shouldIDoThis // optional; default is true
    };
});

updateState(({state}) => {
    return ([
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
});
```

## updateContext updater

An `updateContext` updater should return an object with a description of what to update at the time of execution. The description should use the declarative state update syntax, plus the context to update. The return value can optionally contain a `shouldUpdate` property, which instructs UI Framework whether to perform the update at the time of execution.

```
updateContext(({state}) => {
    return {
        context: themeContext,
        value: state.selectedTheme,
        shouldUpdate: state.shouldIDoThis // optional; default is true
    };
});
```

