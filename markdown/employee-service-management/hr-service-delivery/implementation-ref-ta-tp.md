---
title: Create implementation form
description: The following fields are available in the new implementation record for an extension point.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/implementation-ref-ta-tp.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Talent Profile, Hiring Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Create implementation form

The following fields are available in the new implementation record for an extension point.

<table id="table_lgq_13l_5bc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique name for the extension point implementation.

</td></tr><tr><td>

API Name

</td><td>

Name of the extension point API that is pre-pended with the application scope. This is a system-assigned name and can’t be changed.

</td></tr><tr><td>

Glide AJAX enabled

</td><td>

Options to make the scripted extension point available to client scripts, list/report filters, reference qualifiers, or, if specified, as part of the URL.

</td></tr><tr><td>

Mobile callable

</td><td>

Option to make the scripted extension point available on the mobile device.

</td></tr><tr><td>

Sandbox enabled

</td><td>

Option to let a client make changes to their extension points without causing global affecting.

</td></tr><tr><td>

Application

</td><td>

Scope of the extension point within which it works.

</td></tr><tr><td>

Accessible from

</td><td>

Application that can access this scripted extension point.

</td></tr><tr><td>

Active

</td><td>

Option to enable the scripted extension point implementation.

</td></tr><tr><td>

Description

</td><td>

Details of the extension point.

</td></tr><tr><td>

Script

</td><td>

The server-side script to run when called from other scripts.The script must define a single JavaScript class or a global function. The class or function name must match the Name field.

</td></tr><tr><td>

Protection policy

</td><td>

Protection policy for script includes published as part of a custom application.

</td></tr></tbody>
</table>