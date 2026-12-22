---
title: Components view in the Next Experience Inspector
description: The Components view shows Next Experience components on a page, with their properties, state, action handlers, actions, and journal of updates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/components-inspector-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 5
breadcrumb: [Inspector tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Components view in the Next Experience Inspector

The **Components** view shows Next Experience components on a page, with their properties, state, action handlers, actions, and journal of updates.

The **Components** view has two parts. The header contains the **Inspect Element** button and a search bar. The content area is divided into two panels. The components tree on the left shows the component hierarchy, and the component details panel on the right shows information about the selected component.

## Inspect Element

Use the **Inspect Element** button to select a Next Experience component on the page and examine it in the developer tools panel.

When the feature is enabled, the button has a background color. As you hover over elements on the page, the component under the pointer is highlighted with an overlay. The selection also updates in the components tree and the component details panel.

To turn off the feature, select the button again or select an element on the page. The last selected element stays selected in the components tree.

## Search bar

Text you enter in the search bar recursively finds and highlights matches in the components tree. The search covers component names, component IDs, property names, and property values. Matches also appear in the component details panel for the selected component. Search helps you find components in pages with large or deeply nested trees.

When you enter search text, the actions panel is available. It includes buttons to go to the previous and next results, a count of results, and a button to clear the search text. Press the Enter key to go to the next result.

## Components tree

The components tree shows all Next Experience components and `iframe` elements on the page. It includes nested and slotted components, but it excludes other elements. Each node shows property values for the component, or attributes for an `iframe`. Long values are truncated. To see the full values, select the component to show its details.

In the components tree, you can do the following:

-   Hover over a component to highlight it on the page. A vertical bar connects the opening and closing tags of the component.
-   Select a component to show its details in the component details panel.
-   Select the arrow to the left of a component to expand or collapse it.

## Metadata tree

The metadata tree is an alternate version of the components tree. Turn it on or off with the **Metadata View** toggle. The metadata tree is similar to the content tree in UI Builder and excludes elements that aren't part of the UI Builder experience. All components tree functions are available in the metadata tree.

If you select an element in the components tree and then turn on the metadata view, the component details panel closes. This happens when the element isn't part of the metadata tree.

A component listed in a macroponent composition that isn't in the DOM appears in the metadata tree as a yellow node with a warning icon. These nodes can't be selected because no source data is available for them.

## Component details

The component details panel shows details for the component selected in the components tree. The top bar shows the component name and component ID, separated by a number sign \(\#\).

If the component has related events, a **View Events** button appears. Select it to go to the Events tab with a **Component IDs** filter applied for that component. All other filters reset to their default values.

For a Next Experience UI Framework component, the details panel has four tabs:

-   **Properties**: the properties of the component and their configuration.
-   **State**: the state object of the component, shown as a read-only tree.
-   **Action Handlers**: the action handlers defined for the component.
-   **Actions**: the actions the component has dispatched.

For an `iframe` element, the details panel shows all of its attributes.

## Copy content

You can copy content from the component details tabs to the clipboard at two levels:

-   Tab level: select the copy icon in the top right corner of a tab to copy its entire contents.
-   Content level: select the copy icon next to a non-primitive value, such as an array or object, to copy that value and its children.

## Properties tab

The **Properties** tab shows the properties of the selected component and information about its configuration. To view the configuration, select the property label.

If a property is bound to a selectable property of another component, select the property value to go to the source component.

You can edit the value of a property that isn't persisted, such as a selectable property or a computed property. Double-click the value to open a dialog box where you can change and validate the value. When a schema is available for the property, the dialog box warns you about incompatible values.

## State tab

The **State** tab shows the entire state object of the selected component as a read-only tree.

## Action Handlers tab

The **Action Handlers** tab lists all action handlers for the selected component.

## Actions tab

The **Actions** tab lists all actions the selected component has dispatched. Two more icons appear on the right when you select this tab: one to dispatch a new action and one to clear the action list.

To dispatch an action, select the dispatch action icon. Select a component from the list of components on the page, and enter the action name, which is required. You can also enter the optional payload, meta, and error values.

To clear the logged actions, select the clear actions icon. Clearing also resets the search bar and removes the search text.

## Journal tab

The **Journal** tab lists the state updates, property updates, actions handled, and actions dispatched for a component since the last refresh. The list includes all state and property updates since the last refresh, not only the current values.

Use the filters to show or hide each of the four update types. Actions dispatched and actions handled are hidden by default. To change the chronological order of the list, select the sort order icon.

For state and property updates, the list shows the value within the overall object that changed. Select the view details icon to see the past value, the current value, and the diff. In the diff, green lines show additions and red lines show deletions. Turn on the diff toggle to show only the changed values and hide unchanged ones.

For actions dispatched and actions handled, the list shows the action name and whether the action was dispatched or handled. Select the link icon at the end of an action row to open that action in the Events tab.

