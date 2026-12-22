---
title: Configure Automated Mapping of OT devices using guided setup
description: Use the Industrial Process Manager guided setup to automatically map OT devices to the ISA equipment model entity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/map\_ot\_assets\_using\_guided\_setup.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Automated Mapping Across Zone-based IP Network Groups, Managing equipment models, Use, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure Automated Mapping of OT devices using guided setup

Use the Industrial Process Manager guided setup to automatically map OT devices to the ISA equipment model entity.

## Before you begin

Role required: admin

## About this task

If you have the admin role, you can use the Industrial Process Manager Guided Setup to walk you through mapping OT devices to the ISA equipment model entity. You can map OT devices for the sites that you have access to.

## Procedure

1.  Navigate to **All** &gt; **Industrial Workspace Admin** &gt; **Guided Setup**.

2.  Select **Get Started** for the Industrial Process Manager application.

3.  Select the **Automatically Map OT Devices** task.

4.  Select the following task tabs, then select **Configure** to complete the configuration tasks.

<table><thead><tr><th align="left" id="d99401e107">

Task

</th><th align="left" id="d99401e110">

Purpose

</th></tr></thead><tbody><tr><td id="d99401e116">

**Import OT Subnets**

</td><td>

Upload a spreadsheet of OT subnets to import subnets from network management platforms.

</td></tr><tr><td id="d99401e125">

**Add Sites**

</td><td>

Add a site to each OT subnet so that OT devices with IP addresses matched with the OT subnet record can be mapped to that site automatically.

</td></tr><tr><td id="d99401e134">

**Add Equipment Model Entities**

</td><td>

Add an equipment model entity to the OT subnet record to automatically associate an OT device with the equipment model entity.

</td></tr><tr><td id="d99401e143">

**Select Discovery Source\(s\)**

</td><td>

Configure the following OT subnet-mapping system properties to limit the discovery sources that OT subnet mapping considers.-   sn\_otsm.map\_all\_ot\_devices.all\_discovery\_sources
-   sn\_otsm.map\_all\_ot\_devices.discovery\_sources


</td></tr><tr><td id="d99401e162">

**Test Mappings**

</td><td>

Validate assigned mappings of individual OT devices, individual OT subnets, multiple selected OT subnets, or all active OT subnets.

</td></tr><tr><td id="d99401e171">

**Activate and Schedule**

</td><td>

Activate the scheduled flows to run scheduled mapping of all OT devices regularly. There are two subflows that you can trigger individually:-   Subflow to assign sites to OT devices
-   subflow to map OT devices to a site


</td></tr></tbody>
</table>
**Parent Topic:**[Automated Mapping Across Zone-based IP Network Groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/automate-mappings-between-ot-assets-and-equipment-model-entity.md)

**Related topics**  


[Guided Setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/guided-setup.md)

[Automated Mapping Across Zone-based IP Network Groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/automate-mappings-between-ot-assets-and-equipment-model-entity.md)

