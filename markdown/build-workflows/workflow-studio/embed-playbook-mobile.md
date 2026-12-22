---
title: Embed a playbook in ServiceNow mobile
description: Embed a playbook in ServiceNow mobile by creating a screen in Mobile App Builder.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/embed-playbook-mobile.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Configure a playbook for ServiceNow mobile, Customize Playbook Experience, Playbooks, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Embed a playbook in ServiceNow mobile

Embed a playbook in ServiceNow® mobile by creating a screen in Mobile App Builder.

## Before you begin

If you haven't configured your playbook for ServiceNow® mobile in UI Builder yet, see [Configure a playbook for ServiceNow mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/configure-playbook-mobile.md).

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Mobile** &gt; **Mobile App Builder**.

2.  Search for and select the scope of the mobile application that you want to add a screen to.

    \[Omitted image "mobile-app-builder-landing.png"\] Alt text: The Mobile App Builder landing page.

3.  Create a mobile web screen to deliver the user experience.

    1.  Navigate to **Screens**.

        \[Omitted image "mobile-app-builder-screens.png"\] Alt text: Navigating to Screens.

    2.  Select **New**.

    3.  In the **Create a screen** modal, select **Mobile Web** and **Continue**.

        \[Omitted image "create-screen-mobile-web.png"\] Alt text: Create a screen modal.

    4.  Give your mobile web screen a **Name** and **Description**.

    5.  Choose an **Icon** for your mobile web screen.

    6.  Under **Screen Settings**, enter the URL of your mobile playbook.

        /now/playbook-mobile/playbook/interaction/-1/params/view/stages?web\_controller\_spinner=on

        **Note:** Include the web\_controller\_spinner=on parameter so that the screen loads correctly on mobile devices.

        \[Omitted image "create-screen-mobile-web-form.png"\] Alt text: Properties for the mobile web screen.

    7.  Select **Save**.

    Your mobile web screen is configured for your playbook.

4.  Add the playbook screen to the launcher.

    1.  Return to the scope level by selecting the home icon \(\[Omitted image "home-icon-app-scope.png"\] Alt text: Home icon that brings you back to the scope level\).

    2.  Select **Mobile app configs**.

        \[Omitted image "nav-to-mobile-agent.png"\] Alt text: Navigating to the Mobile Agent.

    3.  Select **Mobile Agent**.

    4.  In the component tree, select the **Launcher screen** component.

    5.  In the banner message at the top, select **Edit in original scope**.

    6.  Select **Open Record**.

    7.  Select the icon section that you want your playbook to appear in.

    8.  Under **Screens**, select **Choose**.

    9.  In the **Choose an item** modal, select the playbook screen that you created, and then select **Apply**.

    10. Select **Save**.

    Your playbook screen is added to the icon section.

5.  Verify the playbook screen.

    1.  On your device, open ServiceNow® mobile and log in to your instance.

    2.  Open the icon section that you configured, and then tap your playbook screen.

    Your playbook opens at the URL that you entered in the screen settings.


## Result

Your playbook is now embedded in ServiceNow® mobile.

