---
title: Advanced options for Next Experience UI Framework
description: Learn about advanced options for building, testing, and deploying Next Experience UI Framework components.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/advanced-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Advanced options for Next Experience UI Framework

Learn about advanced options for building, testing, and deploying Next Experience UI Framework components.

-   **Append to meta**

    Use the **append-to-meta** property to identify which instance of a repeated component dispatched a shared action.

-   **Avoid render**

    Set the **nowAvoidRender** property to instruct the framework to skip a view re-render when a deep state update results in an equivalent value.

-   **Behaviors**

    Add reusable features such as key-bindings or resizing to a component at design time through the **behaviors** configuration property.

-   **Renderer**

    Specify a renderer for a Next Experience UI Framework component to control how its view renders when component state changes.

-   **Persisting metrics**

    Use the ui-metrics library to persist client interaction metrics to a Glide instance and relate them to Platform transactions.

-   **Interceptors**

    Interceptors are functions you can use to isolate cross-cutting concerns when executing effects and to simplify effect functions.

-   **Component modes and priorities**

    Component modes and priorities let you optimize application performance by controlling how and when individual components render, respond to changes, and initialize.

-   **Media**

    Add images or video that are stored on a ServiceNow instance to your component.

-   **Placeholders**

    Defer rendering of a Next Experience UI Framework component until it intersects the viewport, using the `nowPlaceholderHeight` and `nowPlaceholderWidth` properties to reserve its space until then.

-   **Accessibility**

    Dispatch the `ARIA_LIVE_REGION_UPDATE_REQUESTED` action to announce dynamic content changes to assistive technologies in components built on Next Experience UI Framework.


