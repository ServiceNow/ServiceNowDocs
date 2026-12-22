---
title: Push a dataset to another instance
description: Copy a dataset that you created with AI recast to another instance, such as a sub-production instance, so that you can use the recast data there.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/now-assist-data-kit/push-dataset-instance.html
release: australia
product: Now Assist Data Kit
classification: now-assist-data-kit
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 3
keywords: [push to instance, dataset, target instance, Now Assist Data Kit]
breadcrumb: [Protecting sensitive data in datasets, Using AI Data Kit, AI Data Kit, Enable AI experiences]
---

# Push a dataset to another instance

Copy a dataset that you created with AI recast to another instance, such as a sub-production instance, so that you can use the recast data there.

## Before you begin

A connection to the target instance must exist. For details, see [Connect to a target instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/connect-target-instance.md).

The dataset must be Published or Active, and you must have created it with AI recast. Push to instance isn't available for other datasets.

Role required: sn\_data\_kit.admin

## About this task

Each push creates a new dataset on the target instance with a state of Active. The push copies the records, the columns, and some of the dataset metadata. Ground truth, data collection membership, and the **Recast accuracy** column aren't copied, so the dataset on the target instance has no record of which records failed recasting or need review.

On the target instance, the dataset is created by the user whose credentials the connection uses. You can't push the dataset again from the target instance.

Reference columns are set to String columns on the target instance. They keep the original sys\_ids, so you can add the records to instance tables on the target instance and keep the references between records.

The dataset name must be unique on the target instance. You can push the same dataset more than once, with a different name each time.

If a push fails, no dataset is created on the target instance.

**Warning:**

The data governance, access controls, and retention policies on this instance don't apply to the dataset on the target instance. The push doesn't check the dataset for sensitive data. Records with the **Recast failed** status, or with a recast accuracy below the threshold, can contain sensitive values that weren't replaced. Reference fields contain the original sys\_ids. Review the dataset before you push it, and push only data that you're authorized to share.

## Procedure

1.  Navigate to **All** &gt; **AI Data Kit** &gt; **Home**.

2.  In the An overview of your data assets section, on the **Datasets** tab, select the dataset.

3.  Select **Push to instance**, and then select the target instance.

    Push to instance is available only for datasets that you created with AI recast. The list shows each connected instance by name and URL. To find an instance, use the search field at the top of the list.

4.  In the Push to instance dialog box, review the destination instance and the number of records to push.

5.  In the **Name** field, enter a name that isn't already used by a dataset on the target instance.

    The field is filled in with the name of the current dataset. You can also enter a description.

6.  Select the **I understand this data will leave the instance and I'm authorized to share it** check box.

    **Push to instance** isn't available until you select this check box.

7.  Select **Push to instance**.

    A banner confirms that the dataset was pushed to the target instance. To open the dataset on the target instance, select **View dataset** in the banner. The **Activity** panel also records when the push starts and when it completes.

    If a message says that a dataset with that name already exists on the target instance, change the name and push the dataset again.

    If the push fails because of access to the target instance, check that the connection's credential belongs to a user on the target instance with at least the sn\_data\_kit.admin role. For details, see [Connect to a target instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/connect-target-instance.md).


## What to do next

To add the records to instance tables on the target instance, see [Add dataset records to an instance table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/add-records-to-table.md).

