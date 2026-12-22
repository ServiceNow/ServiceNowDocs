---
title: Configure Walk-up Experience locations for guest users
description: Make a walk-up location available to guest users so they can select it when they book an appointment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/customer-self-service-and-omnichannel-engagement/walk-up-guest-locations.html
release: brazil
product: Customer Self-service and Omnichannel Engagement
classification: customer-self-service-and-omnichannel-engagement
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure Walk-up Experience for Customer Service Management, Set up self-service, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Walk-up Experience locations for guest users

Make a walk-up location available to guest users so they can select it when they book an appointment.

## Before you begin

Role required: sn\_csm\_walkup.walkup\_admin, catalog\_admin

**Note:** `catalog_admin` is a high‑privilege role which grants broader permissions. Assign this role only after reviewing the permissions and confirming necessity.

## Procedure

1.  Navigate to **All** &gt; **CSM Walk-up Experience** &gt; **Administration** &gt; **Appointment Configurations**.

2.  Select a location that the guest user needs access to.

3.  Select the Preview this record icon \( \[Omitted image "preview-record.png"\] Alt text: Preview this record icon.\) next to the **Catalog item** field.

4.  In the Record Producer window, click **Open Record**.

5.  Under Related Links, click the Available For tab.

6.  Select **Edit**.

7.  Move **Any Guest User** from the **Collection** list to the **Available For** list and select **Save**.

8.  Under **Related Links**, click the Variable Sets tab.

9.  Select **sn\_appointment\_variable\_set** and set permissions for each of its variables.

    1.  In the notice at the top of the form about the current application, click **here** to access the CSM Walkup Experience application record.

    2.  Select the **sn\_appointment** variable.

    3.  Select the Permission tab.

    4.  For the **Read roles** and **Write roles**, move the public, snc\_internal, and snc\_external roles from the **Available** list to the **Selected** list.

        **Note:** **Create roles** is also required for the correct auto-population of the information in the guest records.

    5.  Select **Done**.

    6.  Repeat these actions for the **sn\_appointment\_macro** variable.

10. Repeat step 9 to set permissions for the **sn\_walkup\_variable\_set** variable set.


## Result

The configured walk-up locations are now available for guest users.

