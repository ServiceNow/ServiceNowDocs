---
title: Activity stream
description: The activity stream displays a running history of updates and communications within a record. Agents can use this information to gather context about record activities including field changes, attachments, and comments or work notes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/csm-config-ws-activity-stream.html
release: brazil
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 3
breadcrumb: [CRM Workspace features, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activity stream

The activity stream displays a running history of updates and communications within a record. Agents can use this information to gather context about record activities including field changes, attachments, and comments or work notes.

\[Omitted image "csm-default-record-page-activity-stream.png"\] Alt text: The activity stream in the CRM Workspace is central to the record page and shows the record activity, including the user, action, and time

The activity feed within the activity stream contains entries or posts for each record activity. Each post is made up of the following elements:

-   An icon that represents the type of post.
-   The title of the post and details such as the post date and time.
-   The content of the post \(which can be truncated depending on the length\).
-   The actions available on the post such as flagging or tagging.

## Using the activity stream

Agents can search, filter, and sort the posts in the activity stream. Agents can also flag or tag posts.

<table id="table_znz_tf3_blc"><thead><tr><th>

Action

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Collapse the posts

</td><td>

Provides an overview of case activities. Posts include brief one-line summaries of the record activities and relative timestamps.

</td></tr><tr><td>

Expand the posts

</td><td>

Provides detailed information for individual activities. Posts include the full context of comments and work notes, detailed email message information, and previews of attachments.

</td></tr><tr><td>

Filter the posts

</td><td>

Filter the posts in the activity stream in multiple ways:-   Post types: Filters based on the type of activity.
-   Field changes: Filters based on the type of field change in the record.
-   Flagged: Filters based on flagged activity \(available only when at least one post is flagged\).
-   Tags: Filters based on tagged activity \(available only when at least one post is tagged\).
-   Posted by

</td></tr><tr><td>

Search the posts

</td><td>

Search the posts in the activity stream by entering keywords in the search box.

</td></tr><tr><td>

Sort the posts

</td><td>

Sort the posts in the activity stream by newest to oldest or oldest to newest.

</td></tr><tr><td>

View attachments

</td><td>

Expand a post with an attachment and select the attachment to open it in a modeless dialog.

</td></tr><tr><td>

Flag or tag a post

</td><td>

Hover on a post to reveal the available actions.-   Select the flag icon to flag a post.
-   Select the tag icon to tag a post and then select the desired tag.

</td></tr><tr><td>

Compose comments, work notes, and emails

</td><td>

Use the activity stream compose component to add comments or work notes to the record and to send emails. Agents can compose text either in the activity stream or in a modeless dialog.

</td></tr></tbody>
</table>For more information, see [Using the Activity stream in Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/using-activity-stream-configurable-workspace.md).

## Configuring the activity stream component

The activity stream component displays a list of changes made to a record. Different configurations of the activity stream component are included on each of the [record pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-config-workspace-record-pages.md) available with CRM Workspace.

Users with the administrator role can configure and customize the activity stream component in UI Builder. For more information, see [Activity Stream](https://horizon.servicenow.com/workspace/components/now-activity-stream-connected?release=brazil).

## Activity stream components

The Activity Stream component on a record page displays the record history. Agents can use this component to filter, search, and sort through this history. For more information, see:

-   [Activity Stream component setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/activity-stream-component-uib-setup.md)
-   [Activity Stream](https://horizon.servicenow.com/workspace/components/now-activity-stream-connected?release=brazil)

The Activity Stream Compose component is a subcomponent of Activity Stream. This component displays journal fields as text boxes and enables agents to post comments or work notes to the record or to create and send emails. For more information, see:

-   [Activity Stream Compose component setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/activity-stream-compose-component-uib-setup.md)
-   [Activity Stream Compose](https://horizon.servicenow.com/workspace/components/now-activity-stream-compose-connected?release=brazil)

## Additional information

For more information about working with the activity stream, see the following topics in the [Configurable Workspace UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/workspace-landing-page.md) documentation:

-   [Administering Activity stream for Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/administer-activity-stream-configurable-workspace.md)
-   [Using the Activity stream in Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/using-activity-stream-configurable-workspace.md)

