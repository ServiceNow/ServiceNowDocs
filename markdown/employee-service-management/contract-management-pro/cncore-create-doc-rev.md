---
title: Create a document revision
description: As a contract fulfiller, create a document revision to upload an updated version of the contract that contains the latest changes in the contract request, corrections, or suggestions from a third party.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-create-doc-rev.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Common contract request tasks, Use, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Create a document revision

As a contract fulfiller, create a document revision to upload an updated version of the contract that contains the latest changes in the contract request, corrections, or suggestions from a third party.

## Before you begin

Role required: sn\_cm\_core.contract\_fulfiller

## About this task

You can create document revisions only when the State is Work in progress.

**Note:** If the contract type is inactive, the **Create revision** button isn’t available for self-served contract requests.

## Procedure

1.  Open a contract request from the workspace you are using.

<table id="table_ujj_bct_fgc"><thead><tr><th>

Method

</th><th>

Steps

</th></tr></thead><tbody><tr><td>

Contract Workspace

</td><td>

-   Navigate to **All→Contract Workspace**.
-   Select the list icon \(*\[List icon\]*\).
-   Select **Contract requests→All**
-   Select a contract request.


</td></tr><tr><td>

Workspace used by your application

</td><td>

-   Navigate to your workspace.
-   Open the list that displays the contract requests.
-   Select a contract request.


</td></tr></tbody>
</table>2.  In the **Contract Documents** tab, select **Create Revision**.

    \[Omitted image "cmpro-create-rev.png"\] Alt text: Create a contract revision in contract request

3.  In the **Create revision** window, upload the updated contract.

    \[Omitted image "cmpro-creare-rev-pop-up.png"\] Alt text: Attach document for contract revision

    1.  For non-self-served requests, select the contract type in the **Select contract type** field.

        Only active contract types are displayed in the list.

        **Note:** The field is available only for multiple contracts type contract requests.

    2.  In the **Create revision from** drop-down list, select the source of the updated contract and add the file.

        -   **Computer**

            Select this option to upload a file from your system. The **Attachment** field appears upon selecting this option. Select **Attach File** and upload the updated contract from your system.

        -   **Activity stream**

            Select this option to select a document from the activity stream. The **Document** field appears upon selecting this option. Select the document in the activity stream.

            The activity stream includes documents attached while requesting changes for a contract or documents received through email.

        -   **External storage**

            Select this option if external storage is enabled. The **Document** field appears upon selecting this option. Select the updated contract from external storage.

4.  Select **Create**.

    The document is added to the contract request. The revision number of the latest document is one higher than the previous document's revision number. The document revision is listed in the **Contract Documents** tab.

5.  Select **Save**.


**Parent Topic:**[Common contract request tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-common-contract-req-tasks.md)

