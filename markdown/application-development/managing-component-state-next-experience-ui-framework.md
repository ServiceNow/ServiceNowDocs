---
title: General guidelines for managing component state
description: Follow these general guidelines for managing component state in Next Experience UI Framework, including how to separate rendering logic from state-management logic using primitive and container components.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/managing-component-state-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-09-22"
reading_time_minutes: 1
keywords: [component state, UI Framework, primitive component, container component, updateState]
breadcrumb: [General guidelines, Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# General guidelines for managing component state

Follow these general guidelines for managing component state in Next Experience UI Framework, including how to separate rendering logic from state-management logic using primitive and container components.

## Component design

When you create a component, start with the most primitive version of it: a component that renders a view from the properties its parent passes in, and does nothing else. A diagram of this primitive component \(for example, `user-component.js`\) shows a single component box that receives properties as input from its parent and produces rendered output. Data flows in one direction, from parent to component, and the component's only responsibility is to render that data.

Build this primitive component first because it is easier to reuse and test: it receives data through its properties and renders that data without managing any state of its own.

Next, build a container component that manages state and passes the resulting data down to the primitive component for rendering \(for example, `user-container-component.js`\). A diagram of this container component shows the same primitive-component box nested inside a larger container-component box. The outer box owns the state-management logic, computes the data the primitive component needs, and passes that data down through properties. The inner, primitive component keeps its single responsibility of rendering.

Compose primitive and container components to build more complex components and applications: container components manage state, and primitive components render it.

## Manage component state

Use two mechanisms to manage a component's state:

-   Properties
-   State

A component's properties are its public API: the mechanism a parent uses to pass data into the component for rendering. The framework persists non-dynamic properties to the component's state as `state.properties`. It does not persist dynamic properties, such as computed properties, but combines them with the persisted state before passing the result into the optional `transformState(state)` function or into `view(state)`.

Call the `updateState` helper from within the view or from an action handler to update a component's state. This flow works as follows: the view or an action handler calls `updateState` with the fields to change, `updateState` merges those fields into the component's existing state, and the component re-renders using the updated state.

