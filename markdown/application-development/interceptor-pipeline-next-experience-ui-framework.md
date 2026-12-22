---
title: Interceptor pipeline
description: Use the interceptors array on an action handler to run additional effects before or after an action's main effect, creating a pipeline of effects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/interceptor-pipeline-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 2
keywords: [interceptors, interceptor pipeline, effects, action handlers]
breadcrumb: [Recipes, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Interceptor pipeline

Use the interceptors array on an action handler to run additional effects before or after an action's main effect, creating a pipeline of effects.

Sometimes you want more than one effect to run as the outcome of a dispatched action. For example, on dispatch of an action, you might want to run `createHttpEffect` and also run another effect that dispatches a new action.

The `interceptors` array, available on the action handlers object, lets you add effects and create an interceptor pipeline.

This topic shows different ways that you can use interceptors to chain effects and create an interceptor pipeline.

**Note:** Adding handlers to the effects array guarantees the execution order of the effects but does not guarantee the completion order. It does not work as expected if you rely on it to run an effect only after the first effect completes.

## Adding an effect function for execution to an existing effect

This example shows how interceptors can solve a use case where you want to dispatch an action along with `createHttpEffect`.

The following example code deletes the user using the `id` received in the payload of `RECORD_DELETED`, and at the same time also dispatches the action `DO_SOMETHING_ELSE`.

```
actionHandlers: {
    'RECORD_DELETED': {
        ...createHttpEffect('/api/now/table/sys_user/:id', {
            method: 'DELETE'
            pathParams: ['id'],
            successActionType: USER_DELETE_SUCCEEDED,
            errorActionType: USER_DELETE_FAILED
        }),
        interceptors: [
            context => ({
                ...context,
                effects: [
                    ...context.effects, {
                        effect: (dispatch) => {dispatch('DO_SOMETHING_ELSE')},
                        args: [context.coeffects.dispatch]
                    }
                ]
            })
        ]
    }
}
```

`createHttpEffect` returns an object with `effect` and `args`. The example spreads the returned object and then adds the `interceptors` array to it. As described in the interceptors documentation, interceptors are functions that work with a `context` object, which has `coeffects` and an array of `effects` to run.

The example adds a new object to the `effects` array in the `context`, with the `effect` to run and the `args` to pass to it.

In this case, the effect added by default runs before the main effect.

## Using before and after to manage effects

The interceptor you pass can also be an object with `before` and `after` properties, which mark effects to run before or after the main effect. The following example shows this pattern.

```
actionHandlers: {
    'SOME_ACTION' : {
        effect: () => {console.log('Executing main effect')},
        args: [],
        interceptors: [{
            // Adding an effect to run before the main effect
            before: context => ({
                    ...context,
                    effects: [...context.effects, {
                        effect: () => {
                            console.log('Executing effect before the main effect')
                        },
                        args:[]
                    }]
                })
            },{
                // Adding an effect to run after the main effect
                after: context => ({
                    ...context,
                    effects: [...context.effects, {
                        effect: () => {
                            console.log('Executing effect after the main effect')
                        },
                        args: []
                    }]
                })
            }
        ]
    }
}

//Output of the above snippet
Executing effect before the main effect
Something is happening
Executing effect after the main effect
```

The effects run before and after the main effect, forming an interceptor pipeline.

