---
title: Home view in the Next Experience Inspector
description: The Home view shows counts of components and events on a page and flags health indicators that can point to potential issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/home-inspector-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 4
breadcrumb: [Inspector tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Home view in the Next Experience Inspector

The **Home** view shows counts of components and events on a page and flags health indicators that can point to potential issues.

The **Home** view is a dashboard of component and event health indicators. Each health indicator is a card that shows a count of components or events and flags possible issues on the page.

Each card shows a title, a count, and a question mark icon. Select the icon to open a pop-up window that describes the health indicator. Select **Details** to go to the tab that lists the affected items, with the health indicator filter applied.

To show or hide the component and event sections, select the chevron icon in the section header.

## Component health indicators

The component health indicators section displays the component-level cards. The **Total components** card is visible. The other cards appear only when the page has related issues.

Select **Details** on the **Total components** card to go to the **Components** tab with no filter applied. On the other cards, the **Components** tab opens with the health indicator filter applied. A badge shows the number of affected components or properties. Select the X in the badge to clear the filter.

Each row in the table of affected components includes a details column that describes the component and its health indicator. Select a row to show the component in the components tree inspector, with the component selected and scrolled into view. Select the X in the top right corner of the inspector to return to the table.

## Total components

The total number of Next Experience UI Framework components on the page. This card is visible, even when the page has no components.

## Broken selectable props

Selectable properties let one component reference and use a property from another component. A property is selectable when its definition sets the **selectable** flag to `true`.

Broken selectable properties interrupt the flow of property values between components. This can cause outdated values and inconsistent user interface behavior. The card appears only when the page has broken selectable properties and shows their count.

Possible causes include the following:

-   The component ID in the property selector doesn't exist.
-   The component exists but doesn't have the specified property.
-   The property isn't configured as selectable.
-   The JSON path to the referenced property is invalid.

## Components with same ID

Developers can specify component IDs. If they don't, the Next Experience UI Framework generates unique IDs automatically. Automatically generated IDs rarely match, so duplicate IDs usually occur when developers assign the same ID to more than one component manually.

Components that share an ID can conflict in event handling and style application, and in some cases render incorrect content. Shared IDs also make issues harder to trace. The card appears when more than one component shares an ID and shows the number of affected components.

## State too big

A component's state is the dynamic data that affects its behavior and appearance, such as user input, configuration settings, and changes made during the component's lifecycle.

A state is considered too big when its state object has more than 1,000 total nodes, counting both width and depth. Two causes are common:

-   Width: a state with many properties is harder to manage and more likely to contain bugs.
-   Depth: deeply nested objects or arrays make specific information harder to access and maintain.

Large states slow rendering and reduce the efficiency of state management. The card appears when more than one component has a state that is too big and shows the number of affected components.

## Excessive DOM depth

The Document Object Model \(DOM\) is the structure a browser builds from a web page's elements. The DOM depth of a component is the number of nested levels.

A component has excessive DOM depth when its depth is greater than 32. Web pages perform best with fewer than about 1,500 DOM elements and a tree depth of fewer than 32 levels. Each parent element should have fewer than 60 child elements. Common causes include the following:

-   Deeply nested HTML elements or complex component structures.
-   Dynamically generated elements that aren't cleaned up.
-   Frameworks that generate complex DOM structures automatically.

Excessive DOM depth can significantly slow page rendering and make the user interface less responsive. The card appears when more than one component has excessive DOM depth and shows the number of affected components.

## Event health indicators

The event health indicators section displays the event-level cards. The **Total events** card is visible. The other cards appear only when the page has related issues.

Select **Details** on the **Total events** card to go to the **Events** tab with filters applied that display all events. On the other cards, the **Events** tab opens with the health indicator filter applied. Select the X in the filter badge to clear the filter.

## Undelivered events

DOM events let elements in a web application communicate. They trigger actions such as form submissions, user interface updates, and data changes. An event that isn't delivered can break interactions and make features unresponsive. Two causes are common:

-   The event name is undefined, often because of an incorrect import. The event isn't recognized or dispatched.
-   The component that dispatched the event disconnects before the event is handled. This can happen when an action is dispatched from the `COMPONENT_DISCONNECTED` lifecycle action.

## Events took too long to process

Event handling should take less than 50 ms so that interactions feel responsive. Slower handling can make the application feel sluggish and frustrate users. Common causes include the following:

-   Complex component re-renders, when an event updates the state or properties of a component with a complex DOM or state.
-   Resource-intensive operations, such as fetching large data sets or running heavy computations in an event handler.
-   Synchronous operations, particularly in loops or callback functions, which block event handling.

