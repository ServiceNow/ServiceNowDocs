---
title: Antivirus scanning
description: Antivirus Scanning scans file attachments to help protect your instance against virus infections introduced by files attached to your system records, such as incidents, problems, and stories.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/exploring-antivirus-scanning.html
release: brazil
topic_type: concept
last_updated: "2026-11-20"
reading_time_minutes: 3
breadcrumb: [Antivirus Scanning]
---

# Antivirus scanning

Antivirus Scanning scans file attachments to help protect your instance against virus infections introduced by files attached to your system records, such as incidents, problems, and stories.

Antivirus Scanning scans file attachments stored in your attachment \[sys\_attachment\] table to help protect users from uploading and downloading infected files. All the document types supported by the Platform are scanned by Antivirus Scanning.

If Antivirus Scanning is enabled, all file attachments in the Attachments \[sys\_attachment\] are scanned by default.

The Antivirus Protection plugin \(com.glide.snap\) is activated by default on your instance. As an administrator, you can deactivate and reactivate the Antivirus Scanning feature across your instance at the switch of a toggle, set configuration options, and review antivirus activity on the instance.

**Note:**

-   Antivirus Scanning is also available for customers in the Government Community Cloud \(GCC\) and commercial environment.

    GCC Users must set the **com.glide.snap.fed\_enable\_scan** property to `true` to start using the feature.

    On commercial instances, antivirus scanning is enabled and cannot be turned off. The **com.glide.snap.enable\_scan** property is locked to `true` and can't be changed.

-   HTTP and HTTPS communication protocols are supported.
-   Edge-encrypted files are excluded from this scan.
-   Antivirus definitions are updated every day.
-   Any file above 100 MB isn't scanned.

## Email scanning

Inbound emails are scanned for viruses by the system [email filters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_EmailFilters.md), not by Antivirus Scanning.

## File Attachment field in a table

When you add a **File Attachment** field to a table, attachments for that field are stored in the sys\_attachment table with a `table_name` value that begins with the prefix `zz_yy`.

For example, if you add a user photo to the Users table, the photo is stored in sys\_attachment with the `table_name` value `zz_yyUsers`.

By default, only attachments with the `table_name` value `zz_yylive_profile` are scanned. To scan attachments for other tables, create the system property **com.glide.snap.scan.zz\_yytables** and enter the `zz_yy` table names. To exclude a table from scanning, set the dictionary attribute **exclude\_from\_antivirus\_scan** to `true`.

The `zz_yyincident` and `zz_yycase` tables are dynamic tables created when the column is added to the parent tables: Incident and Case, then the property value should be **zz\_yyincident,zz\_yycase**.

After this property is set, attachments for the zz\_yyincident and zz\_yycase tables are scanned.

Example

## Scanning scenarios

These scenarios describe how the system identifies and handles potential security threats from files attached to your records.

-   **Scenario 1: Upload a file**
    1.  The user unknowingly uploads an infected file to a record.
    2.  The system scans the file and moves it to quarantine.
    3.  The file appears in the Attachments window, where it's marked as unavailable.
    4.  The user selects the file and this error message appears: `The file Infected_testing.txt did not pass the security scan. Please remove the file from record INC0000059 and try again.`
    5.  The system sends an email notification to the user and the antivirus administrator.
    6.  The user closes the Attachments window and is returned to the record. The infected file displays in the header as unavailable. For example, `infected_testing123.txtZ [unavailable]`.
-   **Scenario 2: Download a file**
    1.  The user opens a record to download a file that is attached to it.
    2.  Unaware that the file is infected, the user selects it for download.
    3.  The system scans the file, moves it to quarantine, and displays a message similar to `The file infected_testing123.txt did not pass security scan and cannot be downloaded.`
    4.  The user closes the message and the screen refreshes showing that the file is unavailable.
    5.  The system sends an email notification to the user and the antivirus administrator.
-   **Scenario 3: Download a ZIP file**
    1.  A user opens a record and downloads a ZIP file that is attached to it.
    2.  The system scans the ZIP files individually.
    3.  One file doesn't pass the security scan and is marked as unavailable. The remaining files are zipped and downloaded successfully.
    4.  The user opens the ZIP file and sees an `error.txt` file in addition to the successfully downloaded file. This file contains an error message specifying which file didn't pass scanning and was therefore not included in the ZIP.
    5.  The user opens the record again, and sees that the unavailable file has been moved into the Potential security risks section in the Attachments window and can't be downloaded.

