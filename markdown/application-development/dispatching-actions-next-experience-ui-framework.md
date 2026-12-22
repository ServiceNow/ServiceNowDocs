---
title: Next Experience UI Framework actions
description: Actions are the primary way a Next Experience UI Framework component notifies the application or other components that something meaningful has happened, usually in response to a user interaction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/dispatching-actions-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 1
keywords: [actions, dispatch, action bubbling, payload, meta data]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework actions

Actions are the primary way a Next Experience UI Framework component notifies the application or other components that something meaningful has happened, usually in response to a user interaction.

Actions are emitted using the `dispatch` function, which is passed into the view and action handlers.

```
view(state, {dispatch}) {
    function buttonClicked() {
        dispatch('BUTTON_CLICKED');
    }

    return <button on-click={buttonClicked}>Click me!</button>
}
```

## Dispatch

The `dispatch` function is used to emit actions. `dispatch` takes four possible arguments.

-   `type` -- The action being emitted.
-   `payload` -- The payload object associated with the action type.
-   `metaData` -- Any meta data associated with the action type.
-   `error` -- `true` or `false`, indicating whether the action signifies an error.

```
dispatch(
    'SOMETHING_HAPPENED',
    {
        /* payload */
    },
    {
        /* meta */
    },
    {
        /* error flag: true | false */
    }
);
```

`type`

Although not strictly enforced, follow these guidelines when naming action types.

-   Names should be UPPER\_SNAKE\_CASE.
-   Names should be past tense. The component should notify that something has already happened; anything that cares about the issue can react accordingly. For example, `USER_SELECTED` fetches a user, and `ITEM_CHANGED` sets state with the current item.
-   Use constants wherever actions are being dispatched or handled.

```
const USER_SELECTED = 'USER_SELECTED';
dispatch(USER_SELECTED);
```

`payload` \(optional\)

Action payloads must be an object containing relevant data needed when handling the action type. The payload is `undefined` if not provided when dispatching an action.

**Note:** If the action payload is a primitive type, it results in inconsistent behavior when combined with the `options` behavior or with `appendToPayload` as an object.

`metaData` \(optional\)

Action meta data must be an object containing additional information about the action that is not contained in the payload.

`error` \(optional\)

The `error` flag is a Boolean value indicating whether the action type signifies an error.

## Action bubbling

Actions are unidirectional and bubble up through the DOM hierarchy, so they are observable from any component ancestor. Actions are not observable from sibling or child components.

