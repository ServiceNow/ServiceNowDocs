---
title: Create a security incident category
description: Create a security incident category to use to classify security incidents in Security Incident Response Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/create-category-sir.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Category management in Security Incident Response, Configure, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a security incident category

Create a security incident category to use to classify security incidents in Security Incident Response Workspace.

## Before you begin

Role required: sn\_si.admin

**Note:** Users who hold only the sn\_si.admin role might not see the **New** or edit options in **Category Management**. For a workaround, see [KB3237852](https://support.servicenow.com/kb_view.do?sysparm_article=KB3237852).

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Incident Response Workspaces** &gt; **Administration**.

2.  Navigate to **Category Management** &gt; **Category**.

3.  On the Category page, select **New**.

4.  On the form, fill in the fields.

    **Note:** The **Table**, **Element**, and **Language** fields are automatically set to the values for the current user.

    |Field|Description|
    |-----|-----------|
    |Sequence|Controls the display order of this category within the **Category** field of the security incident's **Details** tab. Lower sequence numbers appear first.|
    |Inactive|Option for making the category inactive.|
    |Label|Name for the category to display in the **Category** field of the security incident's **Details** tab. For example, Confidential personal identity data exposure.|
    |Value|An integer or string value corresponding to the label field. When you select a label, this value is stored in the database.|
    |Dependent value|Any fields on which the category is dependent \(Optional\)|
    |Hint|An optional brief description for this category to identify its usage. For example, `This category is for an security incident with confidential personal identity data exposure.`|

5.  Select **Save**.

6.  Create a subcategory.

    1.  Navigate to **Category Management** &gt; **SubCategory**.

    2.  Repeat the steps for creating a category.

    3.  Select **Save**.


## Result

The newly created category is saved and appears on the Category page.

**Parent Topic:**[Category management in Security Incident Response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/category-management-sir.md)

**Related topics**  


[Create a security incident subcategory]()

