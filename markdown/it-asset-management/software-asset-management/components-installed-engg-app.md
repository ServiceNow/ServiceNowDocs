---
title: Tables installed with engineering applications
description: Tables are installed with the Software Asset Management Professional for Engineering Applications store app \(sn\_samp\_eng\_app\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/components-installed-engg-app.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Engineering license management, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Tables installed with engineering applications

Tables are installed with the Software Asset Management Professional for Engineering Applications store app \(sn\_samp\_eng\_app\).

## Tables

<table id="table_nmn_zy4_23c"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Engineering Application License Server \[samp\_eng\_app\_license\_server\]

</td><td>

Registry of license servers for desktop engineering applications.

</td></tr><tr><td>

Engineering Application License Server Host \[samp\_eng\_app\_license\_server\_host\]

</td><td>

Tracks host information for license servers.

</td></tr><tr><td>

Engineering Application License \[samp\_eng\_app\_license\]

</td><td>

Stores desktop license definitions from engineering software sources.

</td></tr><tr><td>

Engineering Application Usage \[samp\_eng\_app\_usage\]

</td><td>

Tracks desktop usage sessions with duration and session count metrics.

</td></tr><tr><td>

Engineering Application Concurrent Usage \[samp\_eng\_app\_concurrent\_usage\]

</td><td>

Tracks peak concurrent usage for desktop licenses by date.

</td></tr><tr><td>

Engineering Application Denial \[samp\_eng\_app\_denial\]

</td><td>

Tracks desktop license denials with product normalization.

</td></tr><tr><td>

Engineering Application Workstation \[samp\_eng\_app\_workstation\]

</td><td>

Registry of workstations discovered from engineering software sources.

</td></tr><tr><td>

Engineering Application User Group \[samp\_eng\_app\_user\_group\]

</td><td>

Stores user group definitions from engineering software sources.

</td></tr><tr><td>

Engineering Application User Group Mapping \[samp\_eng\_app\_user\_m2m\_group\]

</td><td>

Defines many-to-many relationships linking users to groups.

</td></tr><tr><td>

Engineering Application Group Hierarchy \[samp\_eng\_app\_group\_hierarchy\]

</td><td>

Defines hierarchical relationships between user groups.

</td></tr><tr><td>

Engineering Application Project \[samp\_eng\_app\_project\]

</td><td>

Tracks project information associated with engineering application usage.

</td></tr><tr><td>

Engineering Application Alert \[samp\_eng\_app\_alert\]

</td><td>

Stores alert and notification records for engineering applications.

</td></tr><tr><td>

Engineering Application Last Activity \[samp\_eng\_app\_last\_activity\]

</td><td>

Tracks last activity timestamps for desktop engineering applications.

</td></tr><tr><td>

Engineering Application Cloud Concurrent Usage \[samp\_eng\_app\_cloud\_conc\_usage\]

</td><td>

Tracks concurrent usage for cloud applications with peak usage metrics.

</td></tr><tr><td>

Engineering Application Cloud Concurrent Usage Breakdown \[samp\_eng\_app\_cloud\_conc\_usage\_breakdown\]

</td><td>

Provides breakdown details for cloud concurrent usage linking to workstations and users.

</td></tr><tr><td>

Engineering Application Cloud Usage \[samp\_eng\_app\_cloud\_usage\]

</td><td>

Tracks cloud application usage sessions with duration metrics.

</td></tr><tr><td>

Engineering Application Cloud Denial \[samp\_eng\_app\_cloud\_denial\]

</td><td>

Tracks cloud application access denials with counts and timestamps.

</td></tr><tr><td>

Engineering Application Product Process \[samp\_eng\_app\_product\_process\]

</td><td>

Maps discovered file names to software products for content resolution.

</td></tr></tbody>
</table><table id="table_e1p_pwl_33c"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Engineering Application Named User \[samp\_eng\_app\_named\_user\]

</td><td>

Tracks named user license allocations for engineering applications.

</td></tr><tr><td>

Unrecognized Publisher Integration Map\[samp\_unrec\_publisher\_integration\_map\]

</td><td>

Maps unrecognized publishers to subscription integrations.

</td></tr></tbody>
</table>**Parent Topic:**[Engineering license management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/concurrent-licenses.md)

