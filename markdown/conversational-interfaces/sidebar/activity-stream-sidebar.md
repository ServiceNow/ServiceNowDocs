---
title: Activity stream in Sidebar
description: With Sidebar integrated into the activity stream, you can link to discussions and post discussion messages to the related record’s activity stream.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/sidebar/activity-stream-sidebar.html
release: brazil
product: Sidebar
classification: sidebar
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [sidebar, Virtual Agent, activity stream, Polaris, Core UI, discussion, tile]
breadcrumb: [Exploring Sidebar, Sidebar, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Activity stream in Sidebar

With Sidebar integrated into the activity stream, you can link to discussions and post discussion messages to the related record’s activity stream.

**Note:** Sidebar and discussion tiles are available only with Next Experience and not in Core UI.

When you start a Sidebar discussion, the activity stream automatically displays a corresponding discussion tile. Users who have access to the record can also access the discussion from the activity stream. You can post messages from Sidebar discussions to the activity stream as editable Sidebar posted messages, which you can add and remove as needed. For general information about activity streams, see [Activity streams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_activity-streams.md).

When you start a Sidebar discussion, a tile corresponding to the discussion is automatically added to the activity stream.

\[Omitted image "sidebar-activity-stream-example-1.png"\] Alt text: Sidebar tile, indicated by an arrow, within the activity stream.

\[Omitted image "sidebar-activity-stream-tile-example.png"\] Alt text: Sidebar tile with numbered callouts for the discussion details, participant photos, and discussion creator.

| | |
|---|---|
|1|Sidebar discussion name, conversation type, and date and time the discussion started.|
|2|Profile pictures of the participants. If there are more than five participants, a badge displays the number of additional participants.|
|3|Name of user who created the Sidebar discussion.|

The primary record card appears as part of the activity stream and displays the following information:

-   Record ID
-   Short description
-   Type
-   State
-   Assigned to
-   Link that opens the record
-   Priority \(for task-based record cards\)

\[Omitted image "sidebar-primary-record-card-example.png"\] Alt text: Primary record card.

## Starting a discussion

If you select **Open Discussion**, then the Sidebar panel opens and displays the Sidebar discussions. Like work notes, the discussion tile isn’t available to customers or to users with non-fulfiller roles who don’t have access to the record.

\[Omitted image "sidebar-start-discussion.png"\] Alt text: Start a discussion.

## Posting a message

You can select any message in the Sidebar discussion panel and post it to the activity stream. When you post a message from the Sidebar discussion to the primary record’s activity stream, the most important information is tied directly to the record. You can then access the conversation from the record, add yourself to the discussion, and view the conversation history.

\[Omitted image "sidebar-post-message.png"\] Alt text: Post a message.

If Sidebar messages posted to the activity stream don’t appear, ensure **Sidebar discussion** and **Sidebar posted message** are selected in the activity stream filter.

\[Omitted image "sidebar-same-post-type.png"\] Alt text: Check for Sidebar post types.

## Pinning a discussion tile

To pin a discussion tile to the activity stream, select the pushpin icon. A pinned discussion tile stays at the top of the activity stream.

\[Omitted image "sidebar-pin-example.png"\] Alt text: Pin a discussion tile.

## Editing or deleting a message in Sidebar

You can edit a message in a Sidebar discussion that's already posted to the activity stream. When you do, the activity stream reflects the change.

You can change the attachment on a Sidebar discussion message that's already posted to the activity stream. When you do, the activity stream reflects the change. For example, if you replace the attachment in a Sidebar discussion message that’s already posted to the activity stream, the activity stream displays the new attachment.

You can delete a Sidebar discussion that's already posted to the activity stream. When you do, the message disappears from the activity stream.

## Removing a message from the activity stream

To remove a message from the activity stream, select the **More Actions** menu for the message in the Sidebar discussion, and then select **Remove from activity stream**.

\[Omitted image "sidebar-remove-message.png"\] Alt text: Remove a message.

