---
title: Exploring CRM Case Management AI Specialist
description: The CRM Case Management AI Specialist is a digital worker that takes on customer service cases from the same queues as your human agents. It triages each case, researches it, and works toward resolution, escalating to a human agent when it can't resolve the case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/exploring-crm-case-management-ai-specialist.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 5
keywords: [CRM Case Management AI Specialist, agentic AI, autonomous worker]
breadcrumb: [CRM Case Management AI Specialist, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring CRM Case Management AI Specialist

The CRM Case Management AI Specialist is a digital worker that takes on customer service cases from the same queues as your human agents. It triages each case, researches it, and works toward resolution, escalating to a human agent when it can't resolve the case.

## CRM Case Management AI Specialist overview

CRM Case Management AI Specialist autonomously resolve routine customer inquiries by verifying the customer, classifying intent, detecting sentiment, and retrieving relevant answers from your knowledge sources. It investigates cases, applies case updates in real-time, and posts resolutions directly to the case. When resolution confidence is low, it reroutes the case to a human agent with the context it gathered. This reduces manual case handling and lets your team focus on complex, high-value interactions.

CRM Case Management AI Specialist operates within the existing case management workflow and integrates with the tools and data your team already uses.

## Why use the CRM Case Management AI specialist

The CRM Case Management AI specialist structures the work as a layered hierarchy, which gives you more control in three ways:

-   Memory isolation. Each agent in the hierarchy is its own mini-orchestrator. You can control which agent handles a given request. For example, you can specify that name changes are handled only by the transactional agent.
-   Process handoff. Giving one AI agent too much information makes it attempt too many tasks and lose context as the context window fills. Handing work between focused agents keeps each one's context small and reduces forgotten details and hallucinations.
-   Grounded, more reliable answers. The specialist filters out low-quality results from hybrid search \(keywords and vectors\), then combines the remaining results into a single answer. This produces more complete and consistent responses than standard AI Search alone.

Because the specialist is configured through task cards, you also get these benefits:

-   No scripting or prompt engineering required. Managers and contact center AI SMEs can configure, audit, and test the specialist in the same UI, provided they have the required role.
-   Composable building blocks. A developer builds and prompts an AI agent or tool once. Others can then reuse it and create variations of it.

CRM Case Management AI Specialist automatically escalate a case and reroute it in the following scenarios:

-   The AI specialist doesn't identify low confidence in the resolution that it identified for customer issue.
-   The number of exchanges between the AI specialist and the customer exceeds the configured limit set in Maximum number of interactions before escalation.
-   The customer rejects the proposed solution and explicitly asks for a human to handle it.
-   On escalation, the case goes to the fallback assignment you configure: a specific assignment group, a specific user, or your normal routing rules once the AI specialist removes itself from the case.

## Capabilities

CRM Case Management AI Specialist include the following capabilities:

-   Investigates cases using knowledge articles and historical data
-   Communicates directly with requesters to gather information and provide updates
-   Resolves cases end-to-end without human intervention
-   Escalates cases to human agents when confidence is low or the issue requires human judgment
-   Works alongside human agents as part of a team

## How it works

After a case is assigned to an AI Specialist for Customer Service Management, it analyzes the case details and searches for relevant knowledge articles and similar resolved cases. Based on this analysis, it determines the best course of action and communicates with the requester to resolve the issue. If the AI Specialist can't resolve the case with sufficient confidence, it escalates the case to a human agent with a summary of its findings. The following steps describe how an AI Specialist for Customer Service Management processes a customer service case:

1.  Customer submits a case: A customer submits a case through the customer portal, email, or another supported channel. A case can be one of the following types:
    -   Informational: Questions about products, orders, accounts, entitlements, or other service topics.

    -   Transactional: Requests to make a change, such as updating an address or account information.
2.  Case assigned to the AI Specialist: The case is routed to the AI specialist from the shared queue when trigger conditions are met, such as:

    -   Advanced Work Assignment \(AWA\) rules
    -   Business rules
    Routing is based on the AI specialist's skills, assignment groups, and capacity. A trigger flow then starts the AI specialist's work on the assigned case.

3.  Fetch case details: The AI specialist retrieves the case information to understand the context of the inquiry. This includes the customer, contact, and account records, the content of any attached files, and related prior cases.
4.  Classify and assess the case: The AI specialist detects intent, sentiment, and language from the case fields you select, and predicts empty fields such as category and subcategory. If duplicate detection finds a matching case, the AI specialist closes the duplicate and links it to the original.
5.  Query knowledge sources: The AI specialist searches the knowledge sources in the selected search profile for guidance that applies to the case, repeating up to three times for thorough results. Articles written for customers are prioritized over those written for internal use.
6.  Generate a resolution: The AI specialist posts a resolution with supporting reference links to the case by using the response template mapped to that resolution state. The response is visible to the customer in the portal and in the case activity stream and is also written to work notes when **Post work notes** is turned on.
7.  Evaluate confidence and update case state: The AI specialist routes the case based on its execution mode and confidence in the resolution:
    -   Autopilot mode: When the AI specialist resolves the case, it sends the resolution steps and marks the case resolved. The case state updates automatically through the worker state mapping.
    -   Copilot mode: The AI specialist proposes the solution in the notes and waits for a person to accept it before the case moves forward.
    -   Low confidence: The case is reassigned to the fallback assignment group or agent for review, with the AI specialist findings attached.
8.  Resolution acceptance or rejection by the customer: The customer receives the resolution and can respond from the portal or by replying to the case.
    -   If the customer accepts the resolution, the case is closed.
    -   If the customer rejects the resolution, the case is escalated for human follow-up.
    -   If the customer asks a follow-up question, the AI specialist continues the conversation until it resolves the case or reaches the configured interaction limit.

## Layered agent hierarchy

The agents work in this order:

1.  The [CRM Case AI Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/csm-crm-case-ai-agent.md) is the root orchestrator. It runs initialization and coordinates every agent below.
2.  The [CRM Specialist Resolver AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/csm-crm-specialist-resolver-ai-agent.md) routes the task to domain specialists.
3.  The [CRM Transactional Agent AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/csm-crm-transactional-agent-ai-agent.md) makes field updates on the case, contact, or account.
4.  The [CRM Explore Agent AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/csm-crm-explore-agent-ai-agent.md) runs knowledge base and catalog research and builds the solution.
5.  The [CRM Critique Agent AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/csm-crm-critique-agent-ai-agent.md) verifies the solution and scores confidence from 1 to 5.
6.  The [CRM Remediation Agent AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/csm-crm-remediation-agent-ai-agent.md) executes the validated fix.

