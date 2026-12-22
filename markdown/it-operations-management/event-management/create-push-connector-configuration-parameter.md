---
title: Create a push connector configuration parameter
description: Some connectors have no parameters that are shipped out of the box. Therefore, it’s necessary to create and add the parameter to the push connector configurations list in the form layout before adding the new parameter.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/create-push-connector-configuration-parameter.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure a push connector, Configure Event Management connectors, Event Management Integrations, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a push connector configuration parameter

Some connectors have no parameters that are shipped out of the box. Therefore, it’s necessary to create and add the parameter to the push connector configurations list in the form layout before adding the new parameter.

## Before you begin

Role required: evt\_mgmt\_admin, personalize\_form

## Procedure

1.  Navigate to **All** &gt; **Event Management** &gt; **Integrations** &gt; **Push Connectors**.

2.  Open a push connector.

3.  On the **Push Connector** form, right-click on the form header and select **Configure** &gt; **Form Layout**.

4.  In the **Available** list, search for **Push Connector Configurations** &gt; **Push Connector**, and move it to the **Selected** list.

5.  Select **Save**.

6.  In the Push Connector Configurations \[sn\_em\_connector\_push\_config\] table, double-click on **Insert a new row** to add a new push connector configuration parameter.

7.  Select **Update**.


## Result

Push Connector Configurations list added to push connector form layout. You can now create push connector parameters.

