---
title: Creating View for associated info tables
description: The investigation screen leverages the related list views created on security incident to configure associated lists.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/creating-view-for-associated-info-tables.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure SI design time investigation, Configure, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Creating View for associated info tables

The investigation screen leverages the related list views created on security incident to configure associated lists.

## Before you begin

Role required: admin

**Note:** Users with the sn\_si.admin role can use Configure Related Lists only if they also have the personalize\_list role. This role applies to list layouts on all tables, so assign it only to administrators who manage list layouts across the instance.

The following is a procedure to create a view and add related lists to it.

## Procedure

1.  Navigate to **Security incident** list.

2.  Open any security incident in the Classic UI.

3.  From the form context menu, navigate to **Configure** &gt; **Related Lists**.

    The slush bucket window is displayed.

    \[Omitted image "related-list-classic-ui.png"\] Alt text: Related list classic UI

4.  Go to **View name** drop-down list and select **New** to create a view.

    You must add a name to the view.

    \[Omitted image "create-new-view-related-list.png"\] Alt text: Create view

5.  Add the desired related lists to the right bucket under the newly created view and save the view.

    This view will be used to render the associated info on the Investigation tab.


**Parent Topic:**[Configure SI design time investigation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/configure-investigation-canvas-records.md)

