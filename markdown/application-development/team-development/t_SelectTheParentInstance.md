---
title: Select the parent instance
description: Select the parent instance for your Team Development environment to control which instance you can pull changes from and push changes to.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/team-development/t\_SelectTheParentInstance.html
release: brazil
product: Team Development
classification: team-development
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure, Team Development, Application planning, Classic app development, Building applications]
---

# Select the parent instance

Select the parent instance for your Team Development environment to control which instance you can pull changes from and push changes to.

## Before you begin

Role required: none

## About this task

The parent instance is the only instance you can pull changes from and push changes to.

The parent instance must be on the same release family as the local instance. For example, a development instance on the Geneva release family must have a parent instance also on the Geneva release family. If you select a parent from a different release family, the Team Development dashboard displays an error message and helps prevent you from pulling changes and reconciling. If you select a parent from a different patch release, the dashboard displays a warning message but enables you to pull changes and reconcile.

Don't use Team Development with production or test instances:

-   Don't use a test or production instance as the parent instance in Team Development.
-   Don't make any instance the parent of a production instance.
-   Don't assign a parent to a production instance.

When you back out a change on a Team Development instance, it backs out the change all the way back down the chain, including undoing the work on the source instance. This behavior can cause major problems on test and production instances.

## Procedure

1.  Navigate to **All** &gt; **Team Development** &gt; **Team Dashboard**.

2.  In the control panel, select the appropriate link:

    |Option|Description|
    |------|-----------|
    |Use &lt;instance name and URL&gt;|Most recently defined remote instance as the parent instance.|
    |Select a different instance|Dialog box where you can select another remote instance or define a new remote instance.|
    |Register a new instance or List all remote instances|Remote instance form or list, where you can define a new remote instance. These options are available when no remote instances are defined.|

3.  If you defined a new remote instance in step 2, repeat steps 1 and 2 and select the remote instance you defined.

    The system initiates a reconciliation, which compares the local instance to the parent. The reconciliation generates the list of local changes, calculates the number of changes ready to pull from the parent, and validates the instance versions.

4.  If both instances are in the same release family, pull all changes from the parent instance.

    **Note:** The parent instance is saved in the **glide.apps.hub.current** system property.


