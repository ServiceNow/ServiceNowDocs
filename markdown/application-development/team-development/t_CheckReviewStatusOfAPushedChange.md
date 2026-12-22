---
title: Check the review status of a pushed change
description: If the parent instance requires pushed changes to undergo code review, changes are placed in the Awaiting Code Review stage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/team-development/t\_CheckReviewStatusOfAPushedChange.html
release: australia
product: Team Development
classification: team-development
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Explore, Team Development, Application planning, Building applications]
---

# Check the review status of a pushed change

If the parent instance requires pushed changes to undergo code review, changes are placed in the **Awaiting Code Review** stage.

## Before you begin

Role required: none.

## About this task

If you configure the parent instance to send [Code review notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/c_CodeReviewNotifications.md), the submitting developer receives a notification when the pushed changes are approved or rejected. You can also manually check the status of pushed changes from the Pushes and Pulls module on the submitting instance.

## Procedure

1.  Log in to the instance that submitted code for review.

2.  Navigate to **Team Development** &gt; **Pushes and Pulls**.

3.  Filter for the push you are looking for.

    -   Pushes in the **Complete** stage are approved and applied to the parent instance.
    -   Pushes in the **Collided** stage are rejected because of a collision.
    -   Pushes in the **Awaiting Code Review** stage are awaiting review.
    -   Pushes in the **Code Changes Rejected** stage are rejected by a reviewer.
    -   Pushes in the **Code Review Request Canceled** stage are canceled by the submitting developer.
4.  Select the Reviews related list.

    -   Who submitted a review decision.
    -   What the decision was: either approved or rejected.
    -   What comments if any the reviewer provided.
    \[Omitted image "CodeReviewStatus.png"\] Alt text: Code review status


