---
title: Components installed with Enterprise-Wide Deployment
description: Several types of components are installed with installation of the Enterprise-Wide Deployment application, such as user roles, tables, and scheduled jobs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/components-installed-with-ewd.html
release: brazil
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Reference, SPM Enterprise-Wide Deployment, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
---

# Components installed with Enterprise-Wide Deployment

Several types of components are installed with installation of the Enterprise-Wide Deployment application, such as user roles, tables, and scheduled jobs.

## Roles installed

The following roles are installed with Enterprise-Wide Deployment and govern partition creation, access, and visibility.

|Role title \[name\]|Description|
|-------------------|-----------|
|EWD Admin \[sn\_spm\_ewd.ewd\_admin\]|Can create and configure partitions. Users with this role can define partition criteria, associate a role with the partition, and manage all partition settings.|
|EWD Read \[sn\_spm\_ewd.ewd\_read\]|Provides read access to partition-protected data. Included in the EWD Admin role and the IT demand user role. This role doesn't allow users to personalize forms, dictionaries, or choice lists.|
|EWD PMO \[sn\_spm\_ewd.ewd\_pmo\]|Grants visibility across all partitions regardless of the assigned partition role. This role is intended for PMO users who require enterprise-wide visibility.|

## Tables installed

|Table \[ID\]|Description|
|------------|-----------|
|Partition \[sn\_spm\_ewd\_partition\]|Stores partition details that define a data separation boundary, with an assigned role association and criteria configuration.|
|Partitioned table \[sn\_spm\_ewd\_partitioned\_table\]|Stores partitioned table details that define the scope of data separation, with a criteria field configuration that controls record visibility for each supported table.|
|Partition Dashboard \[sn\_spm\_ewd\_partition\_dashboard\]|Stores the mapping between a partition and a dashboard for an experience, such as Demand Management.|

## Scheduled jobs installed

The following scheduled jobs are installed with Enterprise-Wide Deployment.

|Job name|Description|
|--------|-----------|
|Update existing records with partition details|Populates partition values on existing records — projects, demands, programs, and portfolios — that were created before partition configuration was completed. Run this job after defining partitions to associate historical records with the correct partition.|

## System properties installed

The following system properties are installed with Enterprise-Wide Deployment.

<table id="table_system_properties"><thead><tr><th>

System property name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_spm\_ewd.allow\_admin\_access\_to\_all\_partitions

</td><td>

Determines whether system administrators bypass partition role requirements to access partitioned data.Default: **false** — System administrators must have the appropriate partition role to access partition-protected data.

Set to **true** to grant administrators access to all partitioned data without partition role assignment.

</td></tr></tbody>
</table>**Parent Topic:**[Strategic Portfolio Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/r_ITBusinessManagement.md)

**Parent Topic:**[SPM Enterprise-Wide Deployment reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/ewd-reference.md)

