---
title: Enable a code review
description: Require a code review of all changes pushed to an instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/team-development/t\_EnableCodeReview.html
release: brazil
product: Team Development
classification: team-development
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure, Team Development, Application planning, Classic app development, Building applications]
---

# Enable a code review

Require a code review of all changes pushed to an instance.

## Before you begin

Role required: none

## Procedure

1.  Navigate to **All** &gt; **Team Development** &gt; **Properties**.

2.  Select the **Yes** check box for **If this property is set to Yes, code review is required before pushing to this instance** \(com.snc.teamdev.requires\_codereview\).

3.  Select **Save**.

    Setting this property adds the Code Review Requests module to the application menu and requires all changes pushed to this instance to remain in the **Awaiting Code Review** stage until someone in the Team Development Code Reviewers group approves them.


