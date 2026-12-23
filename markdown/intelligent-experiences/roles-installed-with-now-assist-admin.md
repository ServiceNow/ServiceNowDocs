---
title: AI Admin Hub roles
description: Certain roles are required to use AI Admin Hub functionality.This user can create and update the AI Admin Hub experience by editing and configuring skills.Can access AI Admin Hub to view skills and their configurations, but can't make modifications.Users who have access to the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/intelligent-experiences/roles-installed-with-now-assist-admin.html
release: zurich
topic_type: reference
last_updated: "2025-07-31"
reading_time_minutes: 1
keywords: [Now Assist Admin, roles, Generative AI, Gen AI, Now Assist Admin, edit, configure, skills, roles, groups, special considerations, ace\_user, sn\_nowassist\_admin.nsa\_admin, Now Assist, panel, user, access, roles, groups, special, considerations, Generative AI, Gen AI, sn\_nowassist\_admin.user, Now Assist, panel, user, access, roles, groups, special, considerations, Generative AI, Gen AI]
breadcrumb: [AI Admin Hub reference, AI Admin Hub, Enable AI experiences]
---

# AI Admin Hub roles

Certain roles are required to use AI Admin Hub functionality.

**Parent Topic:**[AI Admin Hub reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/now-assist-reference-landing.md)

## AI Admin Hub \[sn\_nowassist\_admin.nsa\_admin\]

This user can create and update the AI Admin Hub experience by editing and configuring skills.

### Contains Roles

List of roles contained within the role.

ACE User \[ace\_user\].

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

Avoid granting an admin role when more specialized roles are available.

## AI Admin Hub console user \[sn\_nowassist\_admin.user\]

Can access AI Admin Hub to view skills and their configurations, but can't make modifications.

### Contains Roles

List of roles contained within the role.

-   agent\_role\_config\_viewer
-   pa\_viewer
-   sn\_ace.ace\_user

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

This role may be contained within other roles. Check the Contained Roles \[sys\_user\_role\_contains\] table to confirm.

## ServiceNow Otto panel user \[now\_assist\_panel\_user\]

Users who have access to the ServiceNow Otto panel.

### Contains Roles

List of roles contained within the role.

None.

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

Removing the now\_assist\_panel\_user role from a user record doesn't always remove access to the ServiceNow Otto panel. If the user has another role that contains the now\_assist\_panel\_user role, they will still have access to the panel. See [KB0965712](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0965712) for more information about role management.

