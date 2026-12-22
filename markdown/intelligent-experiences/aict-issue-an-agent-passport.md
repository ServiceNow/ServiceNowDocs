---
title: How to issue a passport
description: Issue an AI Passport for an agentic AI asset in Super Intelligence Control Tower so other systems can verify the agent's identity and capabilities before they trust it to act.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-issue-an-agent-passport.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [AI Passport, AI Control Tower, issue a passport, issue new version, passport signature]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# How to issue a passport

Issue an AI Passport for an agentic AI asset in Super Intelligence Control Tower so other systems can verify the agent's identity and capabilities before they trust it to act.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

The AI agent must already exist in Control Tower and meet all of the eligibility conditions before you can issue its passport. For the conditions, see [Which agents can have a passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md).

If the agent doesn't meet these conditions, no draft is created and the issue action isn't available. The draft pre-populates the passport fields from the agent's existing record in Control Tower.

## Procedure

1.  On the Super Intelligence Control Tower, select **Inventory**, and open the agent.

2.  On the **Overview** tab, in **Key details**, select **View** next to **AI Passport**.

    Or, on the AI asset page, select **Actions**, then select **Issue passport**.

    The AI Passport page opens.

3.  Review the values on the passport page.

    The page shows the key details, agent identity, agent ownership, the models, tools, and prompts that the agent uses, and its use and purpose.

    To make any change, edit the agent's record in Control Tower. The AI Passport draft updates to match.

    \[Omitted image "aict-passport-review-and-issue.png"\] Alt text: Review and issue AI Passport page for a draft passport, showing the Issue passport button, key details, agent identity, agent ownership, and the models, tools, and prompts

4.  Select **Issue passport**.

    Control Tower stamps the issuance details \(issuing user, issued time, and issuer\), and publishes the passport. Its status changes to Active.

    **Important:** The passport is valid for 30 days from the time it's issued.


## Result

The passport is issued with the status Active. It can be retrieved through the passport API while it's Active.

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

