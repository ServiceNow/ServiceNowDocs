---
title: Raising and tracking a demand with an AI assistant
description: Follow one demand from idea to Draft record in a single chat with an AI assistant. See what you ask, how the assistant responds, and what happens in your instance at each stage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/portfolio-planning/raising-tracking-demand-ai-assistant-ppw.html
release: australia
product: Portfolio Planning
classification: portfolio-planning
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 5
keywords: [create demand, AI assistant, MCP, similar demands]
breadcrumb: [Conversational demand management using MCP for Strategic Portfolio Management, Manage demands, Use, Next Experience for Demand Management in Portfolio Planning, Portfolio Planning, Strategic Portfolio Management]
---

# Raising and tracking a demand with an AI assistant

Follow one demand from idea to Draft record in a single chat with an AI assistant. See what you ask, how the assistant responds, and what happens in your instance at each stage.

**Note:**

The conversations in this topic are examples. The wording of the assistant's replies varies by AI client, and the demand numbers and names are sample data.

## Before you start

You need a minimum role of it\_demand\_user.

Your AI assistant must be connected to the MCP for Strategic Portfolio Management server. See [Access Strategic Portfolio Management data using MCP tools](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/access-spm-data-using-mcp-tools.md). This example uses Claude.

## The scenario

There is a demand user in an IT organization. For the past few weeks, they have been working with their stakeholders on an idea: when a P1 or P2 incident is raised, the teams it affects should get an automatic email right away. The details are in a Word document. Now they want the idea in the system so that it can be assessed and prioritized, without copying the document into the demand form field by field.

## Describe the idea

The user opens Claude, attaches the Word document, and asks in plain words:

-   **User**

    `Create a demand from the attached document.`


They don't have to name any fields. The assistant reads the document to understand the request. The document itself isn't attached to the demand, so the user keeps it handy to add later.

## Review the preview

The assistant pulls the details out of the document, maps them to demand fields, and shows the user a summary before it saves anything. The following is an example transcript.

Here is what I will create:

-   Title: Automatic email alerts for P1 and P2 incidents
-   Description: Email the teams affected by a P1 or P2 incident as soon as it's raised.
-   Business case: Affected teams learn about major incidents sooner and respond faster.
-   In scope: P1 and P2 incidents, and email notifications to affected teams.

The demand has no priority or dates yet. Do you want to add them, or should I save it as it is?

Only the title is required, and it can be up to 100 characters long. Besides the description, business case, and in-scope details, the assistant can also fill in the type, category, priority, portfolio, department, demand manager, assignment group, start and end dates, primary goal, out-of-scope details, and assumptions.

## Check for duplicates

Before it creates anything, the user can ask the assistant to check whether someone has already asked for the same thing.

The AI assistant finds a similar demand: DMND0001234, "Send alerts for P1 and P2 incidents," in the Draft state. The user can decide whether they want to create a demand anyway, or use the details from the existing one.

The user provides the following input: `Create a new one. Mine is about emailing the affected teams, not general alerts.`

Behind the scenes, the assistant uses the Get Similar Demands tool. It returns only demands that the user has access to, and it shows each match's number, title, state, and a link, but no similarity score. If nothing similar exists, the assistant lets the user know the same.

## Save the demand

The user is happy with the summary and decides to add the priority later. They provide the input: `Save it as it is.`

The AI assistant creates the demand and replies with the following: Done. I created DMND0005678, "Automatic email alerts for P1 and P2 incidents," in the Draft state. Here's the link to the demand.

The demand is now a Draft record in the instance. Because it's created directly rather than through the Service Catalog request form, that form's notifications and routing don't run, but demand business rules still apply.

## Fill in the gaps

The next day, after a quick sync with the stakeholders, the user comes back to the same chat:

-   **User**

    `Set the priority of DMND0005678 to 2 and the start date to 1 March 2027.`

-   **AI assistant**

    Here is what I will update on DMND0005678: Priority from empty to 2, and Start date from empty to 2027-03-01. Save it?

-   **User**

    `Yes.`

-   **AI assistant**

    Saved. Priority changed from empty to 2, and Start date changed from empty to 2027-03-01.


The assistant previews every change and shows the old and new values after it saves. It can't change the state of a demand, and it can't update a demand that's in the Rejected or Completed state.

## Check in later

A week later, the user wants to know where things stand:

-   **User**

    `Show my demands.`

-   **AI assistant**

    You have two demands, newest first: DMND0005678, "Automatic email alerts for P1 and P2 incidents," in the Draft state, and DMND0004321, "Self-service password reset," in the Submitted state.

-   **User**

    `Any new comments on DMND0005678?`

-   **AI assistant**

    Yes, one comment from demand manager: "Can you add the expected email volume per incident?"


The user can find demands by number, text in the title or description, or by field values such as the state, priority, department, portfolio, or demand manager. But they can't find them by date. For the discussion on a demand, the assistant returns comments by default. The user can ask for work notes instead, or only for entries since a specific date. If they don't have access to work notes, they see only comments.

## What happens next

To attach any original documents and move the demand forward, the user opens DMND0005678 in Next Experience for Demand Management. See [Update the demand details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/portfolio-planning/update-the-demand-details-ppw.md).

**Related topics**  


[Demand management with an AI assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/portfolio-planning/conversational-demand-creation-mcp-ppw.md)

[Create a demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/portfolio-planning/create-a-demand-ppw.md)

