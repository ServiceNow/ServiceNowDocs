---
title: Properties installed with the mobile experience
description: Configure the system properties for the mobile experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/properties-installed-mobile-exp.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 1
keywords: [EmployeeWorks, Now Mobile, system properties, experience switcher]
breadcrumb: [EmployeeWorks in Now Mobile - Reference, Mobile, EmployeeWorks Web App channels, EmployeeWorks, Employee Service Management]
---

# Properties installed with the mobile experience

Configure the system properties for the mobile experience.

These properties are available for the Mobile experience.

<table id="table_properties_mobile_exp"><thead><tr><th>

Property

</th><th>

Purpose

</th></tr></thead><tbody><tr><td>

sn\_ex\_emp\_hub\_mw.enable\_mobile\_experience

 To access the table, enter `sys_properties.list` in the navigation filter.

</td><td>

Enable this property to make the Mobile experience available for the instance.Available only with Brazil Patch 02 and later, or Australia Patch 8 and later. For more information, refer to [Set up mobile experience from ServiceNow EmployeeWorks Web App Configuration console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/configure-mobile-experience-of-employeeworks.md).

</td></tr><tr><td>

glide.sg.unify\_language\_settings

 To access the table, enter `sys_sg_properties.list` in the navigation filter.

</td><td>

Enable this property to show a single Language option in the Account language settings. Set the value to true.For ServiceNow EmployeeWorks Web App Brazil Patch 02 and later, or Australia Patch 8 and later, the property is set to true by default.

For ServiceNow EmployeeWorks Web App Brazil Patch 00 &amp; 01, Australia Patch 7 and previous, or Zurich Patch 13, you must manually set the value to true.

For more information, refer to [Localization on mobile devices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/mobile/localization-mobile-device.md).

</td></tr></tbody>
</table>**Parent Topic:**[EmployeeWorks in Now Mobile - Reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/mobile-exp-reference.md)

**Related topics**  


[Components of mobile experience]()

[Supporting information for Mobile experience]()

