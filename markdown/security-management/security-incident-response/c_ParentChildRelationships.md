---
title: Parent and child security incident relationships
description: You can associate and track the impact of any given issue using parent and child security incident relationships in Security Incident Response.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/c\_ParentChildRelationships.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [parent child security incident, link related security incidents, child security incident, security incident relationships]
breadcrumb: [View information in a security incident, Managing security incidents and inbound requests, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Parent and child security incident relationships

You can associate and track the impact of any given issue using parent and child security incident relationships in Security Incident Response.

Using the **Related Records** tab, you can add a **Parent security incident** issue to any Security Incident Response form. This feature automatically makes the incident a child that appears in the **Related Lists - Child Security Incidents** tab of the parent issue.

**Note:**

-   You can't make an existing parent security incident its own child by using the same number for both incidents.

\[Omitted image "SI\_Parent2Child.png"\] Alt text: Adding a Parent security incident

\[Omitted image "SI\_Childview.png"\] Alt text: Viewing a Child security incident

You can add one or more **Child Security Incidents** to any security incident record, as well, using the **Edit** button in the **Child Security Incidents** tab. In the following example, all three records are connected.

\[Omitted image "SI\_Parent-Child\_Grandparent.png"\] Alt text: Viewing the grandparent, parent, and child security incidents

Note:

-   All work notes recorded in the parent are propagated to any active children in **Activities** under the **Incident Details** tab.
-   The **Parent** field is used to associate the security incident with a parent record, such as a major incident, problem, or change request, that is outside the Security Incident module. For grouping multiple security incidents to a main security incident, the **Parent security incident** field is used.

When a parent is closed or canceled, any active children are also closed or canceled. Any active **Response Tasks** on the child incidents are canceled. If there are no other open **Tasks**, the child incident is closed. When closed, the **Post Incident Interview** records the closure and the information found on the **Closure Information** tab is propagated from the parent to the children.

