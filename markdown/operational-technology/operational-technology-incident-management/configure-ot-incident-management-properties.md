---
title: Set the system properties
description: Set the system properties for the Operational Technology Incident Management application so that you can enable the incident properties as needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-incident-management/configure-ot-incident-management-properties.html
release: brazil
product: Operational Technology Incident Management
classification: operational-technology-incident-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Operational Technology Incident Management, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Set the system properties

Set the system properties for the Operational Technology Incident Management application so that you can enable the incident properties as needed.

## Before you begin

-   Set the application scope to **Operational Technology Incident Management** by selecting the Globe icon \(\[Omitted image "icon-scope.png"\] Alt text: Globe icon\) in the navigation bar.
-   Role required: sn\_ot\_incident\_admin

## Procedure

1.  Navigate to **All** &gt; **Industrial Workspace Admin** &gt; **Operational Technology Incident Management** &gt; **System Properties**.

2.  Enable the following properties as needed for your organization.

<table id="choicetable_xc5_cxy_wvb"><thead><tr><th align="left" id="d51096e103">

Property

</th><th align="left" id="d51096e106">

Description

</th></tr></thead><tbody><tr><td id="d51096e112">

**com.sn\_ot\_inc\_mgmt.sn\_ot\_incident\_task.closure**

</td><td>

Property to close the open OT incident tasks when the related incident is closed or canceled.If you want to close the open incident tasks when the related incident is closed or canceled, set this field to **Yes**.

</td></tr><tr><td id="d51096e126">

**com.snc.sn\_ot\_incident.create.child.enable**

</td><td>

Property to create a child incident feature for the OT incident records.If you want to create a child incident for inciden records, set this field to **Yes**.

</td></tr><tr><td id="d51096e140">

**com.snc.sn\_ot\_incident.copy.attributes**

</td><td>

Property to list the attributes that you want to copy from the parent incident to the child incident.Add any additional attributes needed in the comma-separated list.

</td></tr><tr><td id="d51096e151">

**glide.ui.sn\_ot\_incident\_activity.fields**

</td><td>

Fields that are visible in the activity formatter.Add any additional fields needed in the comma-separated list.

</td></tr></tbody>
</table>3.  Select **Save** to save your changes.


**Parent Topic:**[Configuring Operational Technology Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-incident-management/configuring-operational-technology-incident-mgt.md)

