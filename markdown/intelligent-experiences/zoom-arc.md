---
title: Zoom in Arc
description: Connect ServiceNow Arc to your Zoom account, so that you can ask Arc about your meetings, recordings, and notes, and have it manage meetings, documents, files, and workflows for you.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/zoom-arc.html
release: australia
topic_type: concept
last_updated: "2026-12-16"
reading_time_minutes: 3
keywords: [Zoom, Zoom MCP, meeting summaries, recordings, transcripts, Ask Zoom]
breadcrumb: [Extend ServiceNow Arc, Use, ServiceNow Arc, Enable AI experiences]
---

# Zoom in Arc

Connect ServiceNow Arc to your Zoom account, so that you can ask Arc about your meetings, recordings, and notes, and have it manage meetings, documents, files, and workflows for you.

Arc connects to your Zoom account through Zoom's MCP server. Once it's connected, you ask Arc in plain language. Arc uses your Zoom permissions, and sees only what your Zoom account can see.

## What you need

-   Arc, installed and signed in with your organization's ServiceNow account.
-   A licensed Zoom user, on a Zoom Workplace Pro plan or higher.
-   To find meetings, Meeting summary or Smart Recording turned on in your Zoom settings.
-   To use recordings and transcripts, Cloud recording and Audio transcript turned on.
-   To use Ask Zoom, a ZoomMate license.

## What you can do

|Feature|What it does|Example request|Requires|
|-------|------------|---------------|--------|
|Find meetings|Searches your past and upcoming meetings.|`What Zoom meetings did I have this week?`|Meeting summary or Smart Recording|
|Meeting summaries|Shows a meeting's summary and action items.|`What were the action items from yesterday's meeting?`|Meeting summary|
|My Notes|Shows the notes you took in a meeting.|`Show my notes from my last meeting.`|My Notes in Zoom|
|Recordings|Lists your cloud recordings.|`List my recordings from the last 30 days.`|Cloud recording|
|Transcripts|Gets and summarizes a recording's transcript.|`Summarize the transcript of my last recording.`|Cloud recording and Audio transcript|
|Ask Zoom|Answers a question across your Zoom data.|`Ask Zoom what was decided in my meetings this week.`|A ZoomMate license|
|Manage meetings|Creates, reschedules, or deletes meetings.|`Create a 30 minute meeting called Project sync tomorrow at 10 AM.`|Nothing extra|
|Meeting controls|Controls a meeting you're hosting, such as starting a recording.|`Start recording in my current meeting.`|You're the host of a live meeting|
|Zoom Docs|Creates and reads documents, and manages who they're shared with.|`Create a Zoom Doc with a summary of my last meeting.`|Zoom Docs|
|Hub files|Saves and reads files in Zoom Hub.|`Save my last meeting summary to Zoom Hub.`|Zoom Hub|
|Workflows|Lists and creates workflows.|`List my Zoom workflows.`|Zoom Workflows|

For the tools behind each feature, see the [Zoom MCP server documentation](https://developers.zoom.us/docs/mcp/zoom/).

## How your sign in is stored

Arc stores your Zoom sign in in your device's secure system keychain, never in plain text. Disconnecting Zoom in Arc deletes it.

## Work with Zoom in Arc

-   [Add the Zoom app to Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-zoom-app-arc.md)
-   [Connect Arc to Zoom with your own Zoom app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/connect-zoom-app-arc.md)
-   [Remove the Zoom app from Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/remove-zoom-app-arc.md)
-   For help with signing in, missing meetings, recordings, or transcripts, and your own Zoom app, see [Troubleshoot Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/troubleshoot-arc.md).

-   **[Add the Zoom app to Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-zoom-app-arc.md)**  
Connect your Zoom account to ServiceNow Arc, so that you can ask about your meetings and recordings and have Arc manage meetings for you.
-   **[Connect Arc to Zoom with your own Zoom app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/connect-zoom-app-arc.md)**  
If Zoom isn't listed in ServiceNow Arc, add it yourself with a Zoom OAuth app that you create.
-   **[Remove the Zoom app from Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/remove-zoom-app-arc.md)**  
Disconnect Zoom in ServiceNow Arc, and remove the app from your Zoom account, so that Arc can no longer access your Zoom data.

**Parent Topic:**[Extend ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/extending-cowork.md)

