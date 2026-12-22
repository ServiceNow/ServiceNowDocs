---
title: AI Passport version history
description: Each time an AI Passport is reissued, Super Intelligence Control Tower keeps the earlier version as part of the agent's passport history.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-passport-version-history.html
release: australia
topic_type: concept
last_updated: "2026-12-16"
reading_time_minutes: 1
keywords: [AI Passport, passport version history, passport reissuance]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# AI Passport version history

Each time an AI Passport is reissued, Super Intelligence Control Tower keeps the earlier version as part of the agent's passport history.

An AI agent has one current AI Passport at a time. When the passport is reissued, either manually by an AI steward or automatically by the scheduled job, the system creates a new version. It doesn't change the existing one. Earlier versions are never edited, deleted, or reactivated.

## What happens to the earlier version

-   **If the earlier version is Active**

    The passport status changes to Superseded. The new version is Active.

-   **If the earlier version is Expired**

    The passport status is Expired. The new version is Active.


## View the version history

1.  Open the AI Passport page of the agent.
2.  Select **View version history**.

Each version shows:

-   The version number
-   The status
-   The valid from and valid to dates
-   What triggered it \(Manual or Auto\)
-   The user who issued it

\[Omitted image "aict-passport-version-history.png"\] Alt text: Version history page for an agent, showing the current version with its status, issued on and expires on dates, and a Past versions list with each version's status, valid from and valid to dates, trigger reason, and issuer

**Note:**

-   A passport that is Superseded or Expired never returns to Active. To get a usable passport again, reissue it.
-   When the passport API returns the latest passport for an agent, it returns only the current version.

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md)

[Automatic passport reissue](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-auto-renewal.md)

[How to revoke an AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-revoke-an-agent-passport.md)

