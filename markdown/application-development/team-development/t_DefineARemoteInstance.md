---
title: Define a remote instance
description: Remote instances enable Team Development operations such as comparing changes and selecting a parent instance. For each instance in the hierarchy, define the instances that this instance needs to push and pull with.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/team-development/t\_DefineARemoteInstance.html
release: brazil
product: Team Development
classification: team-development
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure, Team Development, Application planning, Classic app development, Building applications]
---

# Define a remote instance

Remote instances enable Team Development operations such as comparing changes and selecting a parent instance. For each instance in the hierarchy, define the instances that this instance needs to push and pull with.

## Before you begin

Role required: none

## About this task

This is an example to set up remote instances for an instance named Sub-Dev 1.

## Procedure

1.  If IP address access control is enabled, log in to the remote instance and add Sub-Dev 1 as an exception.

2.  On Sub-Dev 1, navigate to **Team Development** &gt; **Remote Instances**.

3.  Select **New**.

4.  Define the remote instance, such as Dev-Parent, by completing the form.

5.  Select **Submit**.

6.  Repeat this process for each instance in the hierarchy that this instance needs to push and pull with \(for example, Sub-Dev 2 and Sub-Dev 3\).

    |Field|Description|
    |-----|-----------|
    |Name|Unique name describing the instance.|
    |Type|Development, test, or UAT instance.|
    |Active|Whether the local instance communicates with the remote instance as a member of Team Development. Operations such as comparing changes between instances or selecting a parent instance are only available for active remote instances.|
    |URL|URL of the remote instance using the appropriate transfer protocol. Each remote instance record must have a unique URL. Creating duplicate records with the same URL can cause errors.|
    |Username|User on the remote instance who authorizes Team Development operations on the instance. This user account must have an appropriate role on the remote instance.|
    |Password|Password of the authorizing user.|
    |Short description|Other relevant information about the remote instance.|

7.  Select **Submit**.


