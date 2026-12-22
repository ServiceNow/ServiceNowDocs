---
title: AI agents and skills
description: Now Assist Virtual Agent Web App ships with five AI agents. Employees find people, act on approvals, track requests, and create announcements in one conversation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/agents-nava-wa.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [AI agents, Now Assist Virtual Agent Web App, User Details Finder, Tasks and Approvals Agent, Request List Agent, Create Announcement Content, Smart Priority Score]
breadcrumb: [Now Assist Virtual Agent Web App, Employee Service Management]
---

# AI agents and skills

Now Assist Virtual Agent Web App ships with five AI agents. Employees find people, act on approvals, track requests, and create announcements in one conversation.

The agents work only with records the logged-in user has permission to see. Results appear as interactive widgets in the chat.

## User Details Finder

Finds user profiles and org relationships. These include managers, reportees, and teams.

Employees can ask for a title, location, contact details, skills, or a short bio. They can also filter by department, location, or org.

Example queries:

-   Who is Ada Lovelace?
-   What's John K's title and location?
-   Contact details for Mary Chen

## Tasks and Approvals Agent

Shows the to-dos and pending approvals assigned to the logged-in user. Employees can approve or reject an approval in the chat. A rejection requires a reason.

Employees can filter by priority, status, or task type. For example, overdue tasks or high-priority approvals.

The agent serves requesters only. It doesn't create tasks or approvals. It doesn't cover fulfiller work queues, such as incidents, cases, or catalog tasks.

Example queries:

-   Show my pending approvals
-   List my overdue tasks
-   What tasks do I have due today?

## Request List Agent

Tracks the tickets, requests, and incidents that the logged-in user created. Employees can refer to a ticket by number, request ID, or description.

Employees can do the following:

-   View open and closed requests.
-   Check the status and details of a ticket.
-   Add a comment or an attachment.
-   Run available follow-up actions.

The agent covers IT, HR, Facilities, Finance, Procurement, and Travel requests. It doesn't create new requests.

Example queries:

-   What happened to my travel booking request?
-   Status of my hardware replacement
-   List my open incidents

## Create Announcement Content

Drafts an announcement for a knowledge article, a catalog item, or another URL. The agent writes a headline and a subheadline, then creates a publish plan.

For knowledge articles and catalog items, the agent retrieves the content. For other URLs, the employee describes the content.

Employees can add an audience, a start date, and an end date. A preview card in the chat lets them keep editing or publish.

Example queries:

-   Announce this KB article
-   Feature this catalog item

## Smart Priority Score Generator

Gives each to-do a score from 0 to 100. The score sets the default sort order, so the most urgent items appear first.

The score adds three parts:

-   Business impact, up to 40 points: Priority, urgency, impact, escalation, and approval status.
-   Temporal urgency, up to 35 points: Time to or past the due date.
-   Semantic analysis, up to 25 points: The description, comments, and work notes.

Security threats and data crises score at least 85. Scores update when a record is created or updated.

The same skill writes a summary for each card. The summary covers who requested the item, what they need, and why it matters, in under 80 words.

The skill runs up to 3,000 times a day by default. Admins change this limit with the `smartpriority_daily_assist_consumption_limit` system property.

**Related topics**  


[Activate agentic solutions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/act-agent-nava-wa.md)

