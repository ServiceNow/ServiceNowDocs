---
title: Close or cancel an account onboarding case
description: You can close or cancel an account boarding case and all the related activities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/acct-lifecycle-events/account-lifecycle-cancel-case.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage account onboarding cases, Account onboarding, Use, Customer Success Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Close or cancel an account onboarding case

You can close or cancel an account boarding case and all the related activities.

## Before you begin

Role required: sn\_acct\_lc.agent

## Procedure

1.  Navigate to **Workspace** &gt; **CRM Workspace** and select the **List** icon.

2.  Navigate to the **Customer Success** &gt; **All Onboarding Cases** and open the onboarding case you want to cancel.

3.  Select the **Record details** toggle butto to view the account onboarding case form.

4.  To cancel the account onboarding case, follow these steps:

    -   Change the State to **Canceled**.
    -   Verify that all the required fields are filled out and select **Save**.
    -   A pop-up message asking to confirm the cancellation is displayed. Select **Yes** to confirm. The Resolution code is automatically updated to `Voided/Canceled` and the account onboarding case is canceled.
5.  To close the account onboarding case, follow these steps:

    -   Change the State to **Closed**.
    -   Select the Resolution code from the drop-down list:
        -   Successful - No issues
        -   Successful - With issues
        -   Unsuccessful - Unable to complete
        -   Voided/Canceled
    -   Confirm that the rest of the required fields are filled out and select **Save**. The account onboarding case is canceled.

        **Note:** Before you close an account onboarding case, you must close or cancel or the related account onboarding case tasks. If an associated child task is still open, a warning message is displayed. You must first close or cancel the child tasks and then proceed with closing the account onboarding case.


**Parent Topic:**[Manage account onboarding cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/acct-lifecycle-events/account-lifecycle-manage-acct-onboard.md)

