---
title: Access control for OT incidents
description: To help separate Operational Technology \(OT\) and Information Technology \(IT\) data, only OT users can view OT incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-incident-management/access-control-ot-incidents.html
release: brazil
product: Operational Technology Incident Management
classification: operational-technology-incident-management
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [OT incident access control, OTIM Roles]
breadcrumb: [Managing OT incidents, Use, Operational Technology Incident Management, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Access control for OT incidents

To help separate Operational Technology \(OT\) and Information Technology \(IT\) data, only OT users can view OT incidents.

## Operational Technology Incident Management roles

This table lists roles and permissions for Operational Technology Incident Management users.

|Role|Permissions|
|----|-----------|
|sn\_ot\_incident\_write|Can create, edit, and read OT incidents.|
|sn\_ot\_incident\_read|Can only read OT incidents.|
|sn\_ot\_incident\_admin|Can create, view, edit, and delete incident records for any equipment model entity.|

For more information about access control rules, see [Access control rules in application administration apps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ACL-access-checks.md).

**Note:** OT incidents extend the incident table, so ACLs on incident, including custom Deny Unless ACLs, also apply to OT incidents. For example, a user with the sn\_ot\_incident\_write role can still be denied write access if a parent-table ACL fails, even when the OT role is granted.

**Parent Topic:**[Managing OT incidents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-incident-management/managing-ot-incidents.md)

