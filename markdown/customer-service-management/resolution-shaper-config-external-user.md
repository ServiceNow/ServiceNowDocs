---
title: Configure the resolution shaper for external users
description: Configure the resolution shaper for external users so they can view the timeline on records in UI16.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/resolution-shaper-config-external-user.html
release: brazil
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Administer, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the resolution shaper for external users

Configure the resolution shaper for external users so they can view the timeline on records in UI16.

## Before you begin

Role required: admin

## About this task

Security changes may prevent users with custom external roles from seeing the timeline on record pages in UI16. External users may see the following message:

`Please configure Resolution Shaper for <table_name>.`

Follow these steps to provide read access for external users to the sys\_resolutionshaper\_config table.

## Procedure

1.  Navigate to **All** &gt; **System Security** &gt; **Access Control \(ACL\)**.

2.  Filter the **Name** field to display sys\_resolutionshaper\_config records.

3.  Filter the **Operation** field to display records with read operations.

4.  Select the sys\_resolutionshaper\_config record with the **Decision Type** of **Allow if**.

5.  Navigate to the Requires role form section.

6.  In the Roles list, select **Insert a new row**.

7.  Select the appropriate external role and then select the **check mark** to save the role.


