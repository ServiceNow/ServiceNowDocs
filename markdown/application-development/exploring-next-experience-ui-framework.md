---
title: Exploring Next Experience UI Framework
description: Learn about Next Experience UI Framework concepts and features.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/exploring-next-experience-ui-framework.html
release: brazil
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 2
breadcrumb: [Next Experience UI Framework, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Exploring Next Experience UI Framework

Learn about Next Experience UI Framework concepts and features.

## Immutable data

Data state is read-only in the Next Experience UI Framework. New state objects are created as the result of pure functions as opposed to mutating objects. Immutable state is valid, which makes it easier to reason about because no other code can change the state object without your direct knowledge.

## Unidirectional data flow

The unidirectional data flow pattern is aptly named. It is data that flows in a single direction. In most MVC models the UI data flows bi-directionally, from the view to the model and the model to the view. This makes reasoning about how an application got into a specific state very difficult.

In the Next Experience UI Framework, data flow is unidirectional. An action is dispatched from the view, state is updated, and the updated state is passed back to the view ad infinitum.

**Note:** Not all dispatched action results in a state update.

## Isolated effect code

Any code that causes side effects, like a state update, should only be ran in the effect function for an action handler. This keeps all other code free from side effects making code easier to reason about and test. Additionally, side effects are easy to test because they are just functions that take arguments.

## Web components

The Next Experience UI Framework is based on web components. As such, a foundational knowledge of web components is necessary for properly designing and building Next Experience components.

## Life cycles

Web components provide life cycle callbacks for connection, disconnection, and attribute value change and a few other hooks. The Next Experience UI Framework does not directly expose these callbacks to the component author but provides the ability to define callbacks that are executed. These life cycle hooks are useful for placing business logic and, occasionally, when appropriate, lower level DOM interactions and bindings. These hooks keep the view free of any business logic making the view nothing more than a representation of state. This allows one to easily change the view library without significant refactoring.

## Shadow DOM

The Shadow DOM provides true encapsulation for web components, shielding them from the fragility of the global environment. In the Shadow DOM, styles are scoped — no styles bleed in or out. The DOM is isolated, so other libraries can't accidentally select and manipulate the component's DOM. All component views and styles are rendered in the Shadow DOM \(shadowRoot\).

## Slots

A `<slot>` is an optionally named tag that is a descendent in a component’s shadowRoot. The slot is a placeholder that the component author has chosen for consumers to insert markup. The markup nodes aren’t actual descendants of the shadowRoot. They are distributed nodes. Initially, this composition model can feel awkward and be difficult to understand. However, the model is extremely beneficial because it helps prevent a poor design from occurring in which the parent could have knowledge of a child or vice versa. Slots are the composition model for components.

