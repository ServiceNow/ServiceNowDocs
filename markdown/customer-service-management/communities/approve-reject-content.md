---
title: Approve or reject content
description: Approve or reject content that a user reported as inappropriate or that is associated with a particular community profile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/communities/approve-reject-content.html
release: brazil
product: Communities
classification: communities
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Moderate a community, Configuring communities, Communities, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approve or reject content

Approve or reject content that a user reported as inappropriate or that is associated with a particular community profile.

## Before you begin

Role required: sn\_communities.community\_moderator, sn\_communities.moderation\_admin

**Important:**

Starting with the Brazil release, Communities is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

## About this task

A moderation task is generated when a community user reports inappropriate content or community profiles. By default, the system assigns the task to the community moderator group. You can also configure your system to always require content moderation for a particular user or group.

Each task requires the moderator to approve or reject the reported item. If the moderator rejects content, it is counted as an offense against the community user who contributed the content.

## Procedure

1.  Navigate to **All** &gt; **Community** &gt; **Moderation Tasks** &gt; **Assigned to me**.

2.  Click a moderation task.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Assigned to|Person assigned to the task.|
    |Moderation Notes|Notes entered by the user when reporting the content.|
    |Resolution Notes|Your comment as you moderate the content.|
    |Work Notes|Work notes entered by users working on the task.|
    |Approve Content|Approve content that conforms to community rules. The content state changes to Closed Complete.|
    |Reject Content|Reject content or a profile. The content state changes to Closed Complete and the content is hidden in the community.|

    **Note:** You can review the outcome of existing and past moderation tasks by navigating to **Community** &gt; **Moderation** &gt; **Moderation Outcomes**. Click a task to view the details of the moderation task.


**Parent Topic:**[Moderate a community](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/communities/moderate-communities.md)

