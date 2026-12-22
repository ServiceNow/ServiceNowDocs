---
title: Code execution
description: The Next Experience UI Framework schedules all code execution asynchronously, based on priority.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/code-execution-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 5
keywords: [code execution, priority queues, scheduling, dispatch, effects, interceptors]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Code execution

The Next Experience UI Framework schedules all code execution asynchronously, based on priority.

This topic assumes you're familiar with the Next Experience UI Framework and understand dispatching, lifecycle action handlers, effects, helpers, and views.

The Next Experience UI Framework schedules the execution of all code based on priority. All code of the same priority executes in the order it was queued, first in, first out \(FIFO\). Priority queues are independent of each other. A lower-priority queue is not guaranteed to drain before a higher-priority queue. There is no relationship between priority queues, and any perceived timing sequence between the execution of different priorities is not guaranteed.

**Note:** All code execution in the UI Framework is asynchronous and scheduled based on priority. The only guarantee the framework makes is that code of the same priority executes in the order in which it was scheduled \(FIFO\). Updater functions and inversion of control through life cycles ensure that component code doesn't break when UI Framework implementation details change. Any perceived timing relationship between priorities, or "waiting" for code to execute through browser scheduling such as `setTimeout`, is not guaranteed.

## Priority queues

As a component author, you don't need to be concerned with priorities, but understanding this part of the Next Experience UI Framework scheduler is helpful. The framework defines five priorities:

-   **P0**

    Code that is important to making the UI responsive and that must execute immediately to provide value, such as `COMPONENT_DOM_READY`, `COMPONENT_DOM_TREE_READY`, `COMPONENT_RENDERED`, `COMPONENT_TREE_RENDERED`, and `COMPONENT_DISCONNECTED`.

-   **P0.5**

    Used internally to schedule deferred1 tasks.

-   **P1**

    Component renders.

-   **P2**

    Dispatch, state, and property updates \(with some nuances, described in the sections that follow\).

-   **P3**

    Property reflection.


The queue implementation and clock may change in the future. The prioritization of code by type and the FIFO execution order of code at the same priority will not change.

## Execution paths and scheduling

The following code execution paths and scheduling are of interest to component authors.

## Property set

A property setter is called when a defined property is set, or when the related observed attribute value changes. This can happen by calling `updateProperties`, through JSX rendering, or by programmatically setting the property or observed attribute.

If the value changes, the framework dispatches the `COMPONENT_PROPERTY_CHANGED` event, runs the associated effects, and schedules component renders. This includes renders for any component that selects the property value that was set. There is no timing relationship between the `COMPONENT_PROPERTY_CHANGED` event and component renders; the execution of this code is asynchronous.

## dispatch, updateProperties, and updateState

`dispatch`, `updateProperties`, and `updateState` are scheduled according to perceived priority. Any chain of events that originates from the view is deferred1, but scheduled as P0. All other chains are scheduled as P2.

## Effect runner

The effect runner executes the interceptors2 associated with an action type and component in response to the scheduled dispatch. This deferment of code execution is what makes calling `action.preventDefault` possible. This implementation may be refactored in the future, but the deferment will always exist in some form to support the `action.preventDefault` feature.

## Renders

Components render when their properties or state change. Renders are scheduled at P1 priority. If multiple renders for the same component instance are queued, only the latest one executes; the framework drops all previous render requests. Because of this, don't associate business logic with renders.

## Making sense of a reactive framework

Stop thinking of code as a sequence of steps. Think of it as functions reacting to events.

Trying to make asynchronous code behave synchronously is a losing battle. The JavaScript concurrency model is a non-blocking event loop. Functions in the queue can't be preempted and run until completion. If a function runs too long, it blocks user interactions and makes animations janky. This is why the UI Framework prioritizes, schedules, and batches the execution of all code. The contract for prioritizing, scheduling, and batching is minimal, so the framework can make wide-sweeping implementation and scheduling changes without breaking component authors who adhere to the contract. The end goal of these changes is usually optimization.

This system is simpler than it sounds, and its design aligns with the environment in which it operates: functions reacting to events. Everything is an event \(action\). The goal is to provide the events, data, and utilities needed to build stable and maintainable components. If solving a common use case seems complicated, a new UI Framework event or API might be required.

## How to avoid issues

The simplest way to avoid most issues is to remember that you are writing a function that responds to an event. Trying to coordinate the execution of functions in an asynchronous environment always eventually results in a non-deterministic outcome. For example, don't assume that a render has occurred by the time a `COMPONENT_CONNECTED` effect runs; this may or may not be true. When you need to execute code in response to a render, use the `COMPONENT_RENDERED` event instead.

Similarly, don't assume that a render with updated state and properties has patched the DOM before an event listener callback runs in the view. For instance, `mousemove` may fire several times before a render occurs. If the callback function calls `updateProperties` or `updateState`, the state might be stale. The UI Framework provides updater functions for `updateProperties` and `updateState` that ensure state and properties are up to date when the corresponding update occurs.

**Note:** Respond to events and use the APIs that the UI Framework provides.

## Epilogue: perfection is a myth

The perfect software system doesn't exist; it's an illusion. In some cases, there is overhead and awkwardness. In most cases, these are simply tradeoffs of solving the larger problem. If that's true, the system is well designed. In other cases, overhead or awkwardness might point to a poor design or a missing feature. If you encounter overhead or awkwardness, report it so the framework team can address it.

## Footnotes

-   **1**

    The deferment is an artifact of a previous design and will likely change in the future. It is noted here for completeness. The important aspect is that the priorities and queue processing order \(FIFO\) will not change.

-   **2**

    Effects are treated as interceptors within the UI Framework.

-   **3**

    Origin is the element that dispatched the action.


