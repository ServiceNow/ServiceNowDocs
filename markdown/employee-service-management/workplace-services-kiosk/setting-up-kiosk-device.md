---
title: Setting up a kiosk device
description: Set up a kiosk device by assigning a kiosk to a physical device.Select a kiosk for the device to render the configuration pages created by the kiosk admin.Assign a different kiosk or remove the assigned kiosk from a device.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-services-kiosk/setting-up-kiosk-device.html
release: brazil
product: Workplace Services Kiosk
classification: workplace-services-kiosk
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Manage, Workplace Services Kiosk, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Setting up a kiosk device

Set up a kiosk device by assigning a kiosk to a physical device.

To enable usage of a kiosk device, you must select a kiosk for the device. The kiosk module displays the pages configured by an admin and visitors can use the device to check in and self-register. For more information about configuring kiosk devices, see [Create a kiosk configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-services-kiosk/create-kiosk-device-config.md).

You can access the kiosk page by using the following URL: `https://<instance name>.service-now.com/kiosk`

\[Omitted image "wsd-kiosk-home.png"\] Alt text: Kiosk setup welcome page. Kiosk operators can configure and select a kiosk to bind it to a physical device.

**Parent Topic:**[Managing Workplace Services Kiosk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-services-kiosk/manage-workplace-services-kiosk.md)

## Select a kiosk for a device

Select a kiosk for the device to render the configuration pages created by the kiosk admin.

### Before you begin

Role required: sn\_wsd\_kiosk.operator

### Procedure

1.  On a kiosk device, login using your operator credentials.

2.  On the Kiosk setup page, select **Select Kiosk**.

    \[Omitted image "wsd-kiosk-setup.png"\] Alt text: Kiosk setup page displayed to a kiosk operator.

3.  Select a kiosk from the list, then select **Continue**.

    \[Omitted image "wsd-select-kiosk.png"\] Alt text: Kiosk page with a list of kiosk names that can be selected.

4.  Provide camera permissions for the kiosk.

    1.  On the Allow camera access page, select **Continue**.

    2.  On your browser prompt, select the option to always allow camera access to the website.

        **Note:** If you are using the Apple Safari browser, you must allow the website to always access the camera from your browser settings.

        Security features of Google Chrome on iOS don't allow permanent camera access to websites, therefore, camera-related functions of the kiosk are disabled.

    3.  After the camera access is granted, select **Save Kiosk**.

    If you have existing kiosks that do not have camera permissions, you will receive a notification to update the kiosks and allow camera access.


## Change or remove the kiosk for a device

Assign a different kiosk or remove the assigned kiosk from a device.

### Before you begin

Role required: sn\_wsd\_kiosk.operator

### Procedure

1.  On a kiosk device, login using your operator credentials.

2.  On the Kiosk setup page, select any of the following options.

<table id="choicetable_qxc_hnq_pbc"><thead><tr><th align="left" id="d159970e277">

Option

</th><th align="left" id="d159970e280">

Description

</th></tr></thead><tbody><tr><td id="d159970e286">

**Remove Kiosk**

</td><td>

Remove the assigned kiosk from the device.

</td></tr><tr><td id="d159970e295">

**Change Kiosk**

</td><td>

Assign a different kiosk to the device by following these steps:1.  Select **Change Kiosk**.

\[Omitted image "wsd-change-kiosk.png"\] Alt text: Kiosk homepage displayed to a kiosk operator with options to remove or change the assigned kiosk.

2.  Select a kiosk from the list, then select **Continue**.
3.  On the Allow camera access page, select **Continue**.
4.  On your browser prompt, select the option to always allow camera access.

**Note:** If you are using the Apple Safari browser, you must allow the website to always access the camera from your browser settings.

Security features of Google Chrome on iOS don't allow permanent camera access to websites, therefore, camera-related functions of the kiosk are disabled.

</td></tr><tr><td id="d159970e336">

**Update Kiosk**

</td><td>

Grant camera access to the kiosk by following these steps:1.  Select **Update Kiosk**.

\[Omitted image "wsd-update-kiosk.png"\] Alt text: Kiosk homepage displayed to a kiosk operator with an alert specifying that camera permissions are needed.

2.  On the Allow camera access page, select **Continue**.
3.  On your browser prompt, select the option to always allow camera access.
**Note:** If you are using the Apple Safari browser, you must allow the website to always access the camera from your browser settings.

Security features of Google Chrome on iOS don't allow permanent camera access to websites, therefore, camera-related functions of the kiosk are disabled.

</td></tr></tbody>
</table>
