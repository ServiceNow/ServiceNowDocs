---
title: Download and install ServiceNow Arc for macOS
description: Install ServiceNow Arc on a macOS with an M-series processor.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/install-cowork.html
release: brazil
topic_type: task
last_updated: "2026-09-24"
reading_time_minutes: 1
keywords: [install on Mac, macOS installer, install for all users, install for me only]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Download and install ServiceNow Arc for macOS

Install ServiceNow Arc on a macOS with an M-series processor.

## Before you begin

Your computer must meet the following requirements:

-   About 10 GB of free disk space.
-   If your organization's IT team doesn't deploy Arc for you, use the **Install for me only** option.

Role required: sn\_app\_arc.admin or sn\_app\_arc.user

## About this task

To install Arc on Windows, see [Download and install Arc on Windows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/install-arc-windows.md).

## Procedure

1.  Navigate to **All** &gt; **ServiceNow Arc** &gt; **Downloads**.

2.  Download the Mac installer.

3.  In your **Downloads** folder, open the ServiceNow Arc installer package.

4.  On the Introduction screen, select **Continue**.

5.  On the Installation Type screen, select **Install** to perform a standard installation in your home folder.

6.  To choose a different destination, select **Change Install Location**.

7.  On the Destination Select screen, select how you want to install the software.

    -   **Install for all users of this computer**: Installs Arc for every user account on the computer.Use this option when your organization deploys Arc through MDM. One signed in user at a time can use it.
    -   **Install for me only**: Installs Arc in your home folder. Only you can use the software.
    **Important:** Install Arc only one way on a computer, either for all users or for you only. Both copies share the same data, so having both can cause unpredictable behavior. Remove the existing copy before you switch.

8.  Select **Continue**.

9.  After the installation completes, select **Close**.


## What to do next

After you install Arc, it keeps itself up to date. It checks for updates at startup and whenever you check for updates in **Settings**.

If you install for all users, updating from Arc requires an administrator password. If your organization manages updates through MDM, it delivers new versions, and **Settings** &gt; **About** shows **Managed by your organization**. For more information, see [Deploying Arc to managed computers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/deploy-arc-mdm.md).

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

