---
title: Reconcile changes
description: Reconcile your instance with the parent, review local changes, and pull updates from the parent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/team-development/t\_Reconcile.html
release: australia
product: Team Development
classification: team-development
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Explore, Team Development, Application planning, Building applications]
---

# Reconcile changes

Reconcile your instance with the parent, review local changes, and pull updates from the parent.

## Before you begin

Role required: none.

## About this task

A reconcile occurs automatically whenever you select a parent instance. You might have to manually reconcile after an external disruptive event on the parent instance, such as a clone or failover.

**Note:** This process may take a while to complete depending on the size and age of the instance.

## Procedure

1.  Navigate to **All** &gt; **Team Development** &gt; **Team Dashboard**.

2.  In the control panel, select **Reconcile**.

3.  In the confirmation dialog box, select **OK**.

    The list of local changes that have not been queued or ignored is recreated. If you had previously queued or ignored a local change, that designation is maintained.

4.  On the completion page, select **Show Results**.

    Review the instance comparison record.

    -   The On Remote and not Local related list shows the versions that are ready to pull from the parent.
    -   The On Local and not on Remote related list shows the local versions that are ready to queue or ignore.
5.  Select **Team Dashboard**.

6.  Pull versions from the parent instance and resolve any collisions.

    For more information, see [Pull a version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/t_PullAVersion.md) and [Resolve a collision](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/t_ResolveACollision.md).

7.  Review the local changes list and queue or ignore them as appropriate.

    For more information, see [Queue a local change for a push](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/t_QueueALocalChangeForAPush.md).


