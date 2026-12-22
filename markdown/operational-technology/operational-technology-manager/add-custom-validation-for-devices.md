---
title: Add a custom validation for devices
description: Customize the validation for your OT devices.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/add-custom-validation-for-devices.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Customizing the device import process, Configuring the Service Graph Connector for Microsoft Excel, Service Graph Connector for Microsoft Excel, Use, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add a custom validation for devices

Customize the validation for your OT devices.

## Before you begin

The base system for the **sn\_otsm\_sgc.SGOTAssetCustomValidationExtensionPoint** extension point uses the default **sn\_otsm\_sgc.SGOTExcelStagingAssetValidationProcessor** implementation script. You can add a customized validation by creating an implementation for the extension point in the Service Graph Connector for Operational Technology \(Excel\) scope.

Role required: script\_include\_admin

## Procedure

1.  Navigate to **All** &gt; **System Extensions Point** &gt; **Scripted Extension Points**.

2.  Select **sn\_otsm\_sgc.SGOTAssetCustomValidationExtensionPoint**.

3.  Select the **Create Implementation** related link.

    A script include is created where you can add your custom validation.

4.  To add a custom validation, refer to the following validation scenario.\[Omitted image "validation-scenario.png"\] Alt text: Validation scenario for creating custom validations.

5.  Select **Update**.


**Parent Topic:**[Customizing the device import process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/customizing-device-import-proces-sgc-excels.md)

