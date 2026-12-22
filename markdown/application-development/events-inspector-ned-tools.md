---
title: Events view in Next Experience Inspector
description: The Events view logs the actions and events that components dispatch on a page, with tools to filter, search, and inspect them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/events-inspector-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 4
breadcrumb: [Inspector tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Events view in Next Experience Inspector

The **Events** view logs the actions and events that components dispatch on a page, with tools to filter, search, and inspect them.

The **Events** view has a header and a content area. The header shows the total number of events, the number of new events since you last opened the Events tab, and the time the last event was dispatched. The header also includes tools to dispatch events, clear events, filter the list, and search the list.

The content area has two panels. The events log lists the events. The event details panel on the right shows the details of the selected event.

## Event recording

Event recording is on by default. A small red flashing dot next to the last event timestamp indicates that recording is active. To turn recording on or off, select the **Data** button to open the Data Recording Mixer.

## Dispatch action

Use the dispatch action button to dispatch an action or event from a component, using the component ID. Select the component from the list of components on the page. The action name is required. You can also enter the optional payload, meta, and error values.

## Clear events

Use the clear events button to remove all events logged so far. Clearing events also resets the total and new event counts.

## Event filters

Select the filter icon in the header to open the event filter panel. The filters you apply stay in effect when you switch views.

The event filter panel includes the following filters:

-   **Event Handlers**: Excludes event handlers from the events list by default. Use the drop-down list to include them.
-   **Action Types**: Shows only user events by default. Use the drop-down list to show framework actions, user actions, or both.
-   **Event Names**: A multiselect type-ahead list of all event types that have been dispatched.
-   **Component Tags**: A multiselect typeahead list of all available component names.
-   **Component Ids**: A multiselect typeahead list of all available component IDs, each paired with its component tag name. Enter an ID to find matching components.
-   **Component Subtree**: Filters events to a subtree of the components tree. The name and ID of the selected subtree root appear as a pill in the filter panel. Events dispatched by any component in the subtree are included. Selecting the root component clears this filter. To reset the filter, select the dismiss button on the pill.
-   **Time**: Filters events by the time they were dispatched. Set a **Start date time**, an **End date time**, or both. Both boundaries are inclusive. You can also select the less-than or greater-than icon in an event row, next to its timestamp, to apply this filter.
-   **Health Indicator**: Not applied by default. Use the drop-down list to filter events by **Undelivered events** or **Took too long to process**. To clear the filter, select the first empty option.
-   **Event Instances**: Applied when you select the follow-up actions icon or the open link icon in an event row. It filters by action IDs for follow-up actions, the exact action, or the parent action. Select **Clear** to remove this filter.

## Row-based event filter

To filter by a single event row, select the filter icon on that row. The filter panel opens with options based only on that row.

## Filter menu

To filter by an element in an event row, select and hold \(or right-click\) the element. The menu options depend on the element type:

-   Event: the event type. Options include show matching and filter out.
-   Component: the component ID and tag name. Options include show matching, filter out, and view in DOM.
-   Timestamp: the time the event was dispatched. Options include show before and show after.

Each menu includes a copy option that copies the element value.

## Search bar

Text you enter in the search bar finds and filters events across the entire action payload object. The search starts after you enter three or more characters.

## Events log

The events log lists the events dispatched across the entire page. Each row shows the action type, the component name, the time of dispatch, and the following details:

-   Duration of the action. Available on instances running Xanadu and later.
-   Action chain. Available on instances running Xanadu and later.

Each row includes a copy button that copies the action data. For user actions, each row also includes a dispatch button. Select it to open a dialog box with the action data prefilled. Select the **Dispatch** button in the dialog box to dispatch the action.

## Action chain

The action chain shows the path of a dispatched action. It starts at the origin, the action that first dispatched the action, and ends where the action was handled. The component that handled the action is highlighted in green. All other components are highlighted in gray.

The action chain uses the following icons:

-   Open link icon: adds an action instance filter for that action's action ID.
-   Circle stop icon: indicates that stop propagation was called on this action, so the action doesn't bubble up further.
-   Circle ellipsis icon: filters all follow-up actions dispatched after this action. Adds an action instance filter for the follow-up actions' action IDs.
-   Arrow right icon: indicates the next action or element in the action chain.
-   Plug slash icon: indicates that the element was disconnected from the DOM when the action was dispatched.

## Event details

The event details panel shows the details of the event selected in the events log. It includes the action type, component name, and component ID shown in the log, along with the **meta**, **payload**, **error**, **actionData**, and **actionChain** values.

To copy a non-primitive value, such as an array or object, along with its children, select the copy icon next to the value.

