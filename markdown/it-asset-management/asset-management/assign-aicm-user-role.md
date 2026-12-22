---
title: Assign the AI Cost Management user role
description: Assign the AICM user role to people who need to view AI spend for themselves and everyone who reports to them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/assign-aicm-user-role.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [AICM user role, team spend]
breadcrumb: [Configure, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Assign the AI Cost Management user role

Assign the AICM user role to people who need to view AI spend for themselves and everyone who reports to them.

## Before you begin

The **Manager** field must be set on the user record of each person on the team, so that AI Cost Management can determine who reports to whom.

Role required: user\_admin or admin

## About this task

**Note:** If the platform hasn't placed a person in the manager hierarchy yet, for example because the person is part of a circular reporting chain, that person sees only their own spend.

## Procedure

1.  Assign the sn\_itam\_aicm.user role to each person who needs to view AI spend for their team.

    Use the standard process for assigning roles to users.

2.  Impersonate a person who has the role to confirm that they see AI spend for their team.


## Result

People with the role can open AI Cost Management and view AI spend for themselves and everyone who reports to them.

## What to do next

Share [View your team's AI spend](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/view-team-ai-spend.md) with the people you assigned the role to.

