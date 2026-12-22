---
title: Access rights for developers
description: To use Team Development, application developers must have a set of credentials for each instance in the Team Development hierarchy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/team-development/r\_GrantingAccessRightsToDevelopers.html
release: australia
product: Team Development
classification: team-development
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure, Team Development, Application planning, Building applications]
---

# Access rights for developers

To use Team Development, application developers must have a set of credentials for each instance in the Team Development hierarchy.

An instance's placement in the Team Development hierarchy determines the credentials it requires. For more information, see [Set up an instance hierarchy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/t_SetUpAnInstanceHierarchy.md).

<table id="table_vnz_5jb_bq"><thead><tr><th>

Desired access

</th><th>

Credential requirements

</th></tr></thead><tbody><tr><td>

Access to the Team Development application

</td><td>

A user with the admin role on the instance you're accessing

</td></tr><tr><td>

Right to [register a remote instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/t_DefineARemoteInstance.md)

</td><td>

One of the following:-   A user with the admin role on the instance you're registering
-   A user with the teamdev\_user role on the instance you're registering

</td></tr><tr><td>

Right to push changes to the parent instance from a development instance

</td><td>

One of the following:-   A user with the admin role on the parent instance
-   A user with the teamdev\_user role on the parent instance

</td></tr><tr><td>

Right to compare to a registered remote instance

</td><td>

One of the following:-   A user with the admin role on the registered development instance
-   A user with the teamdev\_user role on the registered development instance

</td></tr><tr><td>

Access to the [Code Review Requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/team-development/t_EnableCodeReview.md) module

</td><td>

One of the following:-   A user with the admin role on the parent instance
-   A user with the teamdev\_code\_reviewer role on the parent instance

</td></tr></tbody>
</table>**Note:** The teamdev\_user role does not grant access to the Team Development application and is not intended for developers to work on local development instances. It is intended to grant developers non-admin access to remote instances such as the parent instance or a peer development instance.

