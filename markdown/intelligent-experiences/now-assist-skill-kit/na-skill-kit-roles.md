---
title: AI Skill Kit roles
description: Assign the required roles to use AI Skill Kit functionality.Assign this role to users who create, update, and publish skills in AI Skill Kit. This role is required to use AI Skill Kit.Assign this role to users who in AI Skill Kit.Assign this role to users who in AI Skill Kit.Assign this role to users who manage the large language models \(LLMs\) available to skills in AI Skill Kit, including your own LLMs.Assign this role to users who in AI Skill Kit.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.html
release: brazil
product: Now Assist Skill Kit
classification: now-assist-skill-kit
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 8
breadcrumb: [AI Skill Kit reference, AI Skill Kit, Generative AI skills, Enable AI Experiences]
---

# AI Skill Kit roles

Assign the required roles to use AI Skill Kit functionality.

## Role types in AI Skill Kit

Three separate role concepts apply when you build and deploy a custom skill. Understanding the difference helps you plan access before you start and troubleshoot permission errors after you deploy.

-   **Roles required to use the AI Skill Kit**

    Users need specific roles to perform activities in AI Skill Kit, such as installing the application, building a skill, or activating a published skill. These roles are assigned to the people on your team who build and manage skills. For the roles required for each activity, see [Roles required for common tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md).

-   **Roles required to trigger skills**

    Roles that a user must have to trigger a published skill on your instance. These roles are configured within the skill configuration as part of its access control list \(ACL\). The ACLs are separate from the roles required to build the skill. To learn more, see [Configure security controls for a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/nask-access-control.md).

-   **Roles that a skill runs under**

    The roles that a skill operates with while it runs, which control what data and actions the skill can access on behalf of the triggering user. These are configured on the skill as role restrictions. Role restrictions are also separate from the roles required to build the skill. To learn more, see [Configure security controls for a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/nask-access-control.md).


**Note:** The ACL and role restriction concepts apply to the runtime users of the skill, not to the people building the skill. If you're planning access for your build team, you only need the roles described in [Roles required for common tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md).

## Roles installed with AI Skill Kit

Installing AI Skill Kit adds the following roles.

|Role|Description|
|----|-----------|
|[sn\_skill\_builder.admin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md)|Administrator role for AI Skill Kit. Intended for building, editing, and publishing skills.|
|[sn\_skill\_builder.auto\_chat\_admin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md)||
|[sn\_skill\_builder.developer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md)|Developer role for AI Skill Kit.|
|[sn\_skill\_builder.sb\_model\_admin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md)|Manages the large language models \(LLMs\) available to skills, including your own LLMs.|
|[sn\_skill\_builder.viewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-roles.md)|Viewer role for AI Skill Kit.|

Each of these roles contains other roles. When you assign one of these roles to a user, the user also gets its contained roles. When you remove the role, the contained roles are also removed. For the roles that each role contains, see the role topic.

Assigning any of these roles also adds the user to the Conditional Script Writer group.

The platform admin role is also required at two points: to install AI Skill Kit and to activate a published skill in AI Admin Hub.

## Roles required for common tasks in AI Skill Kit

Most work in AI Skill Kit requires the sn\_skill\_builder.admin role, including creating, cloning, editing, configuring, testing, evaluating, and publishing skills, and calling skills from scripts.

Two activities require the platform admin role instead: installing AI Skill Kit and activating a published skill in AI Admin Hub.

Triggering an activated skill from the UI requires whatever roles are configured in the skill ACL. To learn more, see [Configure security controls for a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/nask-access-control.md).

**Parent Topic:**[AI Skill Kit reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/na-skill-kit-reference.md)

## Skill kit admin \(sn\_skill\_builder.admin\)

Assign this role to users who create, update, and publish skills in AI Skill Kit. This role is required to use AI Skill Kit.

### Contains roles

List of roles contained within the role.

-   ais\_admin
-   agent\_role\_config\_admin
-   one\_extend\_admin
-   sn\_data\_kit.admin
-   ui\_action\_admin
-   sn\_prompt\_assist.prompt\_developer
-   canvas\_user
-   sn\_diagram\_builder.db\_read
-   sn\_nowassist\_admin.nsa\_admin
-   sn\_data\_kit.analyst
-   one\_extend\_viewer

### Groups

None. This role is not assigned to any groups by default.

### Tasks requiring this role

The sn\_skill\_builder.admin role is required for the following tasks:

-   [Create a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/create-new-skill.md)
-   [Clone and edit a ServiceNow skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/clone-and-edit-servicenow-skill.md)
-   [Create a prompt](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/create-prompt-template.md)
-   [Configure a skill prompt](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/configure-skill-prompt.md)
-   [Configure deployment and skill settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/configure-skill-settings.md)
-   [Configure security controls for a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/nask-access-control.md)
-   [Add a tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/add-a-tool.md)
-   [Add a retriever](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/add-retriever.md)
-   [Add a web search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/add-web-search.md)
-   [Use prompt assistance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/use-prompt-assistance.md)
-   [Test a prompt](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/test-prompt-template.md)
-   [Evaluate a prompt](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/evaluate-prompt.md)
-   [Finalize and publish a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/publish-skill.md)
-   [Call a custom skill from a script](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/call-custom-skill-from-script.md)

### Special considerations

Assigning this role also adds the user to the Conditional Script Writer group. Removing the role removes the user from the group.

This role grants access to the AI Skill Kit application and all skill authoring functionality. It does not enable you to activate skills in AI Admin Hub. Activating skills requires the admin role.

When configuring access control lists \(ACLs\) for a skill, the roles you specify in the ACL determine which users can invoke the skill. The **sn\_skill\_builder.admin** role only controls who can author skills, not who can use them. To learn more about configuring skill ACLs, see [Configure security controls for a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-skill-kit/nask-access-control.md).

## Skill kit auto chat admin \(sn\_skill\_builder.auto\_chat\_admin\)

Assign this role to users who in AI Skill Kit.

### Contains roles

None. This role is contains no roles by default.

### Groups

None. This role is not assigned to any groups by default.

### Tasks requiring this role

The sn\_skill\_builder.auto\_chat\_admin role is required for the following tasks:

-   
### Special considerations

Assigning this role also adds the user to the Conditional Script Writer group. Removing the role removes the user from the group.

## Skill kit developer \(sn\_skill\_builder.developer\)

Assign this role to users who in AI Skill Kit.

### Contains roles

List of roles contained within the role.

-   sn\_nowassist\_admin.nsa\_admin
-   canvas\_user
-   ui\_action\_admin

### Groups

None. This role is not assigned to any groups by default.

### Tasks requiring this role

The sn\_skill\_builder.developer role is required for the following tasks:

-   
### Special considerations

Assigning this role also adds the user to the Conditional Script Writer group. Removing the role removes the user from the group.

## Skill kit model admin \(sn\_skill\_builder.sb\_model\_admin\)

Assign this role to users who manage the large language models \(LLMs\) available to skills in AI Skill Kit, including your own LLMs.

### Contains roles

List of roles contained within the role.

-   one\_extend\_viewer
-   connection\_admin
-   canvas\_user

### Groups

None. This role is not assigned to any groups by default.

### Tasks requiring this role

The sn\_skill\_builder.sb\_model\_admin role is required for the following tasks:

-   
### Special considerations

Assigning this role also adds the user to the Conditional Script Writer group. Removing the role removes the user from the group.

## Skill kit viewer \(sn\_skill\_builder.viewer\)

Assign this role to users who in AI Skill Kit.

### Contains roles

List of roles contained within the role.

-   sn\_nowassist\_admin.user
-   sn\_prompt\_assist.prompt\_developer
-   one\_extend\_viewer
-   agent\_role\_config\_viewer
-   sn\_data\_kit.analyst
-   sn\_diagram\_builder.db\_read
-   canvas\_user

### Groups

None. This role is not assigned to any groups by default.

### Tasks requiring this role

The sn\_skill\_builder.viewer role is required for the following tasks:

-   
### Special considerations

Assigning this role also adds the user to the Conditional Script Writer group. Removing the role removes the user from the group.

