---
title: Manage domain intelligence for AI agents
description: When you install ServiceNow Otto for Care Team Operations, a knowledge base article is added that lets agents in the Request care team assistance agentic workflow create different Care Team Operations cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-manage-domain-intelligence.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage domain intelligence for AI agents

When you install ServiceNow Otto for Care Team Operations, a knowledge base article is added that lets agents in the Request care team assistance agentic workflow create different Care Team Operations cases.

Each Care Team Operations application has its own knowledge base article explaining case requirements, like required fields.

You can edit these articles to match your custom intake process when you require specific fields added or removed from the intake questions.

These articles can be found within the knowledge base for each Care Team Operations application:

|Application|Knowledge base article|
|-----------|----------------------|
|Care Team Operations for Biomed|CTO Biomed Case Definition and Submission Guidelines|
|Care Team Operations for Environmental Services|CTO EVS Case Definition and Submission Guidelines|
|Care Team Operations for Facilities|CTO Facilities Case Definition and Submission Guidelines|
|Care Team Operations for Healthcare IT|CTO HCIT Case Definition and Submission Guidelines|

**Note:** These articles have user criteria associated with them to help prevent care team members from accessing and editing these articles. Only users with the admin role for each scoped app can access and change those articles.

## Example: Expand case intake for Care Team Operations for Biomed

The following example shows how editing a knowledge base article changes what the Care team operations case intake AI agent asks for during conversational intake.

-   **To make a field required**

    Open the CTO Biomed Case Definition and Submission Guidelines article and in the description, add the field as a requirement during case intake. For example, if you add Asset tag as a required field, users will be prompted to provide the asset tag during AI agent case intake.


