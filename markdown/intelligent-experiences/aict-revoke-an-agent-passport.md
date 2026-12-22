---
title: How to revoke an AI Passport
description: Revoke an active AI Passport so that verifying systems deny the agent until a new version is issued.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-revoke-an-agent-passport.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [AI Passport, AI Control Tower, revoke a passport, passport revocation]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# How to revoke an AI Passport

Revoke an active AI Passport so that verifying systems deny the agent until a new version is issued.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

The passport must be Active.

## About this task

An AI Passport can be revoked:

-   Manually from the AI Passport screens.
-   Revoked when the agent is deactivated. See [Deactivate a managed AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-contain-managed-asset.md).

**Note:** Revoking a passport doesn't stop the agent on its platform. The system should check for the passport revocation and decide to stop the agent from acting.

## Procedure

1.  On the Super Intelligence Control Tower, select **Inventory**, and open the agent.

2.  On the **Overview** tab, in **Key details**, select **View** next to **AI Passport**.

3.  Select **Revoke passport** in the header of the AI Passport page.

    \[Omitted image "aict-passport-active.png"\] Alt text: AI Passport page for an active passport, with the View version history and Revoke passport buttons in the header

4.  In the **Revoke this passport?** dialog, enter why you're revoking the passport.

    The reason is required and must be at least 10 characters.

    \[Omitted image "aict-passport-revoke-dialog.png"\] Alt text: Revoke this passport dialog with a reason field, and Cancel and Revoke passport buttons

5.  Select **Revoke passport**.


## Result

The passport status changes to Revoked. The page shows a red banner with the date, time, and reason for the revocation, and verifying systems deny the agent. The banner has a **Review and issue** button.

A revoked passport isn't restored automatically. To restore the agent's access, issue a new version of the passport. See [How to issue a passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-issue-an-agent-passport.md).

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

