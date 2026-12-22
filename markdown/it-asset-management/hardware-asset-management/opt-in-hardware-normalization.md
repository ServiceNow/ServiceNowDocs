---
title: Opt-in to the Hardware Asset Management Content Service
description: Opt in to the Hardware Asset Management Content Service to improve the normalization process by sharing hardware and consumable model data from your organization with ServiceNow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/hardware-asset-management/opt-in-hardware-normalization.html
release: australia
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Work with hardware normalization, Use, Hardware Asset Management, IT Asset Management, Asset Management]
---

# Opt-in to the Hardware Asset Management Content Service

Opt in to the Hardware Asset Management Content Service to improve the normalization process by sharing hardware and consumable model data from your organization with ServiceNow.

## Before you begin

Role required:

-   ham\_admin: for non domain separated instance
-   ham\_admin plus domain\_admin: for domain separated instance

## About this task

By opting in to the Hardware Asset Management Content Service, your data is securely shared with ServiceNow to build the content service repository. Adding to the content service allows more models be normalized automatically.

Your instance downloads new content from the Content Service weekly. The HAM - Hardware Normalization scheduled job runs daily and normalizes your models against the latest downloaded content. The HAM - Content Upload job then sends models that aren't fully normalized to the Content Service, for the data types you haven't turned off. You might need several content downloads before normalization results improve.

Normalization updates the normalized fields on your existing models. It doesn't add, remove, or merge model records. Models you don't want stay in your instance until you delete them.

The Content Service uses the data you share to improve its content. This data can include hardware and consumable models that aren’t fully normalized, external lifecycles, and custom hardware product models. You choose which data types to share on the Content Service Setup form.

Any data that is retrieved by the Content Service remains anonymous and secure, following ServiceNow privacy policies. After the data has been reviewed, it is properly disposed of.

## Procedure

1.  Navigate to **All** &gt; **Asset** &gt; **Hardware Model Normalization** &gt; **Content Service Setup**.

2.  Read the Content Service agreement.

3.  Select **Yes, I have read and accept the Opt-In Agreement**.

    The Content Service Setup form opens with all data types turned on.

4.  Select **Opt-in**.

5.  To keep some data from being shared, turn off the toggle for **Hardware Models**, **Consumable Models**, **Hardware Lifecycles**, **Consumable Lifecycles**, or **Custom Product Models**.

6.  If you changed a toggle, select **Save**.

    A message confirms that your selections were saved.


## Opt-in to the Hardware Asset Management Content Service

Your organization has decided to enable the Hardware Asset Management Content Service.

1.  Navigate to the Content Service Setup module and review the Hardware Asset Management Content Service agreement.

    \[Omitted image "hardware-normalization-content-service.png"\] Alt text: Hardware Asset Management Content Service agreement

2.  Select **Yes, I have read and accept the Opt-In Agreement** to display the Content Service Setup page.
3.  You decide that you don't want to send hardware model data to the Hardware Asset Management Content Service. Toggle the button next to Hardware Models to opt out of sending the hardware model asset data.

    \[Omitted image "opt-out-hardware-model.png"\] Alt text: Opt-out of sending hardware model asset data to the Hardware Asset Management Content Service.

4.  Select **Save**.
5.  Your organization has decided that they don't want to send any of their data and they want to opt-out of the Hardware Asset Management Content Service. To stop sending your data, toggle all the buttons off.

    A message appears verifying that you want to opt-out of using the Hardware Asset Management Content Service.

    \[Omitted image "content-service-opt-out.png"\] Alt text: Hardware Asset Management Content Service opt-out message

6.  Select **Opt-Out**.

    You are returned to the Hardware Asset Management Content Service agreement and you can opt back in at anytime.


**Parent Topic:**[Work with hardware normalization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/Work-with-hardware-normalization.md)

