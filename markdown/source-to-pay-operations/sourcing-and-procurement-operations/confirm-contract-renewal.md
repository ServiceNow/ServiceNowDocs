---
title: Confirm contract renewal in Employee Center
description: As a business owner or shopper, confirm whether the expiring contract needs to be renewed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/confirm-contract-renewal.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create pipeline from expiring contract, Using Sourcing Pipeline Management, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Confirm contract renewal in Employee Center

As a business owner or shopper, confirm whether the expiring contract needs to be renewed.

## Before you begin

Role required: sn\_shop.shopper

## About this task

After a pipeline project is created from an expiring contract, a sourcing task is automatically assigned to the business owner or shopper. This task prompts them to confirm whether the expiring product or service is still needed. Based on their selection, the system either cancels the project or duplicates a sourcing request.

## Procedure

1.  Navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.

2.  Select **My tasks**.

    The form displays the **Open** and **Completed** tabs.

    The **Open** tab lists all to-dos that have not been completed.

3.  On the **Open** tab, select the contract renewal task.

    \[Omitted image "confirm-contract-renewal.png"\] Alt text: Contract renewal task in Employee Center.

4.  In the Do you want to renew this contract section, select one of the following options:

    -   **Renew this contract**: The following occurs when you select this option:
        -   Details from the previous request are displayed, with an option to update delivery information.
        -   After the shopper selects **Submit**, a new sourcing request is created by duplicating the original request linked to the expiring contract.
        -   Task completion is recorded in the Work notes of the pipeline project.
        -   The new request is linked to the active pipeline project and appears under the **Overview** tab and in the Sourcing related list on the pipeline project record.
    -   **Do not renew**: The following occurs when you select this option:
        -   A mandatory Close notes text box is displayed.
        -   The shopper enters the reason for non-renewal.
        -   After the shopper selects **Submit**, the comments are saved to the **Close notes** field of the pipeline project and the Work Notes section.
        -   The pipeline project is canceled.
5.  Select **Submit**.


**Parent Topic:**[Create a pipeline project from an expiring contract](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/create-pipeline-expire-contract.md)

