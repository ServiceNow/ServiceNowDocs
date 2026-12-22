---
title: Create a Cloud file configuration record
description: Create a cloud file configuration record to manage the access permissions on the cloud document.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/audit-management/manage-access-permissions-to-the-cloud-file.html
release: brazil
product: Audit Management
classification: audit-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Cloud File Access Setup, Cloud Document Management, Audit Management overview, Audit Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a Cloud file configuration record

Create a cloud file configuration record to manage the access permissions on the cloud document.

## Before you begin

Role required: sn\_grc\_workspace.admin \(CRUD\), sn\_grc\_workspace.user \(Read\)

## Procedure

1.  Navigate to **All** &gt; **GRC Administration** &gt; **Cloud file configuration**.

2.  Select **New**.

3.  On the Cloud file configuration form, fill in the fields.

    For more information on the fields in the form, see [Cloud file configuration record form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/audit-management/document-access-configuration-record-form.md). Once the parent cloud file configuration is active, you can configure the File access permissions for the Cloud file configuration record as shown in the example.

    \[Omitted image "cloud-file-configuration-record.png"\] Alt text: Cloud file configuration record.

    In the **File location ID** field, enter the ID of the Microsoft SharePoint site or document library where the files are uploaded. For steps to find the ID, see [Find the File location ID for a Cloud file configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/audit-management/get-sharepoint-file-location-id.md).

    Cloud file and folders are validated based on the following:

    -   **Folder structure**

        You can either dynamically configure the folder structure or enter a static folder structure.

        In the folder path, the name of the engagement `${name}` may change, which might change the folder path too. However, the folder path to which the first file was uploaded for this record is picked for all subsequent uploads. This applies even if the values in the dynamic fields change.

    -   **Folder access**
        -   If you have access to the folder but no access to the file in the folder, you cannot view that file. However, you can view the other files in the folder that you have access to.
        -   If you do not have access to the folder but can access the file, you can view only that file.
    -   **Folder name**

        If you change the name of the folder or the folder path, then you must manually migrate all the files from the older file path to the new file path. The same must be changed in the cloud folder structure as well.

        The folder path where the file is uploaded is stored against every ServiceNow record in the Cloud folder path \[sn\_grc\_workspace\_cloud\_folder\_path\] table.

        \[Omitted image "cloud-folder-path.png"\] Alt text: Folder path to upload a file in cloud.

4.  Select **Submit**.


