---
title: Upload the license ruleset for SAP S/4HANA Cloud, Private Edition
description: Upload the license ruleset file to your SAP system to enable Full Usage Equivalent \(FUE\) user classification for SAP S/4HANA Cloud, Private Edition.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/upload-license-ruleset-sap-private-cloud.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [SAP license ruleset, license ruleset upload, FUE user classification, Full Usage Equivalent, SAP S/4HANA Cloud, Private Edition, SLIM\_USER\_CLF\_HELP, SA38, License Administration Workbench, named user types, User classification program]
breadcrumb: [SAP integration setup, Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Upload the license ruleset for SAP S/4HANA Cloud, Private Edition

Upload the license ruleset file to your SAP system to enable Full Usage Equivalent \(FUE\) user classification for SAP S/4HANA Cloud, Private Edition.

## Before you begin

-   Deploy the SAP S/4HANA Private Cloud satellite transport on your SAP system. For more information, see [Deploy the ABAP program for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/import-abap-program-sap.md).
-   Obtain the `License_Ruleset.xlsx` template file from the [ServiceNow Store](https://me.sap.com/notes/3113382) download package.

Role required: SAP Basis administrator

## About this task

**Note:** Use this task only for SAP S/4HANA Cloud, Private Edition deployments. If your SAP system already has a compatible license ruleset stored, skip this task. The existing ruleset is used automatically during FUE user classification.

The license ruleset defines the classification rules that the SAP user classification program \(`SLIM_USER_CLF_HELP`\) uses to determine the FUE license type for each user. The ruleset maps SAP roles and transaction codes to named user types — Developer \(GA\), Advanced \(GB\), Core \(GC\), and Self-Service \(GD\). This upload is a one-time setup step. After the ruleset is stored in your SAP system, the classification program runs automatically on a schedule without requiring manual input.

## Procedure

1.  Log in to your SAP S/4HANA Private Cloud system by using your SAP credentials.

2.  In the **command** field, enter transaction code `SA38` and press **Enter**.

3.  In the **Program** field, enter `SLIM_USER_CLF_HELP` and select **Execute**.

4.  On the **SAP License Administration Workbench** screen, select **Manage Rulesets &amp; Results**.

5.  Select **Upload Ruleset**.

6.  Browse to the location of the `License_Ruleset.xlsx` file and select it.

    **Warning:** The file must be named exactly `License_Ruleset.xlsx`. Renaming the file can cause errors during processing in the SAP database.

7.  Select **Upload** to store the ruleset in the SAP system.

    A success message confirms that the ruleset is stored.


## Result

The license ruleset is stored in the SAP system and is available for use by the FUE user classification program. The classification program uses this ruleset to assign each SAP user a target named user type during scheduled data collection runs.

## What to do next

After uploading the ruleset, establish a trusted HTTPS connection for SAP S/4HANA Cloud, Private Edition. For more information, see [Establish a trusted HTTPS connection for SAP S/4HANA Cloud, Private Edition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/export-root-ca-cert-sap-private-cloud.md).

**Parent Topic:**[SAP integration setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/setup-sap-integration.md)

