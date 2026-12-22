---
title: Use transform maps
description: Transform maps specify data relationships between source table and target table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/transform-maps-w.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Using HR Service Delivery Integration with Workday, HR Service Delivery Integration with Workday, Integration of HR Service Delivery with third-party systems, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Use transform maps

Transform maps specify data relationships between source table and target table.

For details on the transform maps, navigate to **System Import Sets** &gt; **Administration** &gt; **Transform Maps**.

<table id="table_kkw_crq_f4b"><thead><tr><th>

Name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Job Profile Transform Map

</td><td>

Maps job profiles from the Job Profile Staging \[sn\_hr\_workday\_job\_profile\_staging\] table to the Job Profile \[sn\_hr\_core\_job\_profile\] table.

</td></tr><tr><td>

Location Transform Map

</td><td>

Maps locations from the Location Staging \[sn\_hr\_workday\_location\_staging\] table to the Location \[cmn\_location\] table.

</td></tr><tr><td>

HR Profile Transform Map

</td><td>

Maps workers, future workers, and effective workers from the HR Profile Staging \[sn\_hr\_workday\_hr\_profile\_staging\] table to the HR Profile \[sn\_hr\_core\_profile\] table.

</td></tr><tr><td>

Department Transform Map

</td><td>

Maps departments from the Department Staging \[sn\_hr\_workday\_department\_staging\] table to the Department \[cmn\_department\] table.

</td></tr><tr><td>

HR Job Transform Map

</td><td>

Maps jobs from the HR Job Staging \[sn\_hr\_workday\_hr\_job\_staging\] table to the Job \[sn\_hr\_core\_job\] table.

</td></tr><tr><td>

HRSD Workday Pull Inbox Items

</td><td>

Maps to-dos from the Workday Integration Todos Staging \[sn\_hr\_workday\_todo\_staging\] table into the Workday Todos \[sn\_hr\_workday\_todo\] table.

</td></tr><tr><td>

HRSD Workday Professional Profile Transform Map

</td><td>

Maps professional worker profiles from the Staging table \[sn\_hr\_workday\_professional\_profile\_staging\] to the Professional profile table \[sn\_professional\_profile\].

</td></tr><tr><td>

HRSD Workday Certifying Board Code

</td><td>

Maps board code from the Staging table \[sn\_hr\_workday\_certifying\_board\_code\_staging\] to the Workday Certifying Board Code table \[sn\_professional\_certifying\_board\_code\].

</td></tr><tr><td>

HRSD Workday Education and Training

</td><td>

Maps education and training from the Staging table to the Workday Education and Training table \[sn\_employee\_education\_training\].

</td></tr><tr><td>

HRSD Workday Other Name

</td><td>

Maps other name from the Staging table \[sn\_hr\_workday\_other\_name\_staging\] to the Workday Other Name table \[sn\_professional\_other\_name\].

</td></tr><tr><td>

HRSD Workday Practice Location

</td><td>

Maps practice location from the Staging table \[sn\_hr\_workday\_practice\_location\_staging\] to the Workday Practice Location table \[sn\_professional\_practice\_location\].

</td></tr><tr><td>

HRSD Workday Employee Employment History

</td><td>

Maps employment history from the Staging table to the Workday Employee Employment History table \[sn\_employee\_employment\_history\].

</td></tr><tr><td>

HRSD Workday Professional Reference

</td><td>

Maps professional reference from the Staging table \[sn\_hr\_workday\_professional\_reference\_staging\] to the Workday Professional Reference table \[sn\_professional\_reference\].

</td></tr><tr><td>

HRSD Workday Professional Specialty Detail

</td><td>

Maps professional specialty detail from the Staging table \[sn\_hr\_workday\_professional\_specialty\_detail\_staging\] to the Workday Professional Specialty Detail table \[sn\_professional\_specialty\_detail\].

</td></tr><tr><td>

HRSD Workday Languages Spoken

</td><td>

Maps languages spoken from the Staging table \[sn\_hr\_workday\_languages\_spoken\_staging\] to the Workday Languages Spoken table \[sn\_employee\_languages\_spoken\].

</td></tr></tbody>
</table>**Parent Topic:**[Using HR Service Delivery Integration with Workday](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/config-hrsd-int-workday.md)

**Related topics**  


[View job tracker details from Workday]()

[View tasks from Workday]()

