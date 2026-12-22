---
title: Logs view in the Next Experience Inspector
description: The Logs view shows logs emitted by the instance and by components, with tools to record, filter, export, and reload them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/logs-inspector-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Inspector tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Logs view in the Next Experience Inspector

The **Logs** view shows logs emitted by the instance and by components, with tools to record, filter, export, and reload them.

The **Logs** view shows logs from two sources: the instance and the components on the page.

When you first open the Logs tab, the header appears above an empty log area.

## Header

The header includes the following:

-   Badge: A gray badge that shows the total number of logs recorded.
-   Last refreshed: The time the most recent logs were received from the backend or from the components.

## Log recording

Log recording is on by default. A small red flashing dot next to the last refreshed timestamp indicates that recording is active. To turn recording on or off, select the **Data** button to open the Data Recording Mixer.

## Log actions

Use the following options to manage logs:

-   **Record**: Starts a recording. Select the drop-down list next to the record button to choose the log level to record. While recording, all logs are captured, including activity in other tabs on the same instance. The outer ring of the record button in the upper corner is filled in to show that recording is active. To end the recording, select the button again.
-   **Clear**: Removes the currently recorded logs.
-   **Load logs**: Loads a valid log JSON file so you can review it again.
-   **Export**: Downloads the currently recorded logs in JSON format.

## Log list

The log list shows two types of logs:

-   Server logs: Backend logs that also appear in the Glide Session Debugger. Each server log includes a timestamp, a message, and a transaction ID. Server logs are identified by their **Source** value. Their **Component** value is `server`.
-   Client logs: Logs emitted by components. Each client log includes a timestamp, a message, and a component name.

Server logs require maint or admin permissions on the instance. Client logs require Xanadu or a later release.

## Logs to traces

To view the span that was active when a log was captured, select the link icon in the **Event** column. The Traces tab opens with the associated span selected. This feature is currently available only for client logs.

## Filters

Filters are on by default. You can turn them off.

-   **Severity**: Filters the **Severity** column. From left to right, the toggles are Error, Warning, Info, and Debug.
-   **Source**: Filters the **Source** column. From left to right, the toggles are Server and Client.

The filter bar filters logs by any column. Enter a component name, message content, or other text to narrow the list.

## Error messages

The following alerts can appear in the Logs view:

-   Invalid logs: Some logs aren't displayed because they don't follow the expected log format.
-   Authorization issue: You don't have admin or maint privileges. Server logs aren't available.
-   Unable to authenticate: The tool couldn't identify the current user. This can happen when you aren't on a ServiceNow instance or when the instance session is no longer valid. Server logs aren't available.
-   Logger provider not initialized: The `snUiLogger` client-side logger isn't initialized on the page. This usually means the instance is earlier than Xanadu. Client logs aren't available.

