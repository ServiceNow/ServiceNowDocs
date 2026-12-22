---
title: Create an OT subnet mapping record
description: Create an Operational Technology \(OT\) subnet mapping to associate with an equipment model entity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-process-manager/create-a-new-ot-subnet-mapping-record.html
release: brazil
product: Industrial Process Manager
classification: industrial-process-manager
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [create, OT subnet mapping]
breadcrumb: [Automatically map all OT devices, Automated Mapping Across Zone-based IP Network Groups, Managing equipment models, Use, Industrial Process Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create an OT subnet mapping record

Create an Operational Technology \(OT\) subnet mapping to associate with an equipment model entity.

## Before you begin

Role required: sn\_ot\_amazing\_write or sn\_ot\_amazing\_admin

Verify that the IP address of each OT device is stored in an IP Address \[cmdb\_ci\_ip\_address\] record that's related to the device. Subnet mapping matches only IP addresses stored in these records.

**Note:** When creating new OT subnet mapping records, by default the new records are inactive. To automatically map records when the OT device mapping flow triggers, OT subnet mapping records must be active.

If you plan to use the Discovered Subnet type, verify that the network records related to your OT devices contain the required values from the source data. For more information, see [Source data mappings for OT device network records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/source-data-mappings-for-ot-device-network-records.md).

## Procedure

1.  Navigate to **All** &gt; **Equipment Model - ISA** &gt; **Equipment Model Entities**.

    Alternatively, you can navigate to **All** &gt; **Industrial Workspace Admin** &gt; **OT Subnet Mapping**. Then select **New** in the OT Subnet Mappings table. If you create an OT subnet mapping record using this method, continue with filling in the form fields.

2.  Select the site or equipment model entity to create a mapping for.

    **Note:** Subnet mapping supports configuration items \(CIs\) created by Discovery when the IP address of the CI is stored in a related IP Address \[cmdb\_ci\_ip\_address\] record. CIs created by Discovery that store the IP address only on the network adapter aren't matched.

3.  Select the Mapped OT Subnets related list.

4.  Select **New**.

5.  On the form, fill in the fields.

    For more information, see [OT subnet to equipment model entity mapping form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/ot-subnet-to-equipment-model-entity-mapping-form.md).

6.  Select **Submit**.


**Parent Topic:**[Automatically map all OT devices to an equipment model entity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-process-manager/automatedly-map-all-ot-assets.md)

