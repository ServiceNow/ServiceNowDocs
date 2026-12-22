---
title: Reclamation rules for Adobe integration
description: Reclamation rules for Adobe integration set the minimum usage threshold for a subscription. If a subscription remains inactive for a specified period, the Software Asset Management application marks the subscription as a potential reclamation candidate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/reclamation-rules-adobe.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Software Asset Management references, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Reclamation rules for Adobe integration

Reclamation rules for Adobe integration set the minimum usage threshold for a subscription. If a subscription remains inactive for a specified period, the Software Asset Management application marks the subscription as a potential reclamation candidate.

**Important:** Before these rules can run, you must check the following conditions:

-   Adobe must send last activity dates. Without them, no inactivity reclamation candidates are created.
-   Usage records must be linked to a user. Usage that isn't linked to a user, such as usage data from a third-party tool, can't be used for reclamation.

<table><thead><tr><th>

Rule

</th><th>

Condition

</th><th>

Result

</th><th>

Threshold

</th></tr></thead><tbody><tr><td>

Inactivity

</td><td>

A subscription has no activity for the configured threshold period.

</td><td>

Flagged as reclamation candidate

</td><td>

ConfigurableOptions: 15, 30, 45, 60, 90, 120, or 180 days

Default is 60 days

</td></tr><tr><td>

All Apps consolidation

</td><td>

A user has three or more Single App subscriptions.

</td><td>

Optimization recommendation to assign Creative Cloud All Apps

</td><td>

ConfigurableDefault is three

</td></tr><tr><td>

Dual license

</td><td>

A user has Creative Cloud All Apps assigned and also has Single App subscriptions.

</td><td>

Flagged as reclamation candidate for the Single App subscriptions

</td><td>

Not configurable

</td></tr><tr><td>

Actively used, three or more

</td><td>

A user actively uses three or more Single App subscriptions.

</td><td>

Flagged as reclamation candidates for the individual subscriptions, and an optimization recommendation to assign Creative Cloud All Apps

</td><td>

ConfigurableDefault is three

</td></tr><tr><td>

Actively used, fewer than three

</td><td>

A user has Creative Cloud All Apps assigned but actively uses fewer than three individual products.

</td><td>

Flagged as reclamation candidate for Creative Cloud All Apps, and an optimization recommendation to assign the actively used Single App subscriptions

</td><td>

ConfigurableDefault is three

</td></tr></tbody>
</table>**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/references.md)

