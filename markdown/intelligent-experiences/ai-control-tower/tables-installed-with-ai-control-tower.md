---
title: Tables installed
description: Certain tables or fields are installed along with the activation of the Super Intelligence Control Tower core plugin.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/intelligent-experiences/ai-control-tower/tables-installed-with-ai-control-tower.html
release: zurich
product: AI Control Tower
classification: ai-control-tower
topic_type: reference
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Reference \(legacy\), Super Intelligence Control Tower \(legacy\), Enable AI experiences]
---

# Tables installed

Certain tables or fields are installed along with the activation of the Super Intelligence Control Tower core plugin.

The following table is provided to understand the AI assessment and AI task fields.

| | | |
|---|---|---|
|Asset|ai\_asset|Reference|
|Risk classification|risk\_score|choice|
|Status|approval\_status|choice|

| | | |
|---|---|---|
|Sys ID|sys\_id|SYS\_ID|
|AI asset|asset|Reference|
|Parent Task|parent\_task|Reference \(ai\_gov\_review\_task\)|
|State|state| |
|Type|type|Choice|
|Close Notes|close\_note| |

| | | |
|---|---|---|
|Sys ID|sys\_id|SYS\_ID|
|Parent Task|parent\_task|Reference|
|Approval|approval|Reference \(sysapproval\)|
|State|state| |
|Type|type|Choice|

**Parent Topic:**[Super Intelligence Control Tower reference \(legacy\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/ai-control-tower/aict-references.md)

**Related topics**  


[Enterprise Architecture for AICT plugin installation and upgrade considerations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/intelligent-experiences/aict-ea-common-upgrade-considerations.md)

