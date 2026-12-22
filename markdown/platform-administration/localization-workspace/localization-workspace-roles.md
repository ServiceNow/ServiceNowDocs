---
title: Language Governance Center Roles
description: Language Governance Center is installed with these roles.Upload, review, and manage glossaries in the Language Asset Management area of Language Governance Center.Assign this role to users who require access to Language Governance Center. From version 4.1.0, this role can access and view Language Governance Center, but can't perform actions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-workspace/localization-workspace-roles.html
release: brazil
product: Localization Workspace
classification: localization-workspace
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Language Governance Center reference, Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Language Governance Center Roles

Language Governance Center is installed with these roles.

## Localization Framework roles used in Language Governance Center

Many roles used in Language Governance Center are inherited from Localization Framework. For detailed information about the following, see [Localization Framework Roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/roles-localization-framework.md).

|User|Name|
|----|----|
|Localization administrator|localization\_admin|
|Localization editor|localization\_editor|
|Localization fulfiller|localization\_fulfiller|
|Localization manager|localization\_manager|
|Localization requester|localization\_requestor|

**Parent Topic:**[Language Governance Center reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/localization-workspace-reference.md)

## Terminology Manager \(sn\_lw.terminology\_manager\)

Upload, review, and manage glossaries in the Language Asset Management area of Language Governance Center.

### Contains Roles

List of roles contained within the role.

-   import\_transformer
-   content\_admin
-   import\_set\_loader
-   From version 4.1.0: sn\_lw.user

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

The sn\_lw.terminology\_manager role is available from version 3.1.0 of Language Governance Center. With version 3.1.0, the following roles that had previously been contained in sn\_lw.user are transferred to sn\_lw.terminology\_manager: import\_transformer, content\_admin, import\_set\_loader.

From version 4.1.0, this role contains the sn\_lw.user role. Before version 4.1.0, be sure to assign both sn\_lw.user and sn\_lw.terminology\_manager to users working in Language Asset Management.

## Localization Workspace user \(sn\_lw.user\)

Assign this role to users who require access to Language Governance Center. From version 4.1.0, this role can access and view Language Governance Center, but can't perform actions.

### Contains Roles

List of roles contained within the role, before version 3.1.0.

-   import\_transformer
-   content\_admin \(from version 3.0.0\)
-   import\_set\_loader
-   canvas\_user \(from version 2.0.0\)

From version 3.1.0, the roles contained within this role:

canvas\_user

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

**Note:** From version 3.1.0, the following contained roles are transferred from sn\_lw.user to sn\_lw.terminology\_manager: import\_transformer, content\_admin, import\_set\_loader.

The sn\_cd.content\_admin role is required to see Content Publishing items from Language Governance Center. The sn\_cd.content\_admin role is different from the content\_admin role. For more information about sn\_cd.content\_admin, see [Types of Localizable content in Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-localizable-content.md).

