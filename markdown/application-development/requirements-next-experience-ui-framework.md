---
title: Next Experience UI Framework requirements
description: Follow these coding standards and requirements to keep your UI Framework components forward-compatible and avoid common pitfalls.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/requirements-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-16"
reading_time_minutes: 2
keywords: [UI Framework, requirements, coding standards, browser support]
breadcrumb: [Explore, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Next Experience UI Framework requirements

Follow these coding standards and requirements to keep your UI Framework components forward-compatible and avoid common pitfalls.

This topic contains coding standards and requirements for ensuring forward compatibility and preventing common pitfalls when you build UI Framework components. If you don't follow this guidance, you might experience issues when upgrading to new releases.

## Supported features

Any framework capability that is not documented here is unsupported. Do not use undocumented capabilities.

## Properties

Follow these requirements when you work with component properties.

-   **Guarding**

    Do not assume that all properties for a component are set. Guard your component code against receiving none, or only a subset, of its properties. For example, a view or effect function that relies on a specific property must check that the property exists before running code that depends on its value. This might mean returning `null` from the view, or wrapping the effect code in an `if` block.

-   **Resolved properties**

    In effect functions, always access properties using `coeffects.properties`. `coeffects.state.properties` is not resolved.

-   **Setting properties**

    If you need to set properties from within a component, always use the `updateProperties` helper. Properties that are not defined in the component configuration are not set.

-   **Property types**

    Use the type specified for a component property in the Now Design System documentation, for example Boolean or Number.


## Actions

An `action.payload` must be an object.

## State

Do not directly mutate state, for example by setting `state.foo = true`. Use `updateState` instead, for example `updateState({path: 'foo', value: true, operation: declarativeOperations.SET})`.

## Browser code scheduling

Do not schedule code execution through the browser \(for example, using `setTimeout`\) to wait for operations to finish in UI Framework on Next Experience. This approach is never guaranteed to work. Instead, use the appropriate lifecycle action handler, such as `COMPONENT_RENDERED`.

## Action handler scheduling

Action handlers are not guaranteed to run synchronously or immediately, so you cannot pass objects into a dispatch payload that depend on that behavior. For example, you cannot pass a native event object through an action payload and then call `event.preventDefault()` in the action handler and expect it to work correctly, because the default behavior might already have occurred by the time the action handler runs.

## DOM node references

In general, avoid referencing nodes in the shadow root that were created by the component's view function. If a use case requires doing so, guard against the node not having been created. The view is only guaranteed to have rendered and the DOM patched in the `COMPONENT_RENDERED` lifecycle.

## Browser support

The following table lists the lowest supported version for each browser.

|Browser|Version|
|-------|-------|
|Google Chrome|84.0+|
|Firefox|Firefox ESR Firefox 68.10+, Firefox 78+|
|Internet Explorer|Not supported|
|Microsoft Edge|Not supported|
|Microsoft Edge Chromium|84.0+|
|Safari|12+|

