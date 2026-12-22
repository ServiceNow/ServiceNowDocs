---
title: Create a healthcare organization
description: Create a healthcare organization, such as a healthcare provider, healthcare department, or organizational team, and associate it with a parent healthcare organization and a common location.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hcls-cto-create-healthcare-organization.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Organizations and locations overview, Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a healthcare organization

Create a healthcare organization, such as a healthcare provider, healthcare department, or organizational team, and associate it with a parent healthcare organization and a common location.

## Before you begin

Role required: sn\_hcls.admin, sn\_hco.admin, or admin

If you have the sn\_hco.admin role, you must be a member of the parent organization with the Location Manager Fulfiller responsibility. You can create organizations only within the organization chain that you're a member of. Otherwise, the organization isn't created, and the error "Healthcare organization not created as Business organization record creation failed" appears. The sn\_hcls.admin role doesn't require organization membership.

## About this task

The menu item you navigate to determines which organization type is created and whether that field is set automatically.

|To create a|Navigate to|Organization type|
|-----------|-----------|-----------------|
|Healthcare provider|**All** &gt; **Healthcare Operations** &gt; **Healthcare providers**|Set automatically to **Healthcare provider** and read-only.|
|Healthcare department|**All** &gt; **Healthcare Operations** &gt; **Healthcare departments**|Set automatically to **Healthcare department** and read-only.|
|Organizational team|**All** &gt; **Healthcare Operations** &gt; **Healthcare organizations**|Set manually to **Organizational Team**.|

## Procedure

1.  Navigate to the menu item for the type of healthcare organization you want to create.

2.  Select **New**.

3.  If you navigated to the generic **Healthcare organizations** list, set the **Organization type** field to the value you want.

    **Note:**

    If you navigated to **Healthcare providers** or **Healthcare departments**, this field is already set and read-only.

4.  Fill in the following fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name to identify the healthcare organization.|
    |Parent Organization|Parent organization associated with this healthcare organization.|
    |Manager|The manager associated with this healthcare organization.|
    |Phone|Phone number of the healthcare organization.|
    |Email|Email address associated with the healthcare organization.|
    |Description|A description of this healthcare organization.|
    |This is an internal location|Indicates that this healthcare organization is considered an internal location.|
    |Common Location|The common location associated with this healthcare organization.|

5.  Select **Submit**.


