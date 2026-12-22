---
title: Upgrade phases
description: Upgrading and patching your instance requires planning, testing, and validation. To ensure a safe and effective upgrade, read the release notes, create upgrade plans, and test your upgrade on non-production instances before upgrading your production instance.Before you begin the upgrade process, it is essential to read the release notes for your target version so you understand the required upgrade and migration tasks. This information helps you plan a safe and effective upgrade.For a better understanding of your production upgrade duration, request a full clone of your production instance \(including large tables and attachments\) onto a non-production instance. Confirm your current and target release versions, because you will later use this information when scheduling your upgrade in Now Support. Check the configuration of the Check distribution for possible upgrade scheduled job to view how often and when it runs. Review information about timing your upgrade in coordination with the Check distribution for possible upgrade scheduled job. Then, schedule your upgrade in Now Support.Track the progress of your upgrades with the Upgrade Monitor. For your first non-production instance upgrade \(your development instance\), use the Upgrade Monitor to process the skipped list of records that were not addressed in the upgrade. Then identify your update sets and perform functional testing.After you've configured and refined your development instance, request to upgrade any other non-production instances you have, such as a test instance. Immediately after the upgrade is complete, apply the post-upgrade changes made to your development instance, including activating optional plugins, installing and upgrading applications, and applying update sets.After you have configured and refined your test environment to be a good representation of your production environment, prepare to upgrade your production instance.After you have upgraded your development, non-production, and test instances, upgrade your production instance last. Then validate that the upgrade was complete, apply update sets and fix scripts, and perform post-upgrade user acceptance testing \(UAT\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/using-release-notes/using-rn-upgrade-phases-rn-landing-page.html
release: use
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 18
category: translation-type:source
category: translation-type:source
category: translation-type:source
category: translation-type:source
category: translation-type:source
category: translation-type:source
category: translation-type:source
category: translation-type:source
---

# Upgrade phases

Upgrading and patching your instance requires planning, testing, and validation. To ensure a safe and effective upgrade, read the release notes, create upgrade plans, and test your upgrade on non-production instances before upgrading your production instance.

**Important:** These topics contain in-depth explanations about upgrades. For a step-by-step reference of upgrade steps, refer to the [Upgrade planning checklist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/use/markdown/using-release-notes/upgrade-planning-checklist-rn-landing-page.md).

## Phase 1 - Read the release notes and plan your upgrade

Before you begin the upgrade process, it is essential to read the release notes for your target version so you understand the required upgrade and migration tasks. This information helps you plan a safe and effective upgrade.

### Before you begin

**Important:** If multiple software versions are involved in your upgrade, be sure to consult the release notes for each version between your current version and the target version.

Role required: admin.

### About this task

\[Omitted image "progress-bar-phase-1.png"\] Alt text: Upgrade progress bar

### Procedure

1.  Read the release notes for your target version.

    Review upgrade and migration tasks that you will must complete before or after your upgrade.

    -   ServiceNow provides release notes for every release. The release notes offer valuable information about new functionality, notable changes, and fixes available in a particular version. Read the [latest release overview](https://www.servicenow.com/docs/r/release-notes/family-release-notes.html) to determine whether the upgrade contains functionality you need and fixes that resolve any issues affecting your instance. The release notes can also help you determine whether items you previously customized are being upgraded.
    -   For Brazil -specific upgrade considerations, see [upgrade tasks](https://www.servicenow.com/docs/r/release-notes/upgrade-and-migration-tasks.html).
    -   If you're thinking about upgrading to the Brazil family, problem \(PRB\) fixes can be an important factor in your upgrade plans. You can generate a list of [PRB release notes for upgrades](https://www.servicenow.com/docs/r/release-notes/brazil-summary-fixes.html) . Compare the lists of fixed problems across various Brazil upgrade scenarios to help you decide which release version to upgrade to.
2.  Complete the preparation and planning tasks in Phase 2 of the [Upgrade planning checklist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/use/markdown/using-release-notes/upgrade-planning-checklist-rn-landing-page.md).

    The checklist contains a list of planning tasks that guide you through various aspects of upgrade preparation. You're guided through tasks such as scoping, gathering stakeholders, identifying features to disable and enable, and creating test plans to use throughout the upgrade. Follow these steps to ensure that all aspects of your organization are ready for the upgrade.

3.  To better prepare for the upgrade, evaluate the level of customizations on your instances.

    For information on customization best practice guidelines, visit the [Customer Success Center website](https://www.servicenow.com/success/playbook/innovate-at-scale.html).

<table id="table_x55_slh_5fb"><thead><tr><th>

Complexity score

</th><th>

Customization examples

</th></tr></thead><tbody><tr><td>

Low

</td><td>

-   Modification to form layout/design
-   Add fields and/or UI policies to forms
-   Build simple custom integration
-   Extend an existing table \(such as incident\) in scope with new fields only


</td></tr><tr><td>

Low-medium

</td><td>

-   Extend an existing table \(such as incident\) in scope with some scripting
-   Extend an existing table \(such as incident\) as the basis for a different application, such as HR


</td></tr><tr><td>

Medium

</td><td>

Build a new scoped application

</td></tr><tr><td>

Medium-high

</td><td>

Build a new global application

</td></tr><tr><td>

High

</td><td>

-   Change baseline business rules \(such as modifying the SLA process\)
-   Build a complex custom integration


</td></tr></tbody>
</table>4.  Create a comprehensive test plan that includes test cases for all core instance functionality and integrations, including any customizations you may have.

    To efficiently test and evaluate system functionality, create a set of detailed test scripts for your testing team to use. You will use this test plan throughout each instance upgrade.

<table id="table_oqx_nqs_tx"><thead><tr><th>

Instance

</th><th>

Type of testing required

</th></tr></thead><tbody><tr><td>

Development

</td><td>

Conduct smoke tests.

</td></tr><tr><td>

Test

</td><td>

-   Use the ServiceNow Automated Test Framework to assist you in testing your non-production instances.
-   You can use Automated Test Framework quick start tests and product testing suites to help you jump start your testing before and after upgrades. For a list of available tests and activation information, see Quick start tests.
-   For extra testing coverage, you can also conduct user acceptance testing \(UAT\) on your non-production instances.


</td></tr><tr><td>

Production

</td><td>

Conduct UAT.**Note:** The Automated Test Framework is intended for use on non-production instances. On your production instance, conduct UAT only.

</td></tr></tbody>
</table>
## Phase 2 - Prepare for the development instance upgrade

For a better understanding of your production upgrade duration, request a full clone of your production instance \(including large tables and attachments\) onto a non-production instance. Confirm your current and target release versions, because you will later use this information when scheduling your upgrade in Now Support.

### Before you begin

Role required: admin.

### About this task

\[Omitted image "progress-bar-phase-2.png"\] Alt text: Upgrade progress bar

### Procedure

1.  On your production instance, create a system clone and select your development instance as the **Target instance**.

    The clone provides you with an exact copy of production. Performing an upgrade on your clone allows you to simulate an upgrade on your production configuration in a non-production environment. Refer to System clone for details.

    **Important:**

    For effective upgrade testing, use this clone to test on a system that reflects the production instance as closely as possible. If your non-production and production instances are the same size, include the production audit log and the attachment data on your production clone. To ensure that all production data is included with the clone, make sure that you clear all the **Exclude** check boxes on the Request Clone form. On your non-production instance, replicate typical user behaviors that occur on your production instance to enhance an estimate of your upgrade duration.

2.  Set expectations for performance during upgrades.

    During an upgrade, your performance may be impacted because your nodes initiate the distribution upgrade. All nodes are restarted during an upgrade, but your multi-node instances are available during an upgrade because ServiceNow instances operate on a multi-node system. This multi-node system staggers node distribution upgrades, ensuring that there is at least one active pair of nodes for multi-node instances during an upgrade.

    To help you set accurate expectations for performance during upgrades, be aware of the differences between the nodes on your non-production and production instances. Instances with one node experience a short period of downtime during the upgrade, but multi-node instances do not have UI downtime. For details on your nodes and their status, see the Upgrade Progress screen.


## Phase 3 - Verify your upgrade configurations and schedule the development instance upgrade in Now Support

Check the configuration of the **Check distribution for possible upgrade** scheduled job to view how often and when it runs. Review information about timing your upgrade in coordination with the **Check distribution for possible upgrade** scheduled job. Then, schedule your upgrade in Now Support.

### Before you begin

Role required: admin.

You must check the configuration of the **Check distribution for possible upgrade** and **Check database for possible upgrade** sys\_triggers, which are essential to making sure your instance upgrades to the correct target version.

**Note:** Starting in the Paris release, 'Upgrade' job has been renamed to 'Check distribution for possible upgrade'. In addition, the 'Check Upgrade Script' job has been renamed to 'Check database for possible upgrade'.

<table id="table_xt2_ywq_rx"><thead><tr><th>

sys\_trigger

</th><th>

Function

</th></tr></thead><tbody><tr><td>

Check distribution for possible upgrade

</td><td>

-   Queries Now Support to ask whether an upgrade is going to happen in a given time interval, which is determined by the configuration for the **Check distribution for possible upgrade** scheduled job.
-   Asks whether the instance should be running a different version. If so, the distribution for that version is downloaded, and your instance upgrades to the target version.

</td></tr><tr><td>

Check database for possible upgrade

</td><td>

-   Runs after the distribution has been upgraded.
-   Performs the database upgrade.

</td></tr></tbody>
</table>### About this task

\[Omitted image "progress-bar-phase-3.png"\] Alt text: Upgrade progress bar

**Important:** Your upgrades are orchestrated out of your instance, not Now Support.

Now Support keeps records of what version you should be running, and your instance periodically queries Now Support to check its assigned version. When you designate a time for your upgrade, your instance begins the upgrade at that time. For example:

|Action|Result|
|------|------|
|You schedule an upgrade to Brazil Patch 8 to take place on June 10 at 3:00pm.|Now Support changes its records to reflect that you should be on Brazil Patch 8 on June 10 at 3:00pm.|
|Now Support waits to get pinged by your instance after the scheduled time on June 10.|Your instance continues to operate on its current release version, and it periodically pings Now Support.|
|After the scheduled time on June 10, Now Support receives a ping from your instance.|Now Support tells your instance that it should be on Brazil Patch 8.|
|Your instance receives a Now Support notification that it should be running a different version.|Your instance starts the upgrade.|

You can browse the Now Support service catalog to request and self-service tasks such as scheduling an upgrade.

### Procedure

1.  Check the configuration of the **Check distribution for possible upgrade** scheduled job to view how often and when it runs.

    1.  Navigate to **System Scheduler** &gt; **Scheduled Jobs** &gt; **Scheduled Jobs**.

    2.  In the list, find the **Check distribution for possible upgrade** scheduled job.

    3.  View the **Next action** column to determine when the job next runs.

2.  Verify that the **Check distribution for possible upgrade** sys\_trigger is set properly for upgrading.

    1.  Navigate to **System Scheduler** &gt; **Scheduled Jobs** &gt; **Scheduled Jobs**.

    2.  Find and click the **Check distribution for possible upgrade** scheduled job.

    3.  Make sure that the **Trigger type** is set to **Interval**.

    4.  Make sure that the **System ID** is set to **None**.

3.  Verify that the **Check database for possible upgrade** sys\_trigger is set properly for upgrading.

    1.  Navigate to **System Scheduler** &gt; **Scheduled Jobs** &gt; **Scheduled Jobs**.

    2.  Find and click the **Check database for possible upgrade** scheduled job.

    3.  Make sure that the **Trigger type** is set to **Run at System Startup**.

4.  Schedule the upgrade in Now Support.

    1.  Log in to Now Support.

    2.  Click **Instances** in the left navigation menu.

    3.  Select **Manage Instances**.

    4.  Partners only: From the user menu, use the **Switch Company** feature to select a company.

    5.  Select the instance that you want to upgrade or patch.

    6.  In the **Actions** menu, click **Upgrade Instance**.

        The **Upgrade an Instance** Service Catalog item opens up. It is prepopulated with the instance name and available versions to which you can upgrade or patch the instance.\[Omitted image "upgrades-dashboard.png"\] Alt text: Upgrade an instance dialog

    7.  To specify a date and time for the upgrade or patch, click the calendar icon next to the **Start Date and Time** field.

    8.  Click the clock icon to select the time for the upgrade or patch.

        **Note:** Setting the time for an upgrade or patch is important. Set the upgrade or patch to start 10–15 minutes before the **Check distribution for possible upgrade** scheduled job runs. This setting allows enough time for the upgrade or patch request to update Now Support 's records about which release version your instance should be on before the **Check distribution for possible upgrade** scheduled job runs.

    9.  Click **Submit**.

        A confirmation message appears. If you do not need an entitlement, a change request is created.

5.  If applicable, request a version entitlement.

    1.  In the **Actions** column, click **Schedule**.

        If the version does require an entitlement, this screen appears:

        \[Omitted image "upgrades-schedule-with-ent.png"\] Alt text: Requires entitlement approval message

    2.  Click the calendar icon and specify a date and time at least three days in the future.

        ServiceNow entitlement managers respond to your entitlement request within three days.

        **Note:** Setting the time for an upgrade or patch is important. Set the upgrade or patch to start 10–15 minutes before the **Check distribution for possible upgrade** scheduled job runs. This setting allows enough time for the upgrade or patch request to update Now Support 's records about which release version your instance should be on before the **Check distribution for possible upgrade** scheduled job runs.

    3.  Click **Schedule**.

        A confirmation message appears. If you need an entitlement, the entitlement request number is included. Click the entitlement request number to view the request.

    4.  If you have any questions about your entitlement, comment on your entitlement request after you have submitted it.


## Phase 4 - Upgrade and validate the development instance

Track the progress of your upgrades with the Upgrade Monitor. For your first non-production instance upgrade \(your development instance\), use the Upgrade Monitor to process the skipped list of records that were not addressed in the upgrade. Then identify your update sets and perform functional testing.

### Before you begin

Role required: admin.

### About this task

\[Omitted image "progress-bar-phase-4.png"\] Alt text: Upgrade progress bar

The Upgrade Monitor helps you upgrade an individual instance. You can monitor the progress of an upgrade and resolve conflicts between the upgrade and customizations.

### Procedure

1.  Using the Upgrade Monitor, monitor the upgrade to your instance and validate that the upgrade to your development instance is complete.

2.  After the upgrade for your development instance is complete, process the skipped records list in the Upgrade Monitor.

    As you're processing the skipped list, you may merge and revert records, resolve conflicts for an individual record, and make additional customizations. These changes go into the latest version, which goes into your current update set.

3.  Identify your update sets.

    You need these update sets for your subsequent non-production instances. If there are issues that must be addressed after the upgrade, make the appropriate changes and they will go into your current update set. Collect the update sets that:

    -   Were created while reviewing the skipped updates list.
    -   Were created while changing customizations to work with the latest release.
    -   Must go live immediately after your next upgrade.
    Gathering these update sets before your upgrade expedites the process of exporting, importing, and committing them onto your other instances. After the correct update sets are identified, follow the standard process for moving and applying those update sets. Refer to System update sets for details.

4.  Before and after upgrading, conduct smoke tests on your development instance. Use your comprehensive test plan to perform functional testing.

    After upgrading, track any defects or deviations from the pre-upgrade testing results. Defect tracking can help identify root causes and create fixes. When a fix is identified, capture the fix in a single update set. The resulting update sets hold the cumulative fixes that should be applied to the production instance.

    To help automate your testing and validation on non-production instances, use the Automated Test FrameworkYou can use Automated Test Framework quick start tests and product testing suites to help you jump start your testing before and after upgrades. For a list of available tests and activation information, see Quick start tests.


## Phase 5 - If applicable: Upgrade and validate your other non-production instances, such as your test instance

After you've configured and refined your development instance, request to upgrade any other non-production instances you have, such as a test instance. Immediately after the upgrade is complete, apply the post-upgrade changes made to your development instance, including activating optional plugins, installing and upgrading applications, and applying update sets.

### Before you begin

Role required: admin.

### About this task

\[Omitted image "progress-bar-phase-5.png"\] Alt text: Upgrade progress bar

This instance naming convention assumes that you have three ServiceNow instances. If you have three instances, upgrade your instances in this order:

1.  Development
2.  Test
3.  Production

If you have more or less than three instances, or if you're using Team Development, these instance labels will be different. In general, upgrade your instances furthest from production toward your production instance.

After you have applied your development update sets to your test instance, perform the following tasks on your test instance \(and other non-production instances, if applicable\).

### Procedure

1.  Create a system clone down from your production instance.

2.  Schedule the non-production upgrade in Now Support and verify your upgrade configurations.

3.  Validate that the upgrade to your non-production instance is complete.

4.  Install any optional plugins that were installed on your development instance.

5.  Install any custom applications and post-upgrade fix scripts that you need.

6.  Install update sets.

    Use these update sets to move your initial changes into your subsequent non-production instances.

7.  Perform functional testing and monitor the performance of your instance.

    Reproduce the typical user activities that occur on your production instance. The Automated Test Framework can greatly assist you in testing your non-production instances. You can use Automated Test Framework quick start tests and product testing suites to help you jump start your testing before and after upgrades. For a list of available tests and activation information, see Quick start tests. For extra testing coverage, you can also conduct user acceptance testing \(UAT\).


## Phase 6 - Prepare to upgrade the production instance

After you have configured and refined your test environment to be a good representation of your production environment, prepare to upgrade your production instance.

### Before you begin

Role required: admin.

To ensure that all stakeholders in your company are prepared for the final production upgrade, complete the administrative planning tasks in Phase 6 of the [Upgrade planning checklist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/use/markdown/using-release-notes/upgrade-planning-checklist-rn-landing-page.md). When upgrading a production instance:

-   Obtain confirmation from IT and management that all non-production instance defects have been fixed, validated, and included in an update set.
-   Use the change management process established by your organization to track the upgrade.
-   Communicate effectively with your user community regarding changes, new features, and process updates resulting from the upgrade.
-   Negotiate a suitable upgrade time for all users of the ServiceNow system.

    For example, schedule the upgrade after hours, to minimize impact to your users. Remember to schedule the upgrade to occur 15–20 minutes before the [**Upgrade** scheduled job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/use/markdown/using-release-notes/using-rn-upgrade-phases-rn-landing-page.md) interval.

-   Allow time in your change window to run all test cases and validate that all integrations, key business functionality, and system performance are acceptable. Add a time buffer for responding to errors without breaching the change window.

### About this task

\[Omitted image "progress-bar-phase-6.png"\] Alt text: Upgrade progress bar

### Procedure

1.  Profile the performance of your instance before upgrading.

    Pre-upgrade instance validation can provide a reliable benchmark of the current operating environment and alert you to any issues that may appear after the upgrade. For example, it sometimes appears that specific functionality is broken by an upgrade. Analysis might show that the functionality did not work properly in the production instance, even before the upgrade.

    Before performing the upgrade, analyze the current operating environment. Specifically, review:

    -   Key functionality
    -   Integrations
    -   Instance performance
2.  Use the ServiceNow Performance homepage to document the performance of your instance before the upgrade.

    You will later compare and contrast this information during your post-upgrade validation and testing. Benchmarks will be different for each of your instances.

    To access the ServiceNow Performance homepage:

    1.  Log in to your instance.

    2.  From the list in the top left of the instance homepage, select **ServiceNow Performance**.

        \[Omitted image "upgrades-perf-dashboard.png"\] Alt text:

3.  On your clone, perform functional testing and monitor the performance of your instance.

    Replicate typical user behaviors that occur on your production instance. Assign a consistent core team of power users and key stakeholders to validate important functionality in the ServiceNow instance before and after upgrades.


## Phase 7 - Upgrade the production instance

After you have upgraded your development, non-production, and test instances, upgrade your production instance last. Then validate that the upgrade was complete, apply update sets and fix scripts, and perform post-upgrade user acceptance testing \(UAT\).

### Before you begin

Role required: admin.

### About this task

\[Omitted image "progress-bar-phase-7.png"\] Alt text: Upgrade progress bar

### Procedure

1.  Schedule the upgrade in Now Support.

    1.  Log in to Now Support.

    2.  Click **Instances** in the left navigation menu.

    3.  Select **Manage Instances**.

    4.  Partners only: From the user menu, use the **Switch Company** feature to select a company.

    5.  Select the instance that you want to upgrade or patch.

    6.  In the **Actions** menu, click **Upgrade Instance**.

        The **Upgrade an Instance** Service Catalog item opens up. It is prepopulated with the instance name and available versions to which you can upgrade or patch the instance.\[Omitted image "upgrades-dashboard.png"\] Alt text: Upgrade an instance dialog

    7.  To specify a date and time for the upgrade or patch, click the calendar icon next to the **Start Date and Time** field.

    8.  Click the clock icon to select the time for the upgrade or patch.

        **Note:** Setting the time for an upgrade or patch is important. Set the upgrade or patch to start 10–15 minutes before the **Check distribution for possible upgrade** scheduled job runs. This setting allows enough time for the upgrade or patch request to update Now Support 's records about which release version your instance should be on before the **Check distribution for possible upgrade** scheduled job runs.

    9.  Click **Submit**.

        A confirmation message appears. If you do not need an entitlement, a change request is created.

2.  If applicable, request a version entitlement.

    1.  In the **Actions** column, click **Schedule**.

        If the version does require an entitlement, this screen appears:

        \[Omitted image "upgrades-schedule-with-ent.png"\] Alt text: Requires entitlement approval message

    2.  Click the calendar icon and specify a date and time at least three days in the future.

        ServiceNow entitlement managers respond to your entitlement request within three days.

        **Note:** Setting the time for an upgrade or patch is important. Set the upgrade or patch to start 10–15 minutes before the **Check distribution for possible upgrade** scheduled job runs. This setting allows enough time for the upgrade or patch request to update Now Support 's records about which release version your instance should be on before the **Check distribution for possible upgrade** scheduled job runs.

    3.  Click **Schedule**.

        A confirmation message appears. If you need an entitlement, the entitlement request number is included. Click the entitlement request number to view the request.

    4.  If you have any questions about your entitlement, comment on your entitlement request after you have submitted it.

3.  Monitor the upgrade to your instance and validate that the upgrade to your production instance is complete.

    There are several methods of verifying that your upgrade is complete:

    -   Navigate to the **System Diagnostics** &gt; **Upgrade Monitor**.
    -   Navigate to **System Diagnostics** &gt; **Upgrade Log** and locate the `Notifying HI that upgrade has been completed` message.
    -   Navigate to **System Definition** &gt; **System Upgrades**. Information about all system upgrades is listed.
    -   Navigate to **System Diagnostics** &gt; **Upgrade History** and search for the most recent upgrade.
4.  Apply any update sets and post-upgrade fix scripts that you have.

5.  Validate and test your instance by conducting user acceptance testing \(UAT\).

    Performance and operating information is available in the system logs, which offer an excellent source of information for evaluating the inner workings of a ServiceNow instance. Use this information to help resolve as many errors as possible. To access the log data, navigate to **System Logs** &gt; **System Log** &gt; **Errors**.

    **Note:** Not all errors in the error log are results of your upgrade. Error messages are often present in pre-upgrade instances, and many of these messages do not affect users or performance.


