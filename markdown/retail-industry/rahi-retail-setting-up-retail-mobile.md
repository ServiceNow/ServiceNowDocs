---
title: Set up Retail Mobile
description: Give store associates and managers access to Retail Mobile on their phones by assigning roles and confirming store membership.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/retail-industry/rahi-retail-setting-up-retail-mobile.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Retail mobile application, Explore, Retail]
category: translation-type:source
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up Retail Mobile

Give store associates and managers access to Retail Mobile on their phones by assigning roles and confirming store membership.

## Before you begin

Role required: admin

Before you begin, make sure that:

-   The Retail Core \(`sn_retail`\) and Retail Mobile \(`sn_retail_mobile`\) plugins are installed. Installing Retail Mobile also installs the platform mobile plugins.
-   Users have the Now Agent app on an Android or iOS device.

## Procedure

1.  Assign roles to the users who need the app. Navigate to **All** &gt; **User Administration** &gt; **Users**, open a user, and in the **Roles** related list, add one of the following roles.

    -   `sn_retail.associate_fulfiller` for associates who work tasks assigned from HQ, such as store plans.
    -   `sn_retail.associate_contributor` for associates who raise requests to HQ, such as store inquiry and break-fix cases.
    Store managers already have access through the `sn_retail.manager_fulfiller` and `sn_retail.manager_contributor` roles, which include the associate roles.

2.  Confirm that each user is a member of their store with the right responsibility. For details, see [Add members to a retail organization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/rahi-retail-add-members-to-organization.md).

3.  Ask users to sign in to the Now Agent app and open Retail Mobile.

4.  Verify the setup. As a test user, open Retail Mobile and confirm that the **My store** tab opens with the Cases summary and the Requested by me section.


## Result

Store associates and managers who hold one of the roles see Retail Mobile in the Now Agent app and land on **My store**.

**Note:** Retail Mobile is a separate experience from the Retail workspace. Changes that you make to a workspace on desktop, such as tabs or pages for store managers, do not appear in the mobile app.

**Parent Topic:**[Retail mobile application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/rahi-retail-retail-mobile.md)

