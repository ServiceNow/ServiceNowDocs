---
title: Super Intelligence Control Tower roles
description: Control Tower is installed with these persona roles.Persona role for the Control Tower admin. Administers Super Intelligence Control Tower for the organization, with all AI steward permissions plus user administration, discovery, Veza, and security connections, Multi-instance Management, enforcement point configuration, value controls, and AI risk and compliance settings.Persona role for the AI steward. Manages the AI inventory, approves or rejects AI asset approval requests, authors AI policies, configures governance and approval workflows, sets up MCP client connections, works security findings, and deactivates or reinstates AI agents to contain security risks.Persona role for the AI executive. Has read-only access to Super Intelligence Control Tower, for executives who follow governance posture, risk, and the value of AI.Persona role for the AI product owner. Manages AI systems, AI models, datasets, and prompts through the asset lifecycle from intake to retirement, keeps their asset records accurate and up to date, and marks Deploy-phase lifecycle tasks complete.Persona role for the AI risk and compliance manager. Manages AI risk and compliance in Super Intelligence Control Tower, including risk and compliance settings, AI asset assessments, risk and control mapping, compliance evaluations, and findings such as issues, policy exceptions, and AI cases.Base role that every persona role in Super Intelligence Control Tower contains.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-roles.html
release: brazil
topic_type: reference
last_updated: "2026-12-02"
reading_time_minutes: 3
keywords: [roles, personas, persona roles, roles, Control Tower admin, Workspace Administrator, roles, AI steward, roles, AI executive, roles, AI product owner, AI asset owner, roles, AI risk and compliance manager, roles, Workspace User]
breadcrumb: [Reference, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
---

# Super Intelligence Control Tower roles

Control Tower is installed with these persona roles.

## Control Tower admin \[sn\_ai\_governance.workspace\_admin\]

Persona role for the Control Tower admin. Administers Super Intelligence Control Tower for the organization, with all AI steward permissions plus user administration, discovery, Veza, and security connections, Multi-instance Management, enforcement point configuration, value controls, and AI risk and compliance settings.

### Contains Roles

List of roles contained within the role.

-   aix\_config\_admin
-   aix\_widget\_admin
-   sn\_ai\_disc.discovery\_admin
-   sn\_ai\_governance.ai\_steward
-   sn\_ai\_governance.workspace\_user
-   sn\_ai\_policy\_fwk.configuration\_admin
-   sn\_ci\_gs\_content.ci\_guided\_setup\_admin
-   sn\_doc.admin
-   sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_admin
-   sn\_mif.mif\_admin
-   sn\_value\_engine.value\_controls\_write
-   sn\_value\_engine.value\_cost\_write
-   sn\_value\_engine.value\_dashboard\_read
-   sn\_value\_engine.value\_default\_rule\_write
-   sn\_value\_engine.value\_setup\_write
-   user\_admin

The discovery, guided setup, and document administration roles are contained only when their plugins are installed.

### Groups

List of groups this role is assigned to by default.

-   Control Tower Admin

### Special considerations

The Control Tower Admin group also grants the sn\_ai\_observe.ai\_observability\_admin role and the playbook design roles delegated\_developer, sn\_dd\_aicontroltower\_flowdesigner, and sn\_dd\_aicontroltower\_processautomationdesigner. To give a person all of these roles, add them to the Control Tower Admin group rather than assigning this role directly.

This role configures the widgets on Control Tower pages, including titles, chart types, list sizes, and record conditions. It also arranges page layouts and creates custom widgets with Widget Builder. Widget configurations and page layouts that this role saves apply to all users on the instance.

## AI steward \[sn\_ai\_governance.ai\_steward\]

Persona role for the AI steward. Manages the AI inventory, approves or rejects AI asset approval requests, authors AI policies, configures governance and approval workflows, sets up MCP client connections, works security findings, and deactivates or reinstates AI agents to contain security risks.

### Contains Roles

List of roles contained within the role.

-   aig\_admin
-   decision\_table\_reader
-   it\_demand\_manager
-   it\_project\_manager
-   sn\_ai\_asset\_mgmt.ai\_asset\_owner
-   sn\_ai\_case\_mgmt.ai\_case\_manager
-   sn\_ai\_governance.activity\_center\_viewer
-   sn\_ai\_governance.aict\_inventory\_manager
-   sn\_ai\_governance.integration.rest
-   sn\_ai\_governance.workspace\_user
-   sn\_ai\_opty\_engine.ai\_insight\_user
-   sn\_ai\_passport.admin
-   sn\_ai\_policy\_fwk.admin
-   sn\_ai\_sec\_vault.manager
-   sn\_ai\_security.operator
-   sn\_ai\_security.viewer
-   sn\_aia.viewer
-   sn\_align\_core.apw\_user
-   sn\_apw\_advanced.pf\_user
-   sn\_awh\_config.awh\_admin
-   sn\_awh\_config.data\_read
-   sn\_generative\_ai.data\_steward
-   sn\_gf.goal\_user\_read
-   sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_business\_user
-   sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_reader
-   sn\_ia\_config.ia\_user
-   sn\_mif.mif\_read
-   sn\_na\_conv\_eval.eval\_admin
-   sn\_nowassist\_admin.user
-   sn\_query\_gen.user
-   sn\_shadow\_ai.admin
-   sn\_si.ai\_security
-   sn\_value\_engine.value\_cost\_write
-   sn\_value\_engine.value\_dashboard\_read
-   sn\_value\_engine.value\_default\_rule\_read
-   sn\_value\_engine.value\_setup\_write
-   sn\_vsc.task\_manager
-   telemetry\_query\_service\_user

The AI Security Vault and Security Incident Response roles are contained only when their plugins are installed.

### Groups

List of groups this role is assigned to by default.

-   AI Stewards

### Special considerations

The AI Stewards group also grants the sn\_ai\_observe.ai\_observability\_admin role and the playbook design roles delegated\_developer, sn\_dd\_aicontroltower\_flowdesigner, and sn\_dd\_aicontroltower\_processautomationdesigner. To give a person all of these roles, add them to the AI Stewards group rather than assigning this role directly.

Platform administration, such as Multi-instance Management and connector setup, belongs to the [Control Tower admin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-roles.md) role.

## AI executive \[sn\_ai\_governance.aict\_executive\]

Persona role for the AI executive. Has read-only access to Super Intelligence Control Tower, for executives who follow governance posture, risk, and the value of AI.

### Contains Roles

List of roles contained within the role.

-   sn\_ai\_governance.workspace\_user
-   sn\_ai\_policy\_fwk.viewer
-   sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_reader
-   sn\_value\_engine.value\_dashboard\_read

### Groups

List of groups this role is assigned to by default.

-   AI Executive

### Special considerations

This persona role has read-only access to all tabs except Security.

## AI product owner \[sn\_ai\_asset\_mgmt.ai\_asset\_owner\]

Persona role for the AI product owner. Manages AI systems, AI models, datasets, and prompts through the asset lifecycle from intake to retirement, keeps their asset records accurate and up to date, and marks Deploy-phase lifecycle tasks complete.

### Contains Roles

List of roles contained within the role.

-   aix\_read
-   sn\_ai\_governance.workspace\_user
-   sn\_ai\_opty\_engine.ai\_insight\_user
-   sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_business\_user
-   sn\_value\_engine.value\_cost\_read
-   sn\_value\_engine.value\_dashboard\_read
-   sn\_value\_engine.value\_setup\_write
-   sn\_vsc.task\_manager

### Groups

List of groups this role is assigned to by default.

-   AI product owners

### Special considerations

None.

## AI risk and compliance manager \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_manager\]

Persona role for the AI risk and compliance manager. Manages AI risk and compliance in Super Intelligence Control Tower, including risk and compliance settings, AI asset assessments, risk and control mapping, compliance evaluations, and findings such as issues, policy exceptions, and AI cases.

### Contains Roles

For the roles that this role contains, see [Roles and responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/roles-installed-with-ai-risk-and-compliance.md).

### Groups

List of groups this role is assigned to by default.

-   AI Risk and Compliance Managers

### Special considerations

Membership in the AI Risk and Compliance Managers group alone doesn't open Control Tower. To open it, a member also needs to be in one of the other persona groups.

## Workspace User \[sn\_ai\_governance.workspace\_user\]

Base role that every persona role in Super Intelligence Control Tower contains.

### Groups

None.

### Special considerations

This role alone doesn't open Control Tower. A user also needs the AI steward, AI product owner, or AI executive role, or the admin role.

