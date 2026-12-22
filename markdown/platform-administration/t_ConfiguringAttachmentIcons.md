---
title: Configure attachment icons
description: Configure the icon that appears beside an attachment of a particular file type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/t\_ConfiguringAttachmentIcons.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Attachments, Administer, Form administration, Forms, fields, and lists, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure attachment icons

Configure the icon that appears beside an attachment of a particular file type.

## Before you begin

Role required: admin

## Procedure

1.  Determine the path of the image file or upload a new image.

    To view the images available for attachment icons, navigate to `https://<instance-name>.service-now.com/image_picker.do` in your browser. Hover over the icons to see their paths in the tooltips.

    You can also store your own icons and use them as attachment icons. See [Storing images in the database](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_StoringImagesInTheDatabase.md).

2.  Navigate to **System UI** &gt; **Attachment Icon Rules**.

3.  Open an existing rule or select **New** to create a new rule.

4.  Enter the rule details.

<table id="choicetable_py2_kyw_t1b"><thead><tr><th align="left" id="d78760e149">

Field

</th><th align="left" id="d78760e152">

Description

</th></tr></thead><tbody><tr><td id="d78760e158">

**Select icon by**

</td><td>

Select **MIME Type** or **File Extension**.**Note:** If a file type has an icon specified by **MIME Type** and a different icon specified by **File Extension**, the **MIME Type** icon takes precedence.

</td></tr><tr><td id="d78760e185">

**MIME type**

</td><td>

If **Select icon by** is **MIME Type**, enter the MIME type and subtype to associate with the icon, separated by a slash \(example: `application/pdf`\).

</td></tr><tr><td id="d78760e203">

**File extension**

</td><td>

If **Select icon by** is **FIle Extension**, enter the file extension to associate with the icon beginning with the period \(example: `.pdf`\).

</td></tr><tr><td id="d78760e221">

**Icon**

</td><td>

Enter the path to the icon image file \(example: `images/icons/attach_pdf.gifx`\)

</td></tr></tbody>
</table>5.  Click **Submit** or **Update**.


**Parent Topic:**[Administering attachments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/r_AdministeringAttachments.md)

