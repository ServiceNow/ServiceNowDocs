---
title: Australia Patch 10
description: The Australia Patch 10 release contains important problem fixes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/australia-patch-10.html
release: australia
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 85
breadcrumb: [Patches and hotfixes]
---

# Australia Patch 10

The Australia Patch 10 release contains important problem fixes.

-   **Australia Patch 10 was released on December 22, 2026.**
    -   Build date: 12-17-2026\_1635
    -   Build tag: glide-australia-02-11-2026\_\_patch10-12-07-2026

**Important:** For more information about how to upgrade an instance, see .

For more information about the release cycle, see the [ServiceNow Release Cycle](https://support.servicenow.com/kb_view.do?sysparm_article=KB0547244).

**Note:** This ServiceNow AI Platform® major family release is now available in ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

For a downloadable, sortable version of the fixed problems in this release, click [here](https://downloads.docs.servicenow.com/enus/australia/rn/patches/PRBs-A010.00.xlsx).

## Overview

Australia Patch 10 includes 317 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-ap10.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Australia Patch 10 includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Australia Patch 10, refer to [KB3241329](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241329).

## Changes in Australia Patch 10

-   **[Designing an escalation process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-service-management/designing-escalation-process-oncall.md)**

    Starting with Australia Patch 10, by default, the instance starts the action after it saves the source record in the database. For more information, see On-Call Scheduling system properties.

-   **[System properties for On-Call Scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-service-management/on-call-properties.md)**

    You can update the system properties if you have the On-call administrator \[sn\_on\_call\_admin\] role.

-   **[Escalation triggers and policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-service-management/work-on-escalation-trigger-rules-and-policies-in-sow.md)**

    Starting with Australia Patch 10, by default, the instance starts the action after it saves the source record in the database. For more information, see On-Call Scheduling system properties.


## Notable fixes

The following problems and their fixes are ordered by potential impact to customers, starting with the most significant fixes.

<table id="notable-fixes" class="custom-rows"><thead><tr><th class="filter">

Problem

</th><th>

Short description

</th><th>

Description

</th><th>

Steps to reproduce

</th></tr></thead><tbody><tr><td>

AI Agents \(Glide Family\)

 PRB2145123

</td><td>

Script and CRUD tools should be executable in async mode

</td><td>

 

</td><td>

1.  Change the AO-v2 code to run a script tool in async mode.
2.  Create any agent with a script tool.
3.  Execute that agent.

 Observe that the Glide code throws an error stating that the script tool can only run in async mode.

</td></tr><tr><td>

Application Navigator

 PRB2041444

 [KB3140871](https://hi.service-now.com/kb_view.do?sysparm_article=KB3140871)

</td><td>

Tooltips persist and fail to dismiss on Chromium v149+ browsers

</td><td>

For users on UI16, there are recent updates to Chromium \(specifically version 149.x\) that trigger performance issues in UI16. This causes tooltips to remain stuck on the screen after a user hovers their cursor then moves away from elements. The tooltips should disappear after the user moves the cursor off the element.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

List Filters

 PRB1994984

 [KB3156900](https://hi.service-now.com/kb_view.do?sysparm_article=KB3156900)

</td><td>

Column filters on **date/time** fields aren't working as expected on Data Visualizations when the time format is HH:mm

</td><td>

When filtering list visualizations by column filters, such as 'Actual end date', no data is filtered. Users customized the time format \(glide.sys.time\_format\) from HH:mm:ss to HH:mm.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

List Multi-Field Edit

 PRB2023568

 [KB3023547](https://hi.service-now.com/kb_view.do?sysparm_article=KB3023547)

</td><td>

The 'Detail' row won't allow a bulk list edit

</td><td>

When using bulk selection in list views where a detail row is enabled, the system displays an incorrect count of selected records during bulk update operations. This occurs when users select records using Shift + arrow keys or Shift + mouse drag. The list incorrectly counts the detail row as an additional selected record, causing the UI to show a higher number of selected rows than the actual records being updated. The update itself only applies to valid records, but the incorrect selection count leads to user confusion and count inconsistencies. Also, it can apply to more records than the ones selected based on the count number \(for example, selecting 3 and count is 6 it will update 6 records\) and in some situations users may face none or a single record updated instead. This behavior isn't customization-specific.

</td><td>

 

</td></tr><tr><td>

On-Call Scheduling

 PRB2088853

</td><td>

On-call event processing can execute before the related record exists in the database causing on-call notifications to fail

</td><td>

The assignment engine that is normally used to trigger on-call raises an event and the processing of that event has a race condition with the record triggering the on-call existing in the database. If the record hasn't made it into the database yet when the event gets processed, event processing throws an error.

</td><td>

Create a slow business rule with an order above 1000 on a table that has an active on-call trigger rule, then save a record that matches the trigger rule.

 Observe that the on-call escalation fails or goes to the previous group.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2086365

 [KB3230927](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230927)

</td><td>

After upgrading in Australia, a list with a catalog variable column fails when the variable's reference qualifier is empty or starts with 'javascript:'

</td><td>

After upgrading in Australia, lists and reports that display a 'Lookup Select Box' catalog variable as a column can fail. If the variable's reference qualifier is empty, the list reads the entire lookup table and never finishes loading. If the reference qualifier starts with 'javascript:', the list loads, but the column is blank because the lookup matches no rows.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

PAXE Record Experience

 PRB2093480

 [KB3221172](https://hi.service-now.com/kb_view.do?sysparm_article=KB3221172)

</td><td>

**Date/Time** field value can be unexpectedly modified on a record update when the user didn't change the value

</td><td>

A record's **Date/Time** field can be unexpectedly updated to the incorrect time zone when a user has a stale tab of the record opened. It changes their time zone through a user's preference, and makes changes to the existing stale tab, which has the previous **Date/Time** fields using the previous time zone.

</td><td>

Refer to the listed KB article for details.

</td></tr></tbody>
</table>## All other fixes

<table id="all-other-fixes" class="custom-rows"><thead><tr><th class="filter">

Problem

</th><th>

Short description

</th><th>

Description

</th><th>

Steps to reproduce

</th></tr></thead><tbody><tr><td>

Activity Stream

 PRB2069135

</td><td>

Rich text editor toolbar in Activity Stream Compose collapses after navigating to another record or reloading the page

</td><td>

In the Customer Service Management \(CSM\) Configurable Workspace on Australia Patch 4, the rich text editor toolbar in Activity Stream Compose doesn't stay expanded. After a user expands it, navigating to another case record or reloading the page collapses it again, even though the Rich text editor personalization setting is still enabled. The toolbar being collapsed when the page first loads is expected.

</td><td>

Provision an instance on the Australia release with the glide.ui.journal.use\_html system property set to 'true'.

 1.  Navigate to the CSM Configurable Workspace.
2.  Open any case record.
3.  Scroll to the 'Activity Stream Compose' section.

Notice that the rich text editor formatting toolbar isn't visible, and only the **Show rich text editor toolbar** button is displayed.

4.  Select **Show rich text editor toolbar**.

Notice that the formatting toolbar becomes visible.

5.  Navigate to another case record, or reload the current record.

 Actual behavior: The toolbar collapses again, even though the Rich text editor personalization setting remains enabled. Users must select **Show rich text editor toolbar** again on every record.

 Expected behavior: Once the toolbar is manually expanded, it stays expanded across records and sessions, or a supported configuration keeps it permanently expanded.

</td></tr><tr><td>

Activity Stream

 PRB2096739

</td><td>

'Post by' filter in Activity Stream shows duplicate user entries due to inconsistent keys

</td><td>

In the Customer Service Management \(CSM\) Workspace, the Post by filter in the Activity Stream lists the same user more than once. This happens because the same user's identity is resolved in different ways when the filter list is built, which makes filtering posts confusing.

</td><td>

1.  Log in to the instance.
2.  Open a Case record in the CSM Workspace.
3.  Open the Activity Stream on the Case record.
4.  Select the **Post by** filter option.

 Actual behavior: The agent's user name appears more than once in the filter list, as duplicate check box options for the same user.

 Expected behavior: A single entry appears for each agent.

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2137300

 [KB3235390](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235390)

</td><td>

Triaging legal request workflows isn't working in an off-Glide instance

</td><td>

A usecase ID is sent incorrectly to the tools when the instance is enabled for off-Glide. Instead of usecase\_id, the request of the tool contains usecase ID and also the value that's sent in usecase ID isn't the sys\_id of triage legal request workflow. It's the sys\_id of the default Virtual Agent workflow. This used to work when the instance is on-Glide and stopped working when enabled for off-Glide.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Analytics and Reporting Solutions for IT Service Management

 PRB2085646

</td><td>

In Performance Analytics \(PA\), the PA Forecast Job Schedule job can consume excessive memory and contribute to application node out-of-memory \(OOM\) restarts on large instances

</td><td>

While the job runs, heap usage grows steadily, transactions run long, and SQL activity increases until the database connection pool is exhausted. Response times then degrade, and application nodes can become unstable. This happens because the job keeps every target's trained model in memory at the same time.

</td><td>

1.  Create about 50 to 100 forecast-enabled indicators, each with a breakdown that contains a few elements, and give each resulting target at least one year of daily historical scores.
2.  Start the node with a small heap \(for example, '-Xmx512m' or '-Xmx256m'\).
3.  Run the PA Forecast Job Schedule job.

 Observe that the node runs out of memory and crashes, with far less data than a large instance needs.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2079204

</td><td>

Client-side log shipping to the server doesn't support wildcard channel names

</td><td>

Client-side Asynchronous Message Bus \(AMB\) logging can be enabled only for exact channel names. Channels that include a per-user suffix \(for example, the Agent Inbox channels\) can't be captured with a single pattern, so each agent's channel must be listed individually.

</td><td>

1.  In the sys\_user\_preference table, set glide.amb.client.log.level to 'debug'.
2.  Navigate to the sys\_properties table and set these system properties:
    -   glide.​amb.​client.​batch.​logging.​enabled set to 'true'
    -   glide.​amb.​client.​batch.​logging.​channels set to 'awa/inbox\_work\_item/\*'
    -   glide.​amb.​client.​batch.​logging.​start​Time set to the current time, in the format 'YYYY-MM-DD HH:MM:SS'

 Expected behavior: Client-side logs are shipped for every agent's channel.

 Actual behavior: Nothing is shipped, because only exact channel names match.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2126740

</td><td>

Record-watcher processor is not flood-mitigation eligible on AWA instances, so noisy channels can delay Agent Inbox

</td><td>

On instances with AWA installed, a single high-volume channel, such as a scheduled job updating every record in a table, can flood AMB and delay AWA and other deliveries. This causes Agent Inbox delays. AMB has flood mitigation for this, and it's on by default, but no processor is eligible for it in a base instance, so it doesn't protect these instances.

</td><td>

1.  On an instance with AWA installed, check com.​glide.​amb.​flood\_​mitigation.​processor\_​ids.​

Observe that it's empty.

2.  Run a high-volume update on a table, such as a job updating every record, while agents are active.

 Observe that AWA and Agent Inbox deliveries delayed, with no flood mitigation applied to the record-watcher processor.

</td></tr><tr><td>

Authentication Factors

 PRB2137945

</td><td>

There's high semaphore queue depth on nodes although there are free available semaphores

</td><td>

Sometimes, users report slowness for their user sessions due to high semaphore queue depth on the default queue although there were free available semaphores on the node during the same time. This is a scenario where all 16 default semaphores were free in the same snapshot, so the instance capacity isn't the cause. The user session most likely kept a session sync slot from a request that had already finished.

</td><td>

 

</td></tr><tr><td>

Authentication

 PRB2084357

</td><td>

The **View Identity Center** button on the User Profile page doesn't open the Identity Center page for non-admin users

</td><td>

On the User Profile page, selecting the **View Identity Center** button doesn't open the Identity Center page for non-admin users. The link displays correctly, but the user stays on the User Profile page with no error message. Admin users aren't affected.

</td><td>

1.  Log in to the instance as a non-admin user.
2.  Select the logged-in user's display name in the top navigation bar.
3.  Select **Profile** from the drop-down list.
4.  On the 'User Profile' page, select the **View Identity Center** button.

 Expected behavior: Selecting**View Identity Center** opens the 'Identity Center' page.

 Actual behavior: The 'Identity Center' page doesn't open, and the user stays on the 'User Profile' page with no navigation or error message.

</td></tr><tr><td>

Authentication

 PRB2112888

</td><td>

Guest session expires after 30 minutes

</td><td>

The conversation has an error that the user isn't authorized.

</td><td>

1.  In incognito mode, navigate to /CSP.
2.  Start a conversation.
3.  Intermittently send a message in the conversation for 30 minutes \(for example, every five minutes\).

 Expected behavior: An active guest session doesn't expire.

 Actual behavior: After 30 minutes, the conversation has an error that the user isn't authorized.

</td></tr><tr><td>

Automated Test Framework \(ATF\)

 PRB2080630

</td><td>

Automated Test Framework \(ATF\) code coverage processing job consumes all scheduled workers

</td><td>

When a large volume of ATF test suites runs concurrently and creates millions of sys\_atf\_code\_coverage records, the ATFCodeCoverageProcessingJob job gradually occupies every scheduled worker. Other scheduled jobs can't run while the scheduler is consumed.

</td><td>

Run a large volume of ATF test suites concurrently, creating millions of sys\_atf\_code\_coverage records.

 Observe that over time, the scheduler becomes completely consumed by ATFCodeCoverageProcessingJob.

</td></tr><tr><td>

Automated Test Framework \(ATF\)

 PRB2116134

</td><td>

Table names are truncated in sys\_atf\_code\_coverage

</td><td>

There's a NullPointerException and the job dies not processing records.

</td><td>

1.  Add a table name to sys\_atf\_code\_coverage \(or run a test that uses a script table with a table name over 40 characters\).
2.  Execute ATFCodeCoverageProcessingJob as a sys\_trigger.

 Expected behavior: The code coverage record is processed.

 Actual behavior: There's a NullPointerException and the job dies not processing records.

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2073519

</td><td>

The choice type field breaks in the native UI of HR template

</td><td>

When the user creates a custom field on the HR Case table, the field shows in the sn\_hr\_core\_ case\_total\_rewards table records as expected. However, in the native UI of the HR template, the field appears broken.

</td><td>

1.  Log in to an instance.
2.  Open the sys\_dictionary table.
3.  Search for a choice type field in the column table.
4.  Navigate to sn\_hr\_core\_template.
5.  Select an HR template.
6.  Remain in new UI.
7.  Select **Add Field**.
8.  Search for the same choice type field.

 Observe that the field appears broken. The same field appears as expected in the classic UI.

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2144840

</td><td>

Global script includes HRRAGUtils / HRRAGUtilsSNC are required by the HR case resolution pipeline

</td><td>

The HR case resolution pipeline calls global.HRRAGUtils to impersonate the user whose KB access is checked. Scoped apps can't use GlideImpersonate, so the helper must live in the global scope. It's not checked in anywhere, so resolve\(\) and retrieve\(\) fail at the impersonation step on any instance that doesn't already have it.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2141063

</td><td>

Migrate notification\_follow\_widget \(Jelly Form\) in Glide

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2141064

</td><td>

Migrate **Edit** personal filters

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2141066

</td><td>

Migrate 'Preview' email

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Cloud Encryption

 PRB2087320

</td><td>

Uncaught exceptions in a post-clone cleanup script can leave the target instance in an inconsistent state

</td><td>

After a clone, the dare\_key\_metadata table on the target instance can contain records copied from the source instance, even though the table is excluded from cloning. These records cause hash-based message authentication code \(HMAC\) key mismatch exceptions when the post-clone cleanup script that creates the key metadata entry runs. The exception isn't caught, so the remaining post-clone cleanup scripts don't run, and the target instance is left in an inconsistent state.

</td><td>

1.  Create the com.glide.dare\_key\_mgmt.is\_dev system property and set it to 'true'.
2.  Provision an instance with the Cloud Encryption plugin installed.

Notice that the dare\_key\_metadata table contains one record.

3.  Export the XML record for this key.
4.  In the exported XML, update the sys\_id, key\_alias, db\_instance, and file name.
5.  Import the modified XML into the instance.
6.  Run the script portion of the clone\_​cleanup\_​script\_​&lt;sys\_​id&gt;​.​xml post-clone cleanup script.

 Observe that uncaught HMAC exceptions are thrown.

</td></tr><tr><td>

Code Signing

 PRB2107923

</td><td>

sys\_restricted\_caller\_access records aren't code signed in continuous integration \(CI\) builds

</td><td>

Restricted caller access \(RCA\) records in an app aren't code signed during the build, so the app artifact contains no Key Management Framework \(KMF\) signature records for them. As a result, generated RCA records are created in the 'Requested' state, which blocks access to the cross-scope privileges they define.

</td><td>

 

</td></tr><tr><td>

Cost Management

 PRB2077395

</td><td>

'TO' expense lines are missing task and asset after GlideRecordSecure change in Expense​Management​Utils.​fetch​Values\(\)​

</td><td>

A change was made to GlideRecord to GlideRecordSecure in Expense​Management​Utils.​fetch​Values\(\)​ that introduced an unhandled null dot-walk in the task branch. In Lines 87 and 93 of fetchValues\(\): asset = gr.cmdb\_ci.asset; cost\_center = gr.cmdb\_ci.cost\_center; GlideRecord returns an empty GlideElement for empty reference fields does dot-walking safely returns empty. GlideRecordSecure returns null and dot-walking throws a RhinoEcmaError. The 'TO' line tasks \(alm\_transfer\_order\_line\_task\) don't have cmdb\_ci populated. When fetchValues\(\) runs for a 'TO' line task source, gr.cmdb\_ci is null and gr.cmdb\_ci.asset throws: 'RhinoEcmaError: Cannot read property 'asset' from null'. This crashes the function before it returns task = gr.sys\_id. Calling the 'Set source allocation fields' business rule \(BR\) never gets the task set on the expense line. The downstream BR 'Set Asset value from task or CI' then skips because its condition requires the task to be non-nil. As a result, the asset is never populated.

</td><td>

1.  Open any instance with Hardware Asset Management installed.
2.  Ensure that an active 'Transfer Order' rate card exists with use\_time\_worked=false.
3.  Create a transfer order with a 'TO' line and 'TO' line task.
4.  Navigate to the 'TO' line task and use 'Record Time' to log time worked.
5.  Close the 'TO' Line Task \(state = Closed Complete\).
6.  Check fm\_expense\_line record created for the task.

Notice that **Task** and **Asset** fields are empty.

7.  Check syslog for 'Cannot read property 'asset' from null' on ExpenseManagementUtils fetchValues line 87.

 Expected behavior: The expense line has the task = the closed 'TO' line task, asset = the 'TO' line's asset.

 Actual behavior: The expense line has an empty task and an empty asset due to a null dot-walk crash.

</td></tr><tr><td>

CRM Escalation Framework

 PRB2115153

</td><td>

EscalationAjax returns account team members and active escalation IDs without a record-level access check

</td><td>

In EscalationAjax, the client-callable methods getAccountTeamMembers and getCurrentActiveEscalation only check a role, then query with a plain GlideRecord. A user can get the team members of an account, or the escalation sys\_id of a case, that they cannot read.

</td><td>

1.  Log in as a user with only sn\_​customerservice.​escalation\_​requester.​
2.  Open any classic page \(for example, sn\_​customerservice\_​escalation\_​list.​do\)​.​
3.  To check that the user can't read an account, open customer\_​account.​do?​sys\_​id=​&lt;account&gt;​ or /​api/​now/​table/​customer\_​account/​&lt;account&gt;​.​

Observe that it can't be found.

4.  In the browser console, run the getAccountTeamMembers method.
5.  Repeat as a user with only sn\_​customerservice.​deescalation\_​requester,​ with sysparm\_​name=​get​Current​Active​Escalation and a case sys\_id.

 Observe that the call returns the account's team member sys\_ids and the case's active escalation ID, although the user cannot read either record. No data should be returned for records the user can't read.

</td></tr><tr><td>

Customer Access Management

 PRB2114817

</td><td>

Consumers with no consumer profile \(no csm\_consumer row\) can read an unrelated B2B case through the case related-party check

</td><td>

A user with the roles sn\_customerservice.consumer and sn\_​customerservice.​case\_​authorized\_​consumer,​ but no csm\_consumer profile, can read a B2B case they are not related to. A user can have this configuration after a failed import, a deleted profile, or a manual user setup.

</td><td>

 

</td></tr><tr><td>

Customer Service Core

 PRB2111692

</td><td>

customer\_contact and customer\_account are created without parent tables \(sys\_user, core\_company\) and in the Sales and Service API Core scope instead of Global

</td><td>

The customer\_contact and customer\_account tables are created without their correct parent tables \(sys\_user and core\_company respectively\). This occurs intermittently during installation of the conditional Customer Service Base Entities \(com.snc.cs\_base\) content on the Sales and Service API Core \(sn\_tmt\_core\) plugin, because the order of the conditional plugin content is unreliable. The tables are created in the Sales and Service API Core scope instead of Global and lack inherited fields, which breaks relationships for processes that rely on them, including order processing.

</td><td>

1.  Provision an instance with the Sales and Service API Core \(sn\_tmt\_core\) plugin installed in an instance where the Customer Service plugin loads after it. Customer Service installs Customer Service Base Entities \(com.snc.cs\_base\) as conditional content.
2.  Open the Dictionary \(sys\_db\_object\) record for customer\_contact.

Observe that 'extends table' is empty or does not show sys\_user, and that the table resides in Sales and Service API Core instead of Global.

3.  Open the Dictionary \(sys\_db\_object\) record for customer\_account.

Observe that 'extends table' is empty or does not show core\_company, and that the table resides in Sales and Service API Core instead of Global.

4.  The issue is intermittent because the order of the conditional plugin content is unreliable.

</td></tr><tr><td>

Customer Service Management Workspace

 PRB1991813

 [KB3022171](https://hi.service-now.com/kb_view.do?sysparm_article=KB3022171)

</td><td>

Some workspaces don't show the translate option in the activity stream

</td><td>

When Dynamic Translation is applied to a table, the translate option doesn't appear in the activity stream and emails in some workspaces. The option appears as expected in Service Operations Workspace and UI16.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Customer Service Management Workspace

 PRB2120086

</td><td>

The 'Summarize' icon is missing on the work order task page in the CSM/FSM Configurable Workspace

</td><td>

On a work order task opened in the CSM/FSM Configurable Workspace, the 'Summarize' icon isn't visible to the wm\_agent user. For admin, 'Case insights' appears where the 'Summarize' icon should be.

</td><td>

1.  Make sure the WOT summarization skill is active and displayed on the work order task page.
2.  Log in as a user with the wm\_agent role.
3.  Open a work order task in the CSM/FSM Configurable Workspace.

Notice that the **Summarize** icon isn't shown.

4.  Log in as an admin.
5.  Open the same work order task.

 Expected behavior: The**Summarize** icon is shown.

 Actual behavior: 'Case insights' appears instead of the**Summarize** icon.

</td></tr><tr><td>

Database Views

 PRB2103267

</td><td>

The database view joining a data-separated and a process-separated table applies one domain mode to all tables

</td><td>

The added row is only visible for ACME, when it should be visible for TOP and ACME.

</td><td>

1.  Open a domain separated instance on an Australia release or later.
2.  Install Performance Analytics - Domain Support \(com.snc.pa.domain\_support\).
3.  Switch the domain to TOP.
4.  Create an SLA Definition \(contract\_sla\) on Incident, with the condition Priority = 1.
5.  Switch the domain to a child of TOP \(for example, ACME\).
6.  Create a Priority 1 incident.

Observe a task\_sla is attached in ACME.

7.  Create a database view with the following:
    -   task\_sla
    -   Prefix: tsla
    -   Order: 100
    -   contract\_sla
    -   Prefix: sla
    -   Order: 200
    -   Clause: tsla\_sla = sla\_sys\_id
8.  Open the view list in TOP and in ACME.

 Expected behavior: The newly added row is visible for both TOP and ACME.

 Actual behavior: The newly added row is only visible for ACME.

</td></tr><tr><td>

Data Discovery

 PRB2118566

</td><td>

The multi-select drop-down list for columns automatically closes and doesn't filter

</td><td>

The list shouldn't automatically close when an entry is selected. Also, it should filter results based on search term.

</td><td>

1.  Navigate to **All** &gt; **Data Discovery** &gt; **Policy**.
2.  In the multi-select drop-down list for columns, select an entry.

Observe that the list automatically closes.

3.  Search for a column.

 Observe that the list isn't filtered and the matching entry is just highlighted. The user needs to scroll the whole list to check where the entry is highlighted.

</td></tr><tr><td>

Data Discovery

 PRB2118620

</td><td>

The child table list doesn't refresh after a table is added or removed

</td><td>

The added or removed table isn't reflected. The user needs to manually refresh the list or page to view the child tables.

</td><td>

1.  Navigate to **All** &gt; **Data Discovery** &gt; **Granular configurations**.
2.  Create a new configuration.
3.  Add or remove a child table.

 Observe that the child table list isn't auto refreshed.

</td></tr><tr><td>

Data Discovery

 PRB2144794

</td><td>

Component property metadata has the 'translatable: true' flag for nine strings that are marked as JSON\_LITERAL at the macroponent level

</td><td>

This issue affects the macroponents 'Default', 'Discovery findings', 'Discovery graph default', 'Overview Default', 'Record default', and 'Test data pattern button'.

</td><td>

1.  Provision an instance with sn\_data\_discovery installed.
2.  Open the macroponents.

 Observe that the type is JSON\_LITERAL and not TRANSLATION\_LITERAL. According to component metadata, these values should be translatable.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB1999133

</td><td>

Data Anonymization during a clone isn't triggered

</td><td>

Add the 'Apply Data Privacy Policies' cleanup script to the System Clone profile.

</td><td>

Create a data anonymization policy \(with the cloning toggle in policy = true\).

 Users expect the job scheduling time to align with the cloning time, but the policy doesn't trigger on a target instance post-cloning.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2025404

</td><td>

The DataPrivacyCacheManager cache refresh holds a preferences lock and waits on ReplicationAdvisor, causing the instance to hang in Glide.init

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2156266

</td><td>

A licensing check for using Named Entity Recognition \(NER\) with Now Assist isn't working due to a code issue

</td><td>

The licensing check for using NER with Now Assist isn't working because of a code issue, so the license check doesn't correctly gate NER usage with Now Assist.

</td><td>

1.  Navigate to the classic UI, Privacy, Advanced Configuration.
2.  Try to add an NER data pattern.

 Expected behavior: Adding NER shouldn't work without the required license.

 Actual behavior: The licensing check isn't working due to a code issue, so the NER pattern can be added.

</td></tr><tr><td>

Data Privacy

 PRB2097922

</td><td>

Users with the role data\_discovery\_admin role can't see the **Delete** button on data patten on UIB

</td><td>

Users can access the button with the sn\_​data\_​discovery.​data\_​discovery\_​admin role.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2105593

</td><td>

Users with the now\_assist\_data\_privacy\_admin role can't create or edit policies

</td><td>

 

</td><td>

1.  Log in as a user with the role now\_assist\_data\_privacy\_admin.
2.  Try to create a policy \(or edit an existing Now Assist policy\).

 Observe that the user can't create or edit the policy.

</td></tr><tr><td>

Data Privacy

 PRB2118633

</td><td>

The multi-select drop-down list for child tables automatically closes and doesn't filter

</td><td>

The list shouldn't automatically close when an entry is selected. Also, it should filter results based on search term.

</td><td>

1.  Navigate to **All** &gt; **Data Privacy** &gt; **Anonymization** &gt; **New policy** &gt; **Data class policy**or **Real time policy**.
2.  In the multi-select drop-down list for child tables, select an entry.

Observe that the list automatically closes.

3.  Search for a column.

 Observe that the list isn't filtered and the matching entry is just highlighted. The user needs to scroll the whole list to check where the entry is highlighted.

</td></tr><tr><td>

Data Privacy

 PRB2118709

</td><td>

Table column is updated in the dp\_real\_time\_technique table for the tokenization policy

</td><td>

The user can modify the tokenization policy config, and it makes the data inconsistent on privacy tables. For the same policy, the config table and the dp\_real\_time\_technique table can show different data.

</td><td>

1.  Edit an active policy.
2.  Remove the current table and column selected.
3.  Add a different pair.
4.  Save.

 Observe that it throws an error that says for active policy, removal is not supported. However, the dp\_real\_time\_technique table, which stores the child table info, is updated. It removed the existing entry and added the new entry.

</td></tr><tr><td>

Data Privacy

 PRB2118718

</td><td>

There are various cosmetic issues and UI/button action issues in the tokenization UX

</td><td>

These issues affect the UI on select child tables, the 'Data pattern' page, the **Export** button, the 'Policy configuration' link, the tokenization policy creation page, and more.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2118748

</td><td>

Triggering de-tokenization jobs isn't allowed for privacy admins, but they're allowed to create the record

</td><td>

After de-activating a policy, a dp\_job record is created for the de-tokenization job. Users with the dp\_admin role can create and deactivate the policy, but they can't trigger the job to de-tokenize the data.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2124794

</td><td>

A truncated sys\_ux\_client\_script update file in sn\_dp\_store\_app 9.1.1 is skipped during upgrade

</td><td>

The sn\_dp\_store\_app application ships a truncated update file for a sys\_ux\_client\_script record, and XML parsers report 'Premature end of file' for it. During an upgrade, the file is logged as 'Invalid update content' and skipped, so its record isn't created.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2129622

</td><td>

Channel-based real-time anonymization \(RTA\) policies can't be published in the Data Privacy store app

</td><td>

When a channel admin publishes a channel-based RTA policy in the Data Privacy store app, the policy isn't published and the error 'Alert level: critical. There is already another active record with the same data channel' appears.

</td><td>

Provision an instance with the Data Privacy family plugin and store app installed.

 1.  Log in as a channel admin user.
2.  Navigate to **All** &gt; **Data Privacy** &gt; **Anonymization**.
3.  Create a channel-based RTA policy for the 'data kit' channel.
4.  Select **Publish**.

 Observe that the error 'Alert level: critical. There is already another active record with the same data channel' appears.

</td></tr><tr><td>

Data Privacy

 PRB2144719

</td><td>

Component property metadata has the 'translatable: true' flag for 16 strings that are marked as JSON\_LITERAL at the macroponent level

</td><td>

This issue affects the macroponents 'Alert &amp; Blocking drill down', 'Anonymization drill down', 'BlankPage', 'Default', and 'Home default'.

</td><td>

1.  Provision an instance with sn\_dp\_store\_app installed.
2.  Open the macroponents.

 Observe that the type is JSON\_LITERAL and not TRANSLATION\_LITERAL. According to component metadata, these values should be translatable.

</td></tr><tr><td>

Developer Sandboxes

 PRB2016798

</td><td>

Concurrent Git operations in different Developer Sandboxes \(DSBs\) on the same sys\_repo\_config record fail because of the shared sys\_padlock table

</td><td>

When a Git operation runs against a sys\_repo\_config record in one DSB, Git operations against the same record in other DSBs fail with the error 'The current action cannot be performed while other users are working on the repository. Try again later.' Applying remote changes, switching branches, or importing from source control in one DSB blocks those operations in every other DSB, even for a different repository. This occurs because the sys\_padlock table is shared across DSBs.

</td><td>

1.  In the base instance, create a sys\_repo\_config record that points to a remote repository.
2.  Provision two DSBs \(DSB-A and DSB-B\) on that base instance so both inherit the sys\_repo\_config record.
3.  In DSB-A, start a Git operation against that repository \(for example, switch branches or commit changes\).
4.  Before the operation in DSB-A releases its lock, attempt any Git operation against the same sys\_repo\_config record in DSB-B.

 Expected behavior: Each DSB holds its own lock, and Git operations across DSBs run in parallel.

 Actual behavior: The operation in DSB-B fails with the error 'The current action cannot be performed while other users are working on the repository. Try again later.'.

</td></tr><tr><td>

Developer Sandboxes

 PRB2113436

 [KB3230887](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230887)

</td><td>

Dev Sandbox \(DSB\) startup page pre-render causes an OutOfMemoryError during node boot, and the instance enters a restart loop

</td><td>

Dev Sandbox nodes may fail to start normally on certain builds. Affected nodes repeatedly run out of memory during startup, with errors such as 'java.lang.OutOfMemoryError: GC overhead limit exceeded' in the node logs. The error occurs when the DSB pre‑render hook renders the default 'sys\_script' page at startup, which triggers an unbounded catalog query that loads millions of rows into memory. The node may restart repeatedly, take several minutes to complete booting, and may perform poorly or become unavailable.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Developer Sandboxes

 PRB2115597

</td><td>

Preserve sandbox through upgrades

</td><td>

For every upgrade, sandbox update sets are imported, then the sandbox is destroyed and recreated. As a result, data that is not tracked in update sets is lost.

</td><td>

1.  Create sandboxes.
2.  In each sandbox, make updates to a business rule or something that is tracked in an update set.
3.  Assign a new WAR version to the instance.
4.  Trigger the upgrade via the Upgrade Monitor.

 Expected behavior: Each sandbox update sets are imported, and the sandbox is running. All data from before the upgrade exists on the sandbox.

 Actual behavior: Each sandbox update sets are imported to Retrieved Update Sets, and sandboxes are recreated and running.

</td></tr><tr><td>

Discovery

 PRB2070650

 [KB3222881](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222881)

</td><td>

There's an error: 'Error: EFError: key is required and must be a non-empty string'

</td><td>

During a ECC Queue run, some see an error: 'Error: EFError: key is required and must be a non-empty string. 'Stack: at sys\_script\_include. e9bf4664c5726 e50f8779e43784f9024 .script:22 \(EFError\) at sys\_​script\_​include.​58ff82a4c5726e50f8779e43784f9015.​script:​65 \(buildError\)...'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Discovery

 PRB2142107

</td><td>

Discovery sensor content startup tests fail with connection errors

</td><td>

During startup, the discovery sensor content tests fail to activate plugins and enable JavaScript code coverage tracking because of connection errors. Plugin activation fails with the message 'The server localhost failed to respond'.

</td><td>

 

</td></tr><tr><td>

Document Management Services

 PRB2033668

</td><td>

The 'Document Display' component displays different message button tooltips

</td><td>

The **Now Assist** button also displays the 'Download' tooltip. The **Download** button displays the 'Zoom in' tooltip. The **Zoom In** button has no tooltip.

</td><td>

 

</td></tr><tr><td>

Email Notifications

 PRB2113720

</td><td>

'Multiple Modules' attachment EFC isn't supported

</td><td>

When a table's attachment encryption uses Multiple Modules, the email client leaves its attachments exactly as they are. It doesn't decrypt or encrypt them, and it logs that multiple modules are not supported. A single module works as expected.

</td><td>

1.  Provision an instance with the com.​glide.​field.​encryption.​enterprise plugin installed.
2.  Log in as an admin user.
3.  Elevate the role to security\_admin.
4.  Create a 'Field Encryption Module' \(sys\_kmf\_crypto\_module\).
5.  Complete the 'Crypto specification' and generate a key.
6.  Create a MAP to provide access to the admin role.
7.  Create an 'Encryption Field Configuration' \(sys\_​platform\_​encryption\_​configuration\)​ on the incident table, with Type=Attachment and Method=Multiple Modules.
8.  Navigate to Service Operations Workspace.
9.  Open an incident record.
10. Add an attachment to the incident record.
11. Check that it's encrypted.
12. Open the Seismic email client composer.
13. Add an attachment from the target record.
14. Send the email.

 Expected behavior: The end user receives a decrypted, readable attachment.

 Actual behavior: The end user receives an encrypted attachment.

</td></tr><tr><td>

Feature Flag Platform

 PRB2150593

</td><td>

Store app feature flag declarations are missing from the declarations index, and a deleted Feature Flag Sync trigger is never recreated

</td><td>

For a store app with no UI content, a string or integer feature flag set back to its base value shows Rolling Out instead of Rolled Back. If the Feature Flag Sync record in sys\_trigger is deleted \(for example, by a script, clone, or restore\), it's never recreated. The instance then stops polling the central feature flag service, so it stops receiving new flag values, including flags the central service turns off.

</td><td>

 

</td></tr><tr><td>

Feature Flag Platform

 PRB2152536

</td><td>

Full-instance cache flushes clear feature\_flag\_cache and cause a surge of feature\_flag\_config database queries

</td><td>

A full-instance cache flush \(for example, opening cache.do, saving a sys\_properties record not marked ignore\_cache, or creating or deleting a table\) clears feature\_flag\_cache. Every thread reading a frequently used flag on every node then queries feature\_flag\_config at the same time, causing a cache stampede.

</td><td>

Provision an instance with the glide.feature\_flag.enabled system property set to true at startup and at least one record in feature\_flag\_config.

 1.  Check feature\_flag\_cache in the xmlstats cache metrics \(KB0550368\) on two nodes.

Notice that feature\_flag\_cache has entries.

2.  Flush all caches by opening cache.do or running gs.cacheFlush\(\) from a background script. Saving a sys\_properties record whose ignore\_cache is false, or creating or deleting a table, does the same.
3.  Check feature\_flag\_cache in the xmlstats cache metrics again on both nodes.

 Expected behavior: The feature\_flag\_cache keeps its entries. Only a change to a feature\_flag\_config record evicts that flag's entry, on every node.

 Actual behavior: The feature\_flag\_cache is empty on both nodes. The next read of each flag on each node queries feature\_flag\_config, and concurrent readers of the same flag each run that query.

</td></tr><tr><td>

Field Normalization

 PRB2022934

</td><td>

FieldNormalizationEngine allows re-entrant calls to Configurations.loadFromDB\(\) during **GlideVar** field initialization, causing excessive heap pressure and potential out-of-memory \(OOM\) errors

</td><td>

When a query runs on a table that has Field Normalization rules, loading the rules can repeatedly trigger itself on the same thread if transform records have GlideVar-typed fields. Each repeated load uses more memory, so a thread that already holds a large result set can fail with an OutOfMemoryError.

</td><td>

1.  **Configure** Field Normalization rules on a table \(for example, cmdb\_ci\).
2.  Ensure that transform records with GlideVar-typed fields exist.
3.  Query the table from a script that already holds a large amount of memory \(for example, a large result set stored in an array\).

 Observe that loading the Field Normalization rules repeatedly triggers itself, with each nested load using more memory, until the thread fails with an OutOfMemoryError.

</td></tr><tr><td>

Flow Engine

 PRB2082553

 [KB3234758](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234758)

</td><td>

A session isn't restored to the original session when an error occurs while a flow sets up its run-as session

</td><td>

When a flow runs as a different user \(for example, Proactive Case Auto Resolution\) and an error occurs while that session is set up, the original session isn't restored. In the logs, the error can appear as 'Attempted to add deny-listed role: \[&lt;sys\_id&gt;\]'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Flow Engine

 PRB2121357

 [KB3239831](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239831)

</td><td>

Flow engine fails the flow with a unique-key violation on sys\_flow\_report\_value when a REST step inside nested loops returns a non-zero status that the flow is designed to tolerate

</td><td>

A REST step that returns 404 and is deliberately tolerated inside a For Each → Do-until loop makes the engine insert the same row into sys\_flow\_report\_value twice. The unique index rejects it, the failed reporting write is treated as a flow error, and the whole flow fails.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

GlideLens

 PRB2142764

</td><td>

Turn on enhanced logging of API requests to the node log

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

GRC Platform Plugins

 PRB2069711

</td><td>

Policy text imported from DOCX files in Compliance Workspace creates knowledge base \(KB\) articles that don't reflow on mobile devices

</td><td>

When policy text is imported from a DOCX file in Compliance Workspace, the generated KB article uses fixed-width awpage containers that hide overflowing content. On mobile devices, the content doesn't reflow to the screen width, so parts of it extend past the visible area and can't be accessed.

</td><td>

Provision an instance with Compliance Workspace installed.

 1.  Navigate to Compliance Workspace.
2.  Create a policy record.
3.  Navigate to the 'Policy Text' tab.
4.  Select **Import policy text**.
5.  Upload a DOCX file.
6.  Save the policy.
7.  Wait for the associated KB article to generate.
8.  Open the generated KB article.
9.  Select the **&lt;&gt;** icon to open the article body source.

Notice that the generated HTML contains awpage containers styled to hide overflowing content.

10. Open the KB article in a mobile viewport \(for example, Samsung Galaxy S20 Ultra\).

 Expected behavior: Policy content generated from DOCX imports remains accessible on mobile devices, either through responsive rendering or supported scrolling.

 Actual behavior: The generated KB article uses fixed page dimensions and doesn't reflow, so content extends beyond the visible area and can't be accessed.

</td></tr><tr><td>

Horizon Component Library

 PRB2019006

</td><td>

Memory leak issue with the now-icon event handler

</td><td>

After opening and closing many tabs in the Service Operations Workspace \(SOW\) List page, the memory grows by 70 to 80MB.

</td><td>

1.  Open the SOW List page.
2.  Open ten tabs and close all of them.
3.  Re-open the same tabs and close all of them.
4.  Open Dev Tools.
5.  Navigate to **Memory** &gt; **Take a heap snapshot**.

 Notice that the memory grows by 70 to 80MB.

</td></tr><tr><td>

HR Service Delivery

 PRB2093101

</td><td>

Survey assessment records for the HR Request Satisfaction Survey metric type don't automatically move to the 'Cancelled' state

</td><td>

Expired assessment instances for the HR Request Satisfaction Survey metric type stay open after their due date, even though the base instance Cancel Expired Assessments scheduled job is active.

</td><td>

1.  Navigate to the asmt\_assessment\_instance list and apply these filters:

    -   Metric type name starts with 'HR Request satisfaction survey'
    -   Due date before today
    -   State is ready or wip
    -   Evaluation method isn't attestation\_v2, risk\_assessment, or vdr\_risk\_asmt
Notice that the list contains expired HR Request Satisfaction Survey records.

2.  Navigate to 'Scripts - Background' and run the code of the base instance Cancel Expired Assessments scheduled job \(sys\_trigger\).

 Observe that the records don't transition to the 'Cancelled' state.

</td></tr><tr><td>

Identity

 PRB2142142

</td><td>

Agent Passport MVP issuance in Glide

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Integration Authentication

 PRB2153302

</td><td>

On Australia Patch 7 and later, the registered\_integration session attribute is skipped during session portability and logged

</td><td>

On Australia Patch 7 and later, session portability skips the registered\_integration session attribute, so the attribute isn't carried in the session when it moves between nodes. Each skip writes an information row to the system log with the message 'Skipping non-portable session attribute...', which mainly increases log volume.

</td><td>

 

</td></tr><tr><td>

Internationalization Features

 PRB2096468

</td><td>

Translated messages can display the literal text KNOWN\_TO\_NOT\_EXIST instead of a translation

</td><td>

When a translation for a message has already been cached as not existing, the system returns the literal string KNOWN\_TO\_NOT\_EXIST as the translation.

</td><td>

 

</td></tr><tr><td>

Knowledge Management

 PRB2097505

</td><td>

Record watcher increases the view count of a knowledge article each time it refreshes the article's content

</td><td>

When a draft knowledge article is edited, the record watcher refreshes the article content, and each refresh is counted as a new view. As a result, the article's view count increases with every edit, even though the page isn't reloaded.

</td><td>

1.  Open any draft article in the KC form list view.

Notice the view count on the article.

2.  Select **Edit**.
3.  Make some changes to the content or fields.
4.  Switch to the tab that shows the article.

 Expected behavior: The content refreshes while the form fields are editable, and the view count doesn't increase.

 Actual behavior: The view count increases several times without the page being refreshed.

</td></tr><tr><td>

Knowledge Management

 PRB2105627

</td><td>

Article Optimization recommendations count decreases after an article is checked out

</td><td>

After a knowledge article is checked out in Knowledge Center Workspace, some Article Optimization recommendations disappear and the count decreases. This affects recommendations from the 'Image alt tags' scan, because the checked-out copy's images aren't matched to the earlier scan results.

</td><td>

Provision a base instance.

 1.  Navigate to Knowledge Center Workspace.
2.  Select **View All Top issues** in the 'Article Optimization' widget.
3.  Select any knowledge article listed for any issue.
4.  Open the article.

Notice the total number of Article Optimization recommendations.

5.  Select **Checkout**.

 Observe that the count of Article Optimization recommendations has decreased.

</td></tr><tr><td>

Knowledge Management

 PRB2113023

</td><td>

The **Perform AQI** button is missing

</td><td>

The button appears on the UI16 form. It doesn't appear on the SOW Knowledge page, even when the same record is opened.

</td><td>

1.  Add an AQI checklist to a knowledge base article \(if none have any associated\).
2.  Navigate to Knowledge Center.
3.  Open a published article that is from the knowledge base with AQI enabled.
4.  Select **Edit**.

 Observe that no **Perform AQI** action is available on the editor page.

</td></tr><tr><td>

MetricBase

 PRB2088627

 [KB3222781](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222781)

</td><td>

Users with the mbplus\_reader role can't read data from MetricBase Raptor tables

</td><td>

MetricBase Raptor tables grant access control list \(ACL\) access only to the clotho\_admin role. Users with the mbplus\_reader or mbplus\_writer role can't read or write to these tables. Digital End-user Experience \(DEX\) users \(for example, users with the sn\_dex.user role, which inherits mbplus\_reader\) can't view Raptor table data, and the query fails with a GlideSqlACLException.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

MetricBase

 PRB2096452

</td><td>

Creating metricraptor Fenix jobs from a non-global scope fails because they're placed in a scope-based Kubernetes namespace

</td><td>

When an ingest or backfill Fenix job is created from a non-global scope \(for example, sn-dex\), it's provisioned in the &lt;scope&gt;-fenix-metricraptor Kubernetes namespace and job creation fails. The job fails because the network policies it needs to reach external systems are configured for a fixed namespace.

</td><td>

Create an ingest or backfill Fenix job from a non-global scope \(for example, sn-dex\).

 Observe that job creation fails because the job is provisioned in the &lt;scope&gt;-fenix-metricraptor Kubernetes namespace by automated scoping rules.

</td></tr><tr><td>

Mobile Platform

 PRB2106927

</td><td>

The default filter doesn't work offline in the Agent app in Australia Patch 7

</td><td>

In the Agent app, a filter applied from the default filter screen while offline doesn't filter the list. All records in the list are displayed, even though the same filter returns only matching records online.

</td><td>

1.  Log in to the instance in the Agent app.
2.  Select the 'My work' tab.
3.  Select **See all** in the 'My tasks' section.
4.  Select the filter icon to display the default filter screen.
5.  Enter 'WOT0010014' in the **Number** field to match one record in the 'My tasks' list.
6.  Select **Apply**.

Observe that only the matching task is displayed while online.

7.  Download the offline cache and go offline.
8.  Repeat steps two through six to filter the list offline.

 Expected behavior: Only the matching record is displayed offline.

 Actual behavior: All records in the 'My tasks' list are displayed offline.

</td></tr><tr><td>

Mobile Platform

 PRB2128943

</td><td>

In Australia, sorting in offline mode doesn't work when sorting on a reference field

</td><td>

In Australia, sorting on reference field is by sys\_id, not by the display value in offline mode. This applies to both 'Order By' in a data item and 'Sort By' in a list filter, and is a gap in Australia.

</td><td>

 

</td></tr><tr><td>

Mobile Platform

 PRB2137589

</td><td>

Support sys\_relationship records in Mobile backend relationship mapping

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2097654

</td><td>

Excessive sn\_um\_instance\_status messages are published for Multi-Instance Framework \(MIF\) vTable changes after the Australia upgrade

</td><td>

After instances upgrade to Australia, upgrade management publishes a high volume of sn\_um\_instance\_status messages for MIF vTable changes. Analysis so far shows the messages coming from the topic at a much higher rate than expected. A related behavior is also covered here: a single failure causes the message to be sent to all recipients. There's unnecessary load on the MIF/Hermes messaging pipeline, which may add to cluster resource pressure.

</td><td>

1.  Take an instance on the pre-Australia release that is connected to MIF.
2.  Upgrade it to Australia through Upgrade Management.
3.  During and after the upgrade, monitor the messages published to \[topic\] for sn\_um\_instance\_status records.
4.  Compare the message count with the actual number of status changes on the instance.

Observe that many more messages are published than real status changes occurred.

5.  Optional: trigger a single delivery failure and observe that the message is re-sent to all recipients.

 Expected behavior: One sn\_um\_instance\_status message per real status change, sent only to the intended recipients.

 Actual behavior: Repeated sn\_um\_instance\_status messages are published for MIF vTable changes after the upgrade, and a single failure fans out to all recipients.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2097690

</td><td>

Stop Multi-Instance Framework \(MIF\) from treating a Hermes topic-lookup timeout as 'topic not found', which triggers an unnecessary createTopic call on an already struggling cluster

</td><td>

MIFTopicManager.topicExists\(\) treats HermesInvalidTopicException as 'topic doesn't exist' and immediately calls createTopic. Glide​Hermes​Topic​Manager.​get​Topic​Metadata\(\)​ wrapped every lookup failure in that same exception, including a client-side timeout waiting on describeTopics\(\). Timeouts are most likely when the cluster is slow or unhealthy, so MIF sent extra admin load at exactly the incorrect time.

</td><td>

1.  Start an instance with MIF enabled against a Hermes cluster where this node's inbox topic already exists.
2.  Make the admin describeTopics\(\) call time out on the client side. Options: add latency or block traffic to the broker, or set the admin request timeout below normal broker response time.
3.  Let MIFConsumerJob run so it calls createTopicIfNecessary\(\).

 Observe that topicExists\(\) returns 'not found' and MIF issues a createTopic admin call for a topic that already exists. See it in logs or broker admin request metrics.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2098768

</td><td>

Migrate the Multi-Instance Framework \(MIF\) Release Ops Async flows from the Hermes flow to the event queue and the REST endpoint model

</td><td>

Release Ops currently uses the Async MIF API, which rely on Hermes. This depends on the MIF cluster being highly available. This tracks replacing that job-based flow with an event-driven model. Instead of Async Hermes, it will use peer-to-peer REST, orchestrated by sysevent. This also covers the architectural change. Because the change touches the path used by a large number of user instances, rollout has to be staged and coordinated with Release Ops and the MIF team.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2099416

</td><td>

MIFUtils.​is​MIFV2​Eligible​To​Run\(\)​ treats Hermes as usable when it is only configured, but when hermes.kafka.disabled=true, MIFConsumerJob logs a SEVERE HermesIllegalStateException on every run

</td><td>

isMIFV2EligibleToRun\(\) is the gate every Multi-Instance Framework \(MIF\) v2 entry point must pass. Its Hermes step only asks whether a Hermes cluster is configured for the MIF service. It never checks whether Hermes is enabled \(hermes.kafka.disabled\). On an instance where Hermes is configured but turned off, the gate returns true; MIF goes on to call Hermes; and the Hermes client throws HermesIllegalStateException straight away. The consumer job logs a full SEVERE stack trace on every scheduled run, and the send path fails on every message.

</td><td>

1.  Use an instance with a valid KAA profile, MIF v2 app/capability installed, and a hermes\_cluster\_config row for the MIF-Hermes service. isMIFV2EligibleToRun\(\) should return true.
2.  Set the sys\_property hermes.kafka.disabled = true.
3.  Let the MIF 'Consumer' job run \(or run it on demand\).
4.  Check the node log.
    1.  The SEVERE HermesIllegalStateException appears on every run.
    2.  The background script new SNC.​MIFUtils\(\)​.​is​MIFV2​Eligible​To​Run\(\)​ \(or the scriptable equivalent\) returns true.
5.  Send any MIF message.

 Observe that it fails in the producer instead of returning a 'Not eligible' receipt.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2100753

</td><td>

MIFVTableChangeProcessor changes for excessive Multi-Instance Framework \(MIF\) vTable change broadcasts

</td><td>

For script include sn\_​mif.​MIFVTable​Change​Processor,​ delete change-status rows when no instance is trusted for the table, without broadcasting. getFailedInstances\(receipts, recipients\) replaces isBroadcastSuccessful\(\). Also, a table with a failed recipient stays pending with no time limit.

</td><td>

1.  On a MIF-eligible instance, have a tracked vTable with an sn\_mif\_vtable\_operation but no instance trusted for it.
2.  Write to the tracked vTable or its source table.

MIFVTableListener inserts a row into sn\_mif\_vtable\_change\_status.

3.  Let the MIF VTable Change Job run \(every 30s\), or call sn\_​mif.​MIFVTable​Change​Processor.​process\(\)​ from a background script.

 Expected behavior: The rows are deleted. There's nobody to notify.

 Actual behavior: BroadcastAsync returns an empty receipt list, isBroadcastSuccessful\(\[\]\) is false, so the rows are kept and the table is re-broadcast every 30 seconds indefinitely, with change-status rows accumulating for as long as the table keeps being written to.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2111789

</td><td>

Trusting-me records are incomplete on some ReleaseOps instances after trust profile regeneration, and the set of missing records changes each run

</td><td>

Some instances in a ReleaseOps-managed MIF cluster show incomplete trust relationships after trust profile regeneration. The gap changes between runs. Users must delete and re-create trust records per deployment instance as a workaround until the fix is applied.

</td><td>

1.  Set up a 3-instance ReleaseOps cluster.
2.  Run ReleaseOpsMIFUtil. recreateTrust ProfileItemsFor CurrentDeploymentInstances\(\).
3.  Check sn\_mif\_instance\_trusting\_me on each instance.

Some trusting\_me rows are missing.

4.  Re-run the create only.

Rows remain missing.

5.  Delete the instance's trusting\_me rows and re-create.

Rows are restored.


 Expected behavior: Every instance has the full set of trusting\_me rows after a single create run.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2136521

</td><td>

Manager/Managee and trust setup issues

</td><td>

A manager setup is a round trip: request, then reply. Trust is one message. When either instance can't run MIFv2, the message or its reply is dropped without telling anyone, and the rows are left stuck. managed\_by stays 'Awaiting Manager Confirmation' or 'Requested'. Managing stays 'Pending Approval', or says 'Approved' while the other side doesn't know it is managed. Trust is one-sided.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework

 PRB2077701

</td><td>

Multi-Instance Framework \(MIF\) Hermes cluster-info call ignores the HTTP status and empty response body, surfacing a 401 as a 'No content to map' parse error

</td><td>

When a peer instance rejects mutual authentication, asynchronous MIF operations to that peer fail, and the node log reports 'I/O error while ensuring topic location for instance &lt;instance&gt;: No content to map due to end-of-input' instead of an authentication failure. This happens because the status code of the peer's response is ignored, so an empty 401 response is treated as a parse error. Other failed responses from the peer \(for example, 403 or 502\) produce the same I/O error, which makes different causes hard to tell apart.

</td><td>

1.  On an instance with MIF configured, make the peer instance reject the inbound mutual auth.
2.  Trigger any async MIF operation to that peer.

 See that the node log reports 'I/O error while ensuring topic location for instance &lt;name&gt;: No content to map due to end-of-input' instead of an authentication failure.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2091483

</td><td>

The Multimodal Captioning skill not visible in Now Assist Admin

</td><td>

When attempting to deactivate skills, the platform displays the following error: 'Error occurred while deactivating skill. Please contact administrator.' Remaining skills aren't visible or identifiable in the Now Assist Skills section.

</td><td>

 

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2091548

</td><td>

Building a machine learning platform project modifies its package lock file, which causes merge errors

</td><td>

Building the project modifies its package lock file, which leaves uncommitted changes in the repository. These changes cause errors during merges until the file is reset or restored.

</td><td>

Build the machine learning platform project and check the repository status.

 Observe that the package lock file shows as modified.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2132517

</td><td>

An out of memory error occurs in local XLSX extraction because it doesn't check uncompressed size and image budget before loading

</td><td>

Local extraction of large XLSX files \(MLServiceUtil.extractData &gt; extractDataFromXLSX\) can cause the node to run out of memory. There are two reasons. First, the workbook is fully loaded into memory with XSSFWorkbook, and the code never checks its uncompressed size. Second, every embedded image is read and decoded with getData\(\) and ImageIO.read before the image-count and inference-time budgets are checked.

</td><td>

 

</td></tr><tr><td>

Now Code Editor

 PRB2013685

</td><td>

Selected text in UI Builder script sections isn't visible

</td><td>

After upgrading to Zurich Patch 7 and updating the UI Builder plugin to version 28.2.77, the selection highlight isn't visible when selecting text in UI Builder script sections. The selection still appears in the minimap, which makes it difficult to see what's selected in the main view.

</td><td>

1.  Navigate to UI Builder.
2.  Open any experience.
3.  Open a client script.
4.  Highlight a line in the script.

 Observe that the selection highlight isn't visible, although the selection appears in the minimap.

</td></tr><tr><td>

OAuth

 PRB2088930

</td><td>

Users with the snc\_read\_only role get a page not found error on all experiences

</td><td>

Users with the snc\_read\_only role get a page not found error when they open an experience \(for example, the AI Control Tower home page\). The error appears instead of the page the user has access to.

</td><td>

1.  Log in as a user with the snc\_read\_only role and access to AI Control Tower.
2.  Navigate to /aiux/aict/home.

 Expected behavior: The AI Control Tower home page opens.

 Actual behavior: The AI Control Tower home page shows a page not found error.

</td></tr><tr><td>

OAuth

 PRB2100313

</td><td>

A failure in the 'Perform OAuth Related Fix' cleanup script during a clone prevents events-related cleanup scripts from running

</td><td>

During a clone, if the 'Perform OAuth Related Fix' cleanup script fails or hangs, the events-related cleanup scripts ordered after it never run. This leaves the target instance in an inconsistent state.

</td><td>

Provision a source instance and a target instance for a clone.

 1.  Trigger a clone from the source instance to the target instance.
2.  Make the 'Perform OAuth Related Fix' script fail or hang.

 Observe that the events-related cleanup scripts don't run.

</td></tr><tr><td>

OAuth

 PRB2130788

</td><td>

OAuth authorization code flow fails when the same user signs in through the same client from two places at once

</td><td>

When a user starts the OAuth authorization code flow \(with PKCE\) for the same OAuth client from two browsers or tabs at the same time, only one of them gets a token. The other fails at /oauth\_token.do when it exchanges its authorization code for a token. This happens because the instance keeps only one active authorization code per OAuth client per user. A second call to /oauth\_auth.do doesn't get its own code. Instead, it reuses or replaces the code from the first sign-in, which breaks the first flow.

</td><td>

1.  Set up a public OAuth client that uses PKCE with the JSON Web Token \(JWT\) token format.
2.  In browser 1, open the /oauth\_auth.do authorization request with code\_challenge=&lt;challenge\_A&gt; and state=1.
3.  Log in and receive the authorization code, but don't exchange it yet.
4.  In browser 2, as the same user, open the same /oauth\_auth.do URL with code\_challenge=&lt;challenge\_B&gt; and state=2.
5.  Log in and receive the authorization code.
6.  Exchange browser 1's code by sending a POST request to /oauth\_token.do using the authorization\_code grant type, code=&lt;code\_1&gt;, and code\_verifier=&lt;verifier\_A&gt;.
7.  Exchange browser 2's code with the same /oauth\_token.do request, using code=&lt;code\_2&gt; and code\_verifier=&lt;verifier\_B&gt;.

 Observe that the exchange for browser 1 fails and only the exchange for browser 2 returns a token.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2054103

</td><td>

The 'Yes/No' variables always show as 'true' in the list Data Visualization

</td><td>

The 'Yes/No' variable types are always displayied as 'true' for list type Data Visualizations in both Platform Analytics and UI Builder. The expectation is that the values would display as 'yes' or 'no' depending on the value submitted for them in the request item.

</td><td>

1.  Open any catalog item and create a new variable set for it.
2.  Add a few 'Yes/No' variables to the variable set.
3.  Fill out the catalog item a few times to generate data for the variables created in step 2.
4.  Navigate to **Platform Analytics** &gt; **Data Visualizations**.
5.  Create a new visualization.
6.  Set the data source to sc\_req\_item.
7.  Edit the columns and add the variables created in step 2 as columns for the visualizations.

Observe the values displayed for the variables are always 'true'.

8.  Open UI Builder and create a new list component.
9.  Follow steps 5-6 in UI Builder.
10. Observe that the variables are all 'true' for the list component.

 Expected behavior: Variables will display their correct value that was submitted when the request item was created.

 Actual behavior: Variables always display as 'true'.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2101604

</td><td>

Column filters issue in the Presentational List

</td><td>

The filter stays applied even after the user has removed the filter.

</td><td>

1.  Open any list built on the Presentational List \(now-list\), for example **Service Operations Workspace \(SOW\)** &gt; **Incidents** &gt; **All**.
2.  Open the column filter on a text column, such as **Short description**.
3.  Type a value \(for example, 'email'\) and press **Enter**.
4.  Observe that the list filters to matching records.
5.  Open the same column filter.
6.  Delete the text so the box is empty, and press **Enter**.

 Expected behavior: The filter is removed and the list shows all records again.

 Actual behavior: The filter stays applied and the list keeps showing only the filtered records.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2122277

</td><td>

Reference field pop-ups in workspaces fail to load with a GraphQL ListLayoutSchemaQuery error

</td><td>

Workspace reference field pop-ups fail to load when users select a reference field. The error occurs in the GraphQL layer during ListLayout initialization, specifically when attempting to create a ReferenceListLayout. The underlying cause is a NullPointerException where fColumns is null, preventing the contains\(\) check from executing.

</td><td>

1.  Navigate to a case record in a workspace.
2.  Select any reference field.

 Observe that the reference field pop-up fails to load and an error appears in the browser console.

</td></tr><tr><td>

PAXE Record Experience

 PRB1997575

</td><td>

When updating attachments in the 'Email compose' window, the 'Email saved' event isn't triggered

</td><td>

In Customer Service Management \(CSM\) Workspace, adding or updating an attachment in the email compose window doesn't trigger the Email saved event. UX Client Scripts tied to the event don't run until the email body or content is modified.

</td><td>

 

</td></tr><tr><td>

PAXE Record Experience

 PRB2137365

</td><td>

The Elaborate/Shorten menu disappears before a selection is made

</td><td>

The Elaborate/Shorten flyout intermittently closes immediately after being opened, causing the 'Sparkle' icon and associated menu to disappear unexpectedly. The issue happens more often when the system experiences slower UI responsiveness. When a user selects text and selects the **Sparkle** icon, the Elaborate/Shorten flyout opens successfully. However, when the flyout becomes visible and receives focus, the original editor component loses focus, triggering an onblur event. This event initiates a visibility update that can result in the 'Sparkle' icon and the open flyout being hidden unexpectedly. The behavior is intermittent because it depends on the timing of asynchronous/debounced visibility events.

</td><td>

1.  Open a record or a page where the AI-assisted Elaborate/Shorten functionality is available.
2.  Select any text in the editor.
3.  Select the **Sparkle** icon to open the Elaborate/Shorten flyout.

 Observe that the **Sparkle** icon and the flyout may unexpectedly close.

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2088450

</td><td>

The dashboard migration script picks up stale sys\_report\_mpivot\_rule records

</td><td>

When a report is changed from a multi-level pivot table to another type \(for example, List\), its coloring rules remain in the sys\_report\_mpivot\_rule table. The dashboard migration script still picks up these stale records, and large volumes of them can cause the instance to run out of memory.

</td><td>

1.  Create a sys\_report record with these settings:
    -   **Table**: incident
    -   **Type**: Multi-level pivot table
    -   any columns and rows
2.  Navigate to the 'Style' tab and configure one or more coloring rules.
3.  Navigate to the sys\_report\_mpivot\_rule table and verify that the new rules are associated with the report.
4.  Run the dashboard migration script and check the indexes populated for the sys\_report\_mpivot\_rule table.

Notice that the rules are picked up.

5.  Return to the report and change the report type from Multi-level pivot table to List.
6.  Run the dashboard migration script again and check the indexes populated for the sys\_report\_mpivot\_rule table.

 Expected behavior: The migration script doesn't pick up stale sys\_report\_mpivot\_rule records for reports that are no longer multi-level pivot table reports.

 Actual behavior: The sys\_report\_mpivot\_rule records are still picked up, even though the report is now a List report.

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2101898

 [KB3225731](https://hi.service-now.com/kb_view.do?sysparm_article=KB3225731)

</td><td>

The Migration fix script isn't called during an instance upgrade

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Playbook Experience Core

 PRB2082235

</td><td>

Standalone playbook in the Playbook Custom Layout Controller fails to load for non-admin users when Has Parent Record is unchecked

</td><td>

When the Playbook Custom Layout Controller has 'Has Parent Record' unchecked and a 'Process Definition' value, the standalone playbook doesn't display at runtime for users without the admin role or elevated privileges. Admins and users with elevated privileges see the playbook as expected, because a security rule on the playbook execution record blocks other users.

</td><td>

1.  Configure the Playbook Custom Layout Controller.
2.  Leave the **Has Parent Record** option unchecked.
3.  Fill out the **Process Definition** field.
4.  Load the page at runtime as an admin or a user with elevated privileges.

Notice that the standalone playbook displays as expected.

5.  Impersonate a user without the admin role or elevated privileges \(for example, Abel Tuter\).
6.  Load the page at runtime.

 Observe that the playbook fails to load and nothing is displayed.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2081389

</td><td>

Standalone playbook preview fails for users without elevated privileges

</td><td>

Users without the pd\_operator or admin role or elevated privileges can't see standalone playbooks, even when the playbook's permissions allow them access. Nested playbooks are visible only to users with elevated privileges until they start running. This is most noticeable in playbook preview, which doesn't load, but it also affects other places that display playbooks.

</td><td>

1.  Create a standalone playbook and configure permissions in Designer to allow a user without elevated privileges to access it.
2.  Log in as that user.
3.  Launch the playbook in Playbook Preview mode.
4.  Ensure that the preview URL uses 'parent​Table=​sys\_​playbook\_​execution',​ the parent table for standalone playbooks.

 Expected behavior: The standalone playbook preview loads for authorized users without elevated privileges.

 Actual behavior: Access checks on the sys\_playbook\_execution table prevent the standalone playbook from being retrieved, so the preview doesn't load.

</td></tr><tr><td>

Process Mining Workspace

 PRB2096280

</td><td>

Error message for a missing Intent and Activity Analysis skill still uses the old Agent Activity Analysis name

</td><td>

When the Intent and Activity Analysis skill is missing, the error message in process configuration still refers to the skill by its old name, Agent Activity Analysis.

</td><td>

Navigate to the process configuration.

 Observe that the error message for the missing Intent and Activity Analysis skill still calls it 'Agent Activity Analysis'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2100891

</td><td>

Selecting **Previous** prevents further configuration of a finding in Finding Builder

</td><td>

In Finding Builder, after a directly follows rule is defined for a new finding, selecting **Previous** prevents any further configuration of the finding.

</td><td>

1.  Create a new finding in Finding Builder.
2.  Define one directly follows rule.
3.  Select **Previous**.

 Observe that the finding can no longer be configured.

</td></tr><tr><td>

Process Mining Workspace

 PRB2103492

</td><td>

The 'Set objectives' page isn't fully read-only for shared users with no role

</td><td>

On the 'Set objectives' page, a shared user with no role can edit the Name, Short Description, and KPI dashboard fields, even though other fields are read-only. The form has no **Save** button, so the changes can't be saved.

</td><td>

Navigate to the 'Set objectives' page as a shared user with no role.

 Expected behavior: The entire form is read-only, because it has no **Save** button.

 Actual behavior: Some fields are read-only, but the **Name**, **Short Description**, and **KPI dashboard** fields can be edited, and the changes can't be saved.

</td></tr><tr><td>

Process Mining Workspace

 PRB2105649

</td><td>

AI agent data projects don't copy improvement opportunities when created from a template

</td><td>

When a project with the Agentic AI data source type is created from a template, the improvement opportunities configured in the template aren't copied to the project. This occurs with the auto-selected 'Template for Agent AI agent' template.

</td><td>

1.  Create a project and select **Agentic AI data** as the source type.

Notice that the 'Template for Agent AI agent' template is auto-selected.

2.  Open the template and confirm that it has improvement opportunities configured.
3.  Navigate back and create the project by using the template.

 Observe that the project doesn't have any improvement opportunities.

</td></tr><tr><td>

Process Mining Workspace

 PRB2105742

</td><td>

Add from library appears when setting improvement opportunities for AI agent projects, even though it returns no results

</td><td>

When setting improvement opportunities for AI agent type projects, the Add from library option is shown. Process configurations can't be created for the AI agent table, so the option never returns anything.

</td><td>

Set improvement opportunities for an AI agent type project.

 Observe that **Add from library** is shown, even though process configurations can't be created for the AI agent table, so it never returns anything.

</td></tr><tr><td>

Process Mining Workspace

 PRB2107890

</td><td>

The process graph doesn't change when the finding changes on the Opportunity Details page

</td><td>

In Process Mining, switching between findings on the Opportunity Details page doesn't update the process graph. The graph then no longer matches the selected finding.

</td><td>

1.  Open an improvement opportunity on the Opportunity Details page.
2.  Switch to a different finding on the page.

 Expected behavior: The process graph changes to match the selected finding, including when the finding is opened from the S&amp;I page.

 Actual behavior: The process graph doesn't change.

</td></tr><tr><td>

Process Mining Workspace

 PRB2109335

</td><td>

The label doesn't resolve for the Agentic AI rule-based finding popover

</td><td>

In an agentic AI project, the popover for a rule-based finding can't resolve the activity label for 'Tool'. The popover resolves activity labels correctly in other projects.

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2114089

</td><td>

Highlights error out with no eligible questions

</td><td>

The error message appears: 'Exception encountered processing path: /​Glide​Promin\_​Mutation/​schedule​High​Lights​Analysis - There are no more eligible questions for this process configuration to generate highlights.'.

</td><td>

1.  Create a process start and end finding.
2.  Initiate highlights.

 Observe that an error occurs when generating key reasons.

</td></tr><tr><td>

Process Mining Workspace

 PRB2114838

</td><td>

The link in the 'What are Content pack templates?' help section is broken

</td><td>

The 'Learn more about Content pack templates' link should be routed to the correct destination.

</td><td>

1.  Navigate to the Process Configuration page.
2.  Select the **Help** icon beside the title of the page.
3.  Under the 'What are Content pack templates?' section, select the **Learn more about Content pack templates** link.

 Observe that the link is broken.

</td></tr><tr><td>

Process Mining Workspace

 PRB2115152

</td><td>

State responsibility mapping shows numeric values instead of the state labels

</td><td>

This occurs after changing the state definition value.

</td><td>

1.  Make sure your the instance has AI enabled and the following skills activated:
    -   Generate process configuration
    -   Generate state responsibility mapping
2.  Navigate to the process configuration page.
3.  Open any table \(for example, incident\).
4.  Select **Generate Configuration**.
5.  Under process details for state definition, change the generated value from State to Approval.

 Observe that numeric values are shown in the existing values column under the 'State responsibilities mapping' section. Proper state labels should be shown.

</td></tr><tr><td>

Process Mining Workspace

 PRB2115375

</td><td>

Notes preview in opportunity details does nothing

</td><td>

The **Preview** button shouldn't be visible because it's not supported on opportunity details.

</td><td>

Create a note in opportunity details.

 Observe the **Preview** button on the created note.

</td></tr><tr><td>

Process Mining Workspace

 PRB2115750

</td><td>

After importing definitions, the page opens on the empty Rule-based tab, while the imported items are in the Automated tab

</td><td>

The toast confirms what was imported. However, the page opens on the empty Rule-based tab, so the user sees 'No data to display'. The imported items are in the Automated tab.

</td><td>

1.  Open a draft project.
2.  Navigate to improvement opportunities.
3.  Select **Add from library** and import automated definitions only.

Observe the toast 'Imported 3 automated definition\(s\) and 0 rule-based definition\(s\)'.

4.  Check the list.

 Expected behavior: The tab with the imported items is selected, or the user is told where to find them.

 Actual behavior: The Rule-based tab is selected and shows 'No data to display'. The header says 'Total applied: 3, Rule based: 0, Automated: 3'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2117915

</td><td>

Condition text isn't displayed correctly in the 'Criteria between steps' section of Process Steps

</td><td>

In the Analyst Workbench, when a 'Time between steps' criterion is saved with a 'Greater than or is' or 'Less than or is' condition and zero values, the condition text isn't displayed on the 'Time between steps' accordion. Editing the criterion can also switch the condition to 'Between'.

</td><td>

1.  Mine a project.
2.  Navigate to the 'Analyst Workbench'.
3.  Open 'Process Steps' and select **Start from Scratch**.
4.  Add two steps for the transition.
5.  Select **Time between steps** under 'Criteria between steps'.
6.  Select **Step 1** and **Step 2** in the **From** and **To** drop-down lists, respectively.
7.  In the condition drop-down list, select **Greater than or is** or **Less than or is**.
8.  Enter '0' in all the available fields for days, hours, minutes, and seconds, and select **Save**.
9.  Select the **Time between steps** accordion.

Notice that the applied filter on the scheduled task displays the text 'Time spent greater than or is 0s'.

10. Select the **Edit** button.

 Expected behavior: The selected condition text \(for example, 'Time spent greater than or is 0s'\) is displayed on the 'Time between steps' accordion. After selecting the**Edit** button, the condition stays as originally selected.

 Actual behavior: The condition text isn't displayed on the accordion in the Australia and Brazil releases. In the Australia release, the condition also switches to Between after selecting the**Edit** button.

</td></tr><tr><td>

Process Mining Workspace

 PRB2120815

</td><td>

Process definitions aren't listed in the guided project setup

</td><td>

In the Process Mining Workspace guided project setup, no process definitions are listed when the source type is Playbook, so users can't continue setting up the project. The request to the sys\_pd\_process\_definition table returns a 403 error with the message 'Insufficient rights to query records'.

</td><td>

1.  Open Process Mining Workspace and start the guided project setup.
2.  Select **Playbook** as the source type.

 Observe that no process definitions are available to select, so the setup can't continue. The request to the sys\_pd\_process\_definition table returns a 403 error with the message 'Insufficient rights to query records'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2120832

</td><td>

A newly created dashboard doesn't appear on the 'Set objectives' page when an instance has more than 1,000 dashboards

</td><td>

On the project 'Set objectives' page in Process Mining Workspace, a newly created KPI dashboard doesn't appear in the KPI dashboard drop-down list. The query that loads the list is limited to 1,000 records, so on instances with more dashboards, the new one can be left out and can't be selected.

</td><td>

Provision an instance with more than 1,000 dashboards.

 1.  Open Process Mining Workspace and open a project on the 'Set objectives' step.
2.  Select **Yes** for the **Do you want to add a KPI dashboard?** field.
3.  Select **New Dashboard** and create a new dashboard.
4.  On the 'Set objectives' step, select the **Refresh** button next to the **KPI dashboard** drop-down list and open the list.

 Expected behavior: The newly created dashboard is listed and can be selected.

 Actual behavior: The newly created dashboard isn't listed, because the dashboard query is limited to 1,000 records.

</td></tr><tr><td>

Process Mining Workspace

 PRB2136495

</td><td>

Rule-based finding fields load very slowly when project activities use dot-walked fields on large tables

</td><td>

The fields should load quickly whatever the table size. Working out the table for a dot-walk should not need a query on table data.

</td><td>

1.  Create a project with an entity on a large table.
2.  Add one or more dot-walked activities \(for example, caller\_id.location or assignment\_group.manager\).
3.  Open the rule-based finding editor for the project, which calls the getRuleBasedFindingFields GraphQL resolver.

 Observe that the fields take a long time to load, or the request times out.

</td></tr><tr><td>

Process Mining Workspace

 PRB2137258

</td><td>

Alert message text must be updated for AI skills that are turned off by default

</td><td>

The skills 'Generate process configuration' and 'Generate state responsibility mapping' are turned off by default, so the warning messages must be updated to match.

</td><td>

 

</td></tr><tr><td>

Project Management

 PRB2126231

</td><td>

Selecting **Create Project** on a TeamSpace demand silently fails to create a project

</td><td>

On a TeamSpace demand, selecting **Create Project** under 'Related Links' saves and reloads the form with no message. No project is created, and the demand's **Project** field stays empty. This occurs because TeamSpace project tables \(for example, tsp1\_project\) aren't recognized as project tables.

</td><td>

 

</td></tr><tr><td>

Pub/Sub

 PRB2136724

</td><td>

Cache replication rejects entries on nodes where DBSyncedClock isn't synced because glide.n2n.session.sync.worker is parked

</td><td>

After the DST change, nodes whose node\_type is not in the supported list start failing to cache replicated caches that are flushed as a whole. The following message appears: 'CacheReplicationException: ReplicatedCache: Entry is older than flush time'.

</td><td>

 

</td></tr><tr><td>

ReleaseOps - Family

 PRB1983358

</td><td>

Upgrade fix script does not account for multiple test instances

</td><td>

After upgrading from Zurich to Australia, an instance can't retrieve update sets from another instance when both have the Test deployment instance type. The upgrade fix script sets up trust between instances of different types, but not between two Test instances.

</td><td>

Provision an instance for each of development, test, staging, and production on the Zurich release, with the Dev, Test, Test, and Prod deployment instance types respectively.

 1.  Upgrade all instances to the Australia release.
2.  If the staging instance falls back to using update sources, remove the update source installed on it.

 Observe that the staging instance can't retrieve an update set from the test instance, because the test instance doesn't trust the staging instance as a requestor.

</td></tr><tr><td>

ReleaseOps - Family

 PRB2092720

</td><td>

Retrieving or previewing an update set through ReleaseOps or the REST API can fail when all background worker threads are busy

</td><td>

When all background worker threads, capped by the glide.progress\_worker.count system property, are in use by other features, retrieve and preview update set requests fail instead of being queued. The sys\_execution\_tracker record fails with 'Unable to obtain worker thread', even though the failure has nothing to do with update sets.

</td><td>

1.  Saturate the background worker pool by running 16 concurrent background jobs from any unrelated feature area, up to the glide.progress\_worker.count limit.
2.  While the pool is saturated, retrieve or preview an update set through ReleaseOps or the REST API.

 Expected behavior: The request is queued and processed when resources are available.

 Actual behavior: The sys\_execution\_tracker record fails with 'Unable to obtain worker thread', which is unrelated to update sets.

</td></tr><tr><td>

Scan Engine

 PRB2131926

</td><td>

In Scan Engine, a low memory defer isn't displayed in 'Scan Status' messages

</td><td>

When Scan Engine defers a batch or statistics scan because of low available memory, the event is only written to the system log with gs.warn\(\). It never appears on the 'Scan Status' page, so the scan sits in 'Waiting' with no explanation.

</td><td>

1.  Run a scan on an instance where free memory is below the Scan Engine threshold.
2.  Open the 'Scan Status' page and the 'Status History' tab.

 Expected behavior: A status message explains the low-memory defer.

 Actual behavior: No message appears. The scan displays 'Status: Waiting' with no sub-status.

</td></tr><tr><td>

Scan Engine

 PRB2131927

</td><td>

Scan Engine data, configurations, and setup are affected after cloning a production instance to a lower environment

</td><td>

When a production instance is cloned to a lower environment \(for example, a sub-production instance\), Scan Engine custom definitions, configuration, and setup can be lost or affected. Scan Engine queues can be left stuck in provisioning or without a queue details record, so scanning doesn't work on the cloned instance.

</td><td>

1.  On a production instance, configure Scan Engine with custom definitions and setup.
2.  Clone the production instance to a sub-production instance.
3.  Open Scan Engine on the cloned instance.

 Expected behavior: Custom definitions, configuration, and setup are intact, and Scan Engine works.

 Actual behavior: Scan Engine data, configuration, or setup is lost or affected.

</td></tr><tr><td>

Scheduled Jobs

 PRB2039840

</td><td>

An offline node can hold the centralized scheduler mutex indefinitely and stop scheduled jobs from processing

</td><td>

When a node shutdown starts but doesn't complete, the node shows as offline in the sys\_cluster\_state table while its process keeps running. That node can acquire the glide\_centralized\_scheduler mutex and keep it, so online nodes can't take it and scheduled jobs remain pending. As a workaround, manually shut down the offline node.

</td><td>

 

</td></tr><tr><td>

Scheduled Jobs

 PRB2065793

</td><td>

Sysauto\_report is missing a check for evaluating conditions with return error

</td><td>

sysauto\_report is missing a check for the Glide property glide.job. eval.condition \_script\_with\_ return\_error. As a result, conditions that run into an exception allow the job to run and there's no toggle for it.

</td><td>

 

</td></tr><tr><td>

Server-side scripts

 PRB2117048

</td><td>

KittyScript should invoke security callback on new

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Catalog Components

 PRB2064954

</td><td>

A 'Catalog Item' component on a Service Operations Workspace page displays only one attachment

</td><td>

In Australia, a Service Operations Workspace page that uses the 'Catalog Item' component shows only one attachment after several files are attached. The next attachment appears only after the displayed one is deleted.

</td><td>

 

</td></tr><tr><td>

Service Catalog

 PRB2138663

</td><td>

Catalog client scripts fail to execute in the AIUX RITM form VE's variables when the UI type is desktop

</td><td>

 

</td><td>

1.  Create a catalog item with a couple of variables.
2.  Create a catalog client script and ensure that it should work in RITM and tasks.
3.  Set the UI type to desktop.
4.  In the **Script** field, give some g\_form action to change or display the values in variables.

 Expected behavior: The script runs.

 Actual behavior: The script doesn't run.

</td></tr><tr><td>

Service Model Foundation

 PRB2057847

</td><td>

Customer criteria-based access restrictions not applied consistently across CSM, CustomerService, and ESM scopes

</td><td>

 

</td><td>

 

</td></tr><tr><td>

ServiceNow MCP Server Security

 PRB2088628

</td><td>

Populate oidc\_provider\_configuration issuer\_uri when used in idp\_mapping

</td><td>

The issue is related to MCP Server authentication with Okta-issued OAuth tokens. During MCP server validation, a user external chatbot is unable to successfully authenticate against the ServiceNow MCP Server because the token issuer is not being recognized as trusted, despite all documented configuration steps being completed according to the documentation. When it sends an Okta-issued token to the MCP Server, authentication fails with an error indicating that the token issuer isn't trusted.

</td><td>

 

</td></tr><tr><td>

ServiceNow Otto for Knowledge Management

 PRB2139146

</td><td>

KB content creation AI agent is active by default and generates articles without checking that the KB generation skill is enabled

</td><td>

The KB content creation AI agent is active by default. It also generates knowledge articles when the BU KB generation skill \(ITSM, CSM or HR\) is turned off.

</td><td>

1.  On an instance with Now Assist in Knowledge Management \(sn\_km\_gen\_ai\) and Now Assist for ITSM, deactivate the ITSM 'KB generation' skill in Now Assist Admin.
2.  Check that the 'KB content creation AI agent' is active in AI Agent Studio.
3.  Ask the agent to create a knowledge article from an incident.

 Expected behavior: The agent stops and says the KB generation skill isn't enabled. On a fresh install, the agent is inactive by default.

 Actual behavior: The agent generates and creates the article. On a fresh install, the agent is active by default.

</td></tr><tr><td>

Service Portal

 PRB2096110

 [KB3227732](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227732)

</td><td>

In Premium Chat, scrolling doesn't work after redirecting from the Premium Chat 'Results' page

</td><td>

After searching in Premium Chat and then selecting a menu item in the portal header \(for example, My requests or Approvals\), scrolling no longer works on the page that opens. No scroll bar appears on the list or on any record opened from it.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Portal

 PRB2126014

</td><td>

Otto onboarding improvements

</td><td>

The Now Assist API call should only be made when the user is eligible for the Otto modal to be shown.

</td><td>

As a user who has already dismissed the Otto onboarding modal, log in to a Service Portal.

 Observe that the Now Assist call to get the Otto branding details is still made on every page load, even though the modal never shows for this user.

</td></tr><tr><td>

Survey Management

 PRB2089878

</td><td>

Survey assessment records for the HR Request Satisfaction Survey metric type don't automatically move to the 'Cancelled' state

</td><td>

Expired assessment instances for the HR Request Satisfaction Survey metric type stay open after their due date, even though the base instance Cancel Expired Assessments scheduled job is active.

</td><td>

1.  Navigate to the asmt\_assessment\_instance list and apply these filters:

    -   Metric type name starts with 'HR Request satisfaction survey'
    -   Due date before today
    -   State is ready or wip
    -   Evaluation method isn't attestation\_v2, risk\_assessment, or vdr\_risk\_asmt
Notice that the list contains expired HR Request Satisfaction Survey records.

2.  Navigate to 'Scripts - Background' and run the code of the base instance Cancel Expired Assessments scheduled job \(sys\_trigger\).

 Observe that the records don't transition to the 'Cancelled' state.

</td></tr><tr><td>

System Events

 PRB2121340

</td><td>

Thread pool fast lane ignores node shutdown

</td><td>

The tasks are still admitted and executed, but in-flight events are never drained.

</td><td>

1.  Enable the pool \(thread\_pool.size=2\).
2.  Warm up a fast flow group so its average is under the threshold.
3.  Submit a burst of events for that group, enough that tasks are queued and in flight.
4.  Trigger a graceful shutdown \(or a rolling restart\) of the node.
5.  Check sysevent.

 Observe that there are rows left in processing.&lt;node&gt;.thread and the same event is executed on two nodes.

</td></tr><tr><td>

System Events

 PRB2123088

</td><td>

Events Viewer role doesn't have access to view script actions

</td><td>

 

</td><td>

 

</td></tr><tr><td>

System Update Sets

 PRB2023588

</td><td>

Execution tracker doesn't complete when previewing a batch update set that has two child update sets with the same name

</td><td>

When a batch update set with two child update sets of the same name is previewed, one of the execution trackers stays in the Pending state indefinitely. The preview completes for each child update set, but any process that waits for all trackers to finish never sees the preview as complete.

</td><td>

1.  Import or create a batch update set with two child update sets that have the same name.
2.  Run the preview.
3.  Open the sys\_execution\_tracker table.

 Expected behavior: All related execution trackers are in a successful state.

 Actual behavior: One of the execution trackers stays in the Pending state.

</td></tr><tr><td>

Transaction Management

 PRB2102855

</td><td>

A connection closed with an unread request body is never removed from the pool or replaced

</td><td>

When a GIG-client HTTP connection closes locally while a request with an unread body is in flight, the failure cleanup stops part-way. Receiver.onFailure re-throws the RuntimeException while draining the unread request body, so the receiver isn't removed, the channel isn't released, and the pool is never told the connection closed. The pool keeps counting the dead connection and never creates a replacement. No WARN or ERROR is logged; Jetty logs the escaped exception at DEBUG only. The likelihood is low on its own. A local close with an unread body happens mainly when the pool is stopped or torn down, where the pool is discarded anyway. Only a RuntimeException or an error causes escape; remote EOF fails with an IOException and is caught. A RuntimeException from the parser on a live connection with an unread body would take the same path and leave the connection open \(code reading, not tested\).

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2153979

</td><td>

A gateway fixed thread pool expires idle threads after a 60s, so requests on quiet nodes run on cold threads

</td><td>

 

</td><td>

 

</td></tr><tr><td>

UI Field Administration

 PRB2083293

</td><td>

Date Picker 'Now' falls back to the default time zone instead of the user's actual time zone for external users

</td><td>

Date Picker 'Now' picks the date and time of the instance, even though the user is added to a different time zone. This issue occurs only for the external users.

</td><td>

1.  Open an instance.
2.  Impersonate an external user.
3.  Open this URL with date picker: https:​/​/​&lt;instance&gt;​.​service-​now.​com/​now/​test-​experience/​date-​picker-​test-​page.​
4.  Select the calendar.
5.  Select **Now**.

Observe that the time is the default time on which the instance is running.

6.  Impersonate an internal user.
7.  Open this URL with date picker: https:​/​/​&lt;instance&gt;​.​service-​now.​com/​now/​test-​experience/​date-​picker-​test-​page.​
8.  Select the calendar.
9.  Select **Now**.

Observe that it picks the correct time of the time zone from the sys\_user profile.


 Expected behavior: The date time picker captures the time from the user's preferred time zone on sys\_user profile.

 Actual behavior: It picks the default time zone of the system for external users.

</td></tr><tr><td>

UI Field Administration

 PRB2137850

</td><td>

Choice list specifications don't appear in UI26 record page for fields

</td><td>

'Configure choice list specifications' and the suggestion bulb icon should appear for the fields supported in UI16 in LIT as well.

</td><td>

1.  As an admin, open a UI26 record.
2.  Configure choice list specifications with suggestion=option for any integer string or choice field.

Observe that the **Bulb** icon doesn't appear.

3.  As an admin, open a UI16 record page.
4.  Configure choice list specifications with suggestion=option for any integer string or choice field.

 Observe that the **Bulb** icon appears for picking up suggestions.

</td></tr><tr><td>

Universal Request

 PRB2107555

</td><td>

Universal Request Activity comments aren't displayed in the correct chronological order on the portal page

</td><td>

After a user selects **Create Incident** on a universal request or 'Transfer' on an HR case, activities in the Universal Request Activity section on the portal aren't sorted by timestamp. Comment timestamps may also be incorrect.

</td><td>

1.  Create a universal request and add the comment '001'.
2.  Select **Create Incident** and add the comment '002'.

Observe that the comments in the 'Universal Request Activity' section on the portal aren't displayed in timestamp order.

3.  Open the incident record.
4.  Set the **Assigned to** field to an information technology \(IT\) routing agent.
5.  Impersonate the IT routing agent.
6.  Open the incident and select **Transfer**.
7.  Transfer it to HR and add the transfer note '003'.
8.  End the impersonation.
9.  Open the HR case.
10. Set the **Assigned to** field to an admin.
11. Select **Transfer**.
12. Transfer the case to the IT department and add the transfer note '004'.

 Observe that the activities in the 'Universal Request Activity' section on the portal aren't displayed in chronological order, and the comment timestamps are incorrect.

</td></tr><tr><td>

Upgrade Center

 PRB2057189

</td><td>

Running the 'Migrate Zip Sys Attachments to AES' migration job gets a 'ClassUtil - class not found' error

</td><td>

An error displays: '\*\*\* ERROR \*\*\* ClassUtil - class not found: com.​glide.​app\_​store.​io.​Sys​Attachment​Zip​Migration​Glide​Job \*\*\* ERROR \*\*\* Cannot load job class: com.​glide.​app\_​store.​io.​Sys​Attachment​Zip​Migration​Glide​Job,​ job cannot be run'.

</td><td>

1.  Run the 'Migrate Zip Sys Attachments to AES' migration job.
2.  After sys\_trigger is executed, check the localhost log for an error.

 Expected behavior: The localhost has 'Sys​Attachment​Zip​Migration​Glide​Job Sys Attachment Zip migration is successful'.

 Actual behavior: An error occurs.

</td></tr><tr><td>

Upgrade Center

 PRB2118492

</td><td>

A plan can't be processed when glide.​upgrade.​plan.​instance\_​type = builder

</td><td>

 

</td><td>

 

</td></tr><tr><td>

User Authentication

 PRB2055791

</td><td>

There's a CSS layout issue on the login page when French language is selected

</td><td>

 

</td><td>

 

</td></tr><tr><td>

User Authentication

 PRB2139583

</td><td>

Client script and macro parity on Lux

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB1661185

</td><td>

Loading a UX Framework page fragment runs N+1 queries against the sys\_ui\_message table

</td><td>

With multiple language plugins installed, the first load of any page runs a separate database query against sys\_ui\_message for each translated message. The queries appear in the api/​now/​uxframework/​macroponent\_​drivers request and stop once the UX Framework metadata is cached after the first view.

</td><td>

1.  Provision an instance with multiple language plugins installed.
2.  Load any page for the first time, because the UX Framework metadata is cached after the first view.

 Notice that the api/​now/​uxframework/​macroponent\_​drivers request runs database queries against the sys\_ui\_message table.

</td></tr><tr><td>

UX Framework

 PRB1974612

 [KB2810719](https://hi.service-now.com/kb_view.do?sysparm_article=KB2810719)

</td><td>

Expired user session keeps sending requests to the /​now/​uxframework/​scripted\_​route\_​conditions endpoint, resulting exception from PageFragmentRESTService.java in syslog

</td><td>

In a Zurich hotfix, a workspace left open in the browser after the user's session expires keeps sending requests to the /​now/​uxframework/​scripted\_​route\_​conditions endpoint. Because these requests reach the server as a guest user, the UX Framework blocks the unauthenticated access and logs a PageFragmentRESTService exception in syslog.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UX Framework

 PRB2020299

</td><td>

An OpenFrame API race condition causes incorrect tab content rendering in Customer Service Management workspace

</td><td>

When openServiceNowForm is called and openInteraction follows before the first screen fully loads, the active interaction tab switches to 'Details' but shows the content of the previously opened sys\_user record. The issue is intermittent but reproducible.

</td><td>

Provision an instance with the Customer Service Management demo data installed.

 1.  Import the sys\_ui\_page and sn\_openframe\_configuration files that add the iframe to the console.
2.  Impersonate Abel Tuter.
3.  Navigate to CSM Workspace.
4.  Open Chrome Developer Tools and navigate to the 'Console' tab.
5.  Switch the JavaScript execution context to the iframe.
6.  Run a script that calls openServiceNowForm for a sys\_user record, followed immediately by openInteraction for the same interaction.

 Observe that the 'Details' tab shows the content of the **User** tab. The issue is intermittent but reproducible most of the time.

</td></tr><tr><td>

UX Framework

 PRB2039203

</td><td>

Browser title in a UI Builder workspace shows the URL path instead of the side navigation label

</td><td>

In a workspace experience created in UI Builder, opening a list page or switching between side navigation items shows the URL path in the browser title instead of the configured label. The problem is most noticeable when the label differs from the URL path, or when label translations are configured and a non-English language is used.

</td><td>

1.  In UI Builder, create a workspace experience.
2.  Create three list pages with the 'List Page Template' template.
3.  In the experience settings, navigate to 'Side navigation'.
4.  Create three URL paths using the three list pages, each with a **Label** value that differs from its URL path.
5.  Open any of the three list page URLs and check the browser title.

Notice that the browser title shows the URL path instead of the label.

6.  Navigate to another side navigation item, and then navigate back to the first one.

 Expected behavior: The browser title shows the label.

 Actual behavior: The browser title shows the URL path, although not on every attempt.

</td></tr><tr><td>

UX Framework

 PRB2096617

</td><td>

In the HR Agent Workspace, the Preview Icon, which opens the parent case record from HR task record, opens the default workspace view with a reference to the task table instead of the actual child table

</td><td>

Null checks introduced by the lint sweep is are no longer catch undefined.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2133353

</td><td>

Implement the isUserInteracting runtime property for active user detection

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2139188

</td><td>

The AI Experience configuration/theme REST endpoints return a 403 for external \(snc\_external\) users

</td><td>

External users are unable to open the MyNow portal, and the configuration and theme do not render.

</td><td>

1.  Ensure the honor flag is on.
2.  Authenticate as a user with the role 'snc\_external' \(oauth\_user granted\).
3.  GET /​api/​now/​aix/​config/​\{url​Suffix\}​ and /theme-data/\{urlSuffix\}.

 Expected behavior: A 200 occurs.

 Actual behavior: A 403 occurs, and external users cannot open the MyNow portal. The configuration and theme fail to load.

</td></tr><tr><td>

UX Framework

 PRB2143658

</td><td>

Survey Center/IPS updates for the December release

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Vault Console

 PRB2111245

</td><td>

Guided setup doesn't show existing data classes under 'Other Classes', even though the user already has them classified

</td><td>

The user already has data classifications configured. However, in the Guided Vault setup, these existing classes aren't shown under 'Other Classes' in the 'Current Application Classes' tree. Only the Customer Service Management / Install Base Management hierarchy is displayed.

</td><td>

1.  Confirm that data classes exist under **Data Privacy** &gt; **Classification** \(for example, Confidential, HR PII, Internal, Public, and Restricted\).
2.  Open **Vault Console** &gt; **Guided Vault: Customer Service Management**.
3.  Proceed to the 'Preview data classification' step.
4.  In the 'Current Application Classes' tree, expand the classes.
5.  Check the 'Other Classes' section.

 Observe that the pre-existing customer classifications aren't listed under 'Other Classes'.

</td></tr><tr><td>

Vault Console

 PRB2111249

</td><td>

During guided setup, the 'Protect data' page hangs after classification, and the table isn't populated after refresh

</td><td>

The Guided Vault classification step completes successfully. However, the 'Protect data' page doesn't load and waits for about 5 minutes. After selecting the **Refresh** button on the right side of the page, the classes load, but the table isn't populated.

</td><td>

1.  Open **Vault Console** &gt; **Guided Vault: Customer Service Management**.
2.  Complete the classification step successfully.
3.  Proceed to the 'Protect data' page.

Observe that the page doesn't load and waits for about 5 minutes.

4.  Select the **Refresh** button on the right side of the page.

 Observe that the classes load, but the table isn't populated.

</td></tr><tr><td>

Vault Console

 PRB2111250

</td><td>

On the Classifications page, the second graph doesn't load

</td><td>

Under Classifications, the second graph doesn't load.

</td><td>

1.  Open **Vault Console** &gt; **Data Privacy** &gt; **Classification**.
2.  Check the charts on the Classifications page.

 Observe that the second graph doesn't load.

</td></tr><tr><td>

Vault Console

 PRB2112801

</td><td>

The AI insights summary card is available, but it shows an error

</td><td>

If the skill is de-activated, the same error is shown. The info message needs to be updated to activate the skill.

</td><td>

1.  Provision an instance with 3.1.1 and ServiceNow Otto for Vault 2.2.2 installed.
2.  Open the vault console home page.

 Observe that the AI insights summary card is available, but it shows an error.

</td></tr><tr><td>

Vault Console

 PRB2112833

</td><td>

There are graph issues in AI Insights

</td><td>

If two tables have the same display name, the insights of both tables are combined into a single bar. For other graphs, the display\_name and sys\_id combination is shown. Also, if there's no channel name, then an empty x-axis label is shown.

</td><td>

 

</td></tr><tr><td>

Vault Console

 PRB2113633

</td><td>

Classification drill-down charts lack loading indicators, fail to load some pages, and cut off donut chart content

</td><td>

On classifiable data drill-down charts, no loading indicator appears when filters are applied or a different page is opened. For vault admins and auditors, data fails to load on some pages \(roughly every 800 to 1,000 records\). On classified data drill-down charts, donut chart content isn't fully visible and has no tooltip.

</td><td>

 

</td></tr><tr><td>

Vault Console

 PRB2121188

</td><td>

Data discovery drilldowns in the Vault Console are missing job names and donut count labels, and chart legends are inconsistent

</td><td>

In the Vault Console, the 'Discovered data' drilldown can list multiple rows with the same pattern and dictionary entry. Without the job name, which the classic list shows, users can't tell why the rows repeat.

</td><td>

Navigate to the Vault Console and view the discovery drilldowns.

 Observe that rows in the 'Discovered data' drilldown with the same pattern and dictionary entry don't show the job name. Notice that the 'Discovery status' donut has no count label, and counts and legends aren't consistent across home page graphs.

</td></tr><tr><td>

Vault Console

 PRB2125654

</td><td>

Skipping the classifying data step in Guided Vault doesn't show a confirmation modal

</td><td>

In the Vault Console's Guided Vault, selecting the button to skip the classifying data step skips it without a confirmation modal. A confirmation modal should appear before the user continues.

</td><td>

1.  Navigate to **Vault Console** &gt; **Guided Vault**.
2.  Navigate to the classifying data step.
3.  Select the button to skip the classifying data step.

 Expected behavior: A confirmation modal appears before the user continues.

 Actual behavior: The step is skipped without a confirmation modal.

</td></tr><tr><td>

Vault Console

 PRB2139169

</td><td>

The tools 'Classes protected' graph shows the 'Visualization has not been configured' message

</td><td>

The message is displayed when no classifications are present in privacy. The 'No data available' message should be displayed instead.

</td><td>

1.  Make sure the Privacy Classification tree is empty.
2.  Navigate to the Visit Vault console home page.
3.  Open the tools graph.
4.  Check the 'Classes protected' graph.

 Observe that the following message is displayed: 'This visualization has not been configured yet. Contact your administrator.'

</td></tr><tr><td>

Virtual Agent

 PRB2094376

</td><td>

The Voice Interaction API /messages endpoint returns HTTP 500 for agent messages that are saved but not delivered, and retries return 200 without delivering them

</td><td>

When an agent with the awa\_manager role opens a live voice interaction in the workspace, an extra Observer member is added for that agent. The API then rejects the agent's messages with HTTP 500 'Exception occurred while adding the message: User can not send message', but the messages are saved and don't appear in the live Conversation panel. Retrying returns HTTP 200 without delivering the message, and the issue occurs only when the integration user lacks the admin or interaction\_admin role.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2095470

</td><td>

Voice Interaction API shows agent messages out of spoken order in the call transcript

</td><td>

When a partner integration posts call utterances to the Voice Interaction API, the 'Call transcript' tab shows agent messages after caller messages that were spoken later. Agent messages are ordered by when the instance processed them rather than when they were spoken, and they stay in Pending status.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2107999

</td><td>

UPDATE\_CONTEXT\_VARS doesn't work when used immediately after CREATE\_CONVERSATION

</td><td>

 

</td><td>

1.  Create a conversation using the CREATE\_CONVERSATION action.
2.  Try to update context variables using UPDATE\_CONTEXT\_VARS immediately after creating conversation.

 Observe that it throws an error. Context variables should be updated without any error.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2092886

</td><td>

NLU Chat is unusable at 400% zoom

</td><td>

 

</td><td>

1.  Navigate to any standard chat implementation.
2.  Set the browser to 400%.
3.  Select the chat launcher to open the chat.

 Expected behavior: Users can see messages.

 Actual behavior: The chat is unusable because the launcher takes up half the screen, then in the popover the header and input eat the other half.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2101107

</td><td>

Embedded Enhanced Chat plugin isn't included in the base instance

</td><td>

The Embedded Enhanced Chat plugin \(com.embedded\_enhanced\_chat\) isn't included in the base instance, so it doesn't appear in the list of plugins.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2136845

</td><td>

Embedded enhanced chat doesn't pass language correctly

</td><td>

 

</td><td>

In an embedded implementation, pass the session language.

 Observe that text is not the specified language.

</td></tr><tr><td>

Visual Task Boards

 PRB2099691

</td><td>

The report on vtb\_card table fails with the message, 'Access to this content denied based on report\_view ACLs,' despite the ACL passing

</td><td>

 

</td><td>

1.  Open an Australia instance.
2.  Try to access a VTB based report using a user with the read access to those tables.

 Notice that the report does not display despite the user passing the Deny Unless ACL.

</td></tr><tr><td>

Service Catalog

PRB2152598

[KB3241264](https://hi.service-now.com/kb_view.do?sysparm_article=KB3241264)

</td><td>

Field ACLs are enforced when evaluating reference qualifiers for fields and catalog variables

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Column Level Encryption

PRB2074404

</td><td>

An expanded encrypted query condition can exceed query size limit for large 'IN' clauses or multiple crypto modules

</td><td>

When a field is queried using an 'IN' clause with many values, the encrypted query processing expands each value into conditions for multiple crypto modules. The resulting query condition becomes larger than the supported limit. The encrypted query processing should handle large 'IN' clauses and/or a large number of crypto modules without exceeding the query condition limit.

</td><td>

 

</td></tr><tr><td>

Multi-provider Single Sign-on \(SSO\)

PRB2154012

[KB3240500](https://hi.service-now.com/kb_view.do?sysparm_article=KB3240500)

</td><td>

Single sign-on \(SSO\) fails after upgrading in Australia

</td><td>

After upgrading in Australia, users observe that when the instance tries to redirect to SSO, it immediately fails with logout success.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Server-side scripts

PRB2139593

</td><td>

Script error appears when using an empty string as the array key, and stringifying returns an unexpected object

</td><td>

Users may experience script execution errors when accessing array elements with an empty string key, causing unexpected behavior in server-side scripts. The issue manifests as a RhinoEcmaError indicating 'Cannot find default value for object.' This issue impacts script logging and evaluation, with the empty string key returning a truthy object when stringified, leading to potential data misuse.

</td><td>

Scenario 1:

 1.  Define an array: var a = \['123'\].
2.  Execute gs.log\(a\[''\]\).

 Expected behavior: It logs 'undefined' without an error.

 Actual behavior: It throws RhinoEcmaError: Cannot find default value for object.

 Scenario 2:

 1.  Define an array: var a = \['123'\].
2.  Execute gs.log\(JSON.stringify\(a\[''\]\)\).

 Expected behavior: It logs 'undefined' or null.

 Actual behavior: It logs an object.

</td></tr><tr><td>

PAXE Multi-Record Experience

PRB2096710

</td><td>

There's a loading time difference for the same list and same filters in different languages

</td><td>

The difference can be observed when the user's language is set to 'English' and then changed to any non-English language, such as German or Italian.

</td><td>

1.  Log in to an instance.
2.  Select **Workspace**.
3.  Select the focus-d support agent workspace.
4.  Load the page.
5.  Change the language to German.
6.  Reload the same page.

 Observe the loading time difference.

</td></tr><tr><td>

Server-side scripts

PRB2108394

</td><td>

For replaceAll, the property keys 'name', 'length', and 'arity' are now marked as enumerable

</td><td>

There's a change in behavior between Zurich and Australia on the Rhino engine. In Zurich, a script returns a string for 'OrderNumber'. In Australia, the script errors out with stackoverflow.

</td><td>

 

</td></tr><tr><td>

UX Framework

PRB2088375

</td><td>

Detached in-app tabs aren't released from browser memory in Chrome when unload event handlers are disabled

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Experience Framework - Glide

PRB2141571

</td><td>

'Advanced' checkbox and **Script** fields aren't displayed on the ACL form for the aiux\_experience ACL type

</td><td>

 

</td><td>

1.  Log in as an admin.
2.  Open **System Security** &gt; **Access Control \(ACL\)** &gt; **New**.
3.  Set 'Type' to 'aiux\_page'.
4.  Set 'Operation' to 'read'.

The 'Advanced' checkbox displays.

5.  Change 'Type' to 'aiux\_widget'.

The 'Advanced' checkbox displays.

6.  Change 'Type' to 'aiux\_experience' with 'Operation' as 'read'.

 Expected behavior: 'Advanced' displays, the same as for aiux\_page and aiux\_widget. Selecting it shows the**Script** field.

 Actual behavior: The 'Advanced' checkbox is hidden, and the**Script** field never appears.

</td></tr><tr><td>

Script Includes

PRB2141290

</td><td>

Sys\_script\_include cache flush holds a thread for ~5.3 min during app install on buildtools1, then the instance goes down and AHA triggers

</td><td>

The flush holds a thread for about 5.3 minutes, the node stalls, and AHA failover is triggered. A script include cache flush during an app install should finish in seconds and the instance should stay up.

</td><td>

 

</td></tr><tr><td>

Feature Flag Platform

PRB2150595

</td><td>

User business rules and data policies on feature\_flag\_config can change, block, or undo a delivered flag value, including a kill

</td><td>

When the instance reads and saves flag values sent by the central feature flag service, everything a user has configured on the feature\_flag\_config table runs along with it: business rules, data policies and before-query business rules. Any of them can change a delivered value or stop it from landing. The table has a built-in guard that limits each kind of save to the fields it may change, but it doesn't catch the business rule cases; it treats every change made during the sync's save as the sync's own.

</td><td>

1.  Open an instance with feature flag code turned on \(glide.feature\_flag.enabled is true\) and a delivered Boolean flag whose value is true.
2.  Add a business rule on feature\_flag\_config: 'When before, Update checked, no condition, script: current.setValue\('value', 'true'\);'.
3.  Make the central feature flag service turn the flag off \(send false\).
4.  Run the sync: call Feature​Flag​Config.​run​Sync​Soon\(\)​ from a background script \(or wait for the hourly poll\).
5.  Open the flag's row in feature\_flag\_config.

 Expected behavior: The value is false and the code reads false.

 Actual behavior: The value is still true and code still reads true, even though last\_synced\_on shows the delivery was saved.

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Australia Patch 9 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241750)
-   [Australia Patch 9 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240219)
-   Australia Patch 9 Hotfix 1
-   [Australia Patch 9](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-9.md)
-   [Australia Patch 8m W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241746)
-   [Australia Patch 8m W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240022)
-   [Australia Patch 8 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241745)
-   [Australia Patch 8 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240021)
-   [Australia Patch 8](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-8.md)
-   [Australia Patch 7m W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241741)
-   [Australia Patch 7m W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240020)
-   [Australia Patch 7 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241740)
-   [Australia Patch 7 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240017)
-   [Australia Patch 7](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7.md)
-   [Australia Patch 6m W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241738)
-   [Australia Patch 6m W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240015)
-   [Australia Patch 6m W42 Hotfix 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-6m-W42-hf-1-PO.md)
-   [Australia Patch 6 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241737)
-   [Australia Patch 6 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240014)
-   [Australia Patch 6](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-6.md)
-   [Australia Patch 5c W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241736)
-   [Australia Patch 5c W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240013)
-   [Australia Patch 5b W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241735)
-   [Australia Patch 5b W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240012)
-   [Australia Patch 5](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-5.md)
-   [Australia Patch 4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-4.md)
-   [Australia Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-3.md)
-   [Australia Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-2.md)
-   [Australia Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-1.md)
-   [Australia security and notable fixes](https://www.servicenow.com/docs/r/release-notes/australia-security-notables.html)
-   [All other Australia fixes](https://www.servicenow.com/docs/r/release-notes/australia-all-other-fixes.html)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/available-versions.md)

