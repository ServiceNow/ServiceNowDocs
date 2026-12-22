---
title: Australia Patch 9
description: The Australia Patch 9 release contains important problem fixes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/australia-patch-9.html
release: australia
topic_type: reference
last_updated: "2026-12-08"
reading_time_minutes: 56
breadcrumb: [Patches and hotfixes]
---

# Australia Patch 9

The Australia Patch 9 release contains important problem fixes.

-   **Australia Patch 9 was released on December 8, 2026.**
    -   Build date: 12-03-2026\_1644
    -   Build tag: glide-australia-02-11-2026\_\_patch9-10-30-2026

**Important:** For more information about how to upgrade an instance, see .

For more information about the release cycle, see the [ServiceNow Release Cycle](https://support.servicenow.com/kb_view.do?sysparm_article=KB0547244).

**Note:** This ServiceNow AI Platform® major family release is now available in ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

For a downloadable, sortable version of the fixed problems in this release, click [here](https://downloads.docs.servicenow.com/enus/australia/rn/patches/PRBs-A09.00.xlsx).

Australia Patch 9 includes 176 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-ap9.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Australia Patch 9 includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Australia Patch 9, refer to [KB3234350](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3234350).

## Changes in Australia Patch 9

-   **[Redact sensitive data from documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/data-redaction-documents.md)**

    To hide the Redact PDF button and menu item for plain attachments in Document Viewer, set the **com.snc.documentviewer.attachment\_redaction.enabled** property System Property \[sys\_properties\] table to `false`. \(Document Management documents aren't affected. Takes effect after the page is reloaded.\)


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

Email Notifications

 PRB2088516

</td><td>

Response templates aren't appearing in 'Apply response templates' \(3-dot picker\) when replying to an email in Interaction/CSM Workspace

</td><td>

When a user selects **Reply** on an existing email in the workspace email composer, response templates configured for the parent table don't appear in the 'Apply response templates' \(3-dot menu\) picker, though they display correctly in the right-side 'Response Templates' panel. Reproducible on instances post-Australia and not specific to any custom configuration, group visibility setup, or table.

</td><td>

 

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2100398

</td><td>

Next Experience shell displays a stale 'Leave page' prompt after saving a classic form when the browser doesn't fire unload

</td><td>

After a classic form inside the Next Experience shell is submitted, the next shell navigation or redirect can show the 'Leave page' unsaved-changes prompt although nothing is unsaved. Records save correctly; the prompt is the only problem. Only some users are affected: Chromium-based browsers \(Chrome, Edge\) where the page unload event has been turned off as part of Chromium's gradual unload phase-out. It's not reproducible in Firefox.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Component API

 PRB2056137

</td><td>

In Data Visualization, the 'Not used in any dashboard' card displays incorrect metrics

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Portal Core Widgets

 PRB2082183

</td><td>

The **Send** button in the search bar is enabled even when the cursor is pointed outside search bar with no text in it

</td><td>

The **Send** button inside the 'Typeahead search' widget in the Employee Center homepage remains enabled after the search text is cleared and the mouse pointer is moved outside of the **Search** field.

</td><td>

 

</td></tr><tr><td>

Table Administration and Data Management

 PRB2032949

 [KB3158455](https://hi.service-now.com/kb_view.do?sysparm_article=KB3158455)

</td><td>

Online alter isn't selected if there's a type change through an update set, causing rapid WAL growth

</td><td>

The 'Fix Shadow Table Schema' job triggers the following alter on shadow tables failing and retrying in a loop: 'ALTER TABLE sh$sn\_ind\_tmt\_orm\_product ALTER COLUMN 'u\_product\_order\_item\_id' TYPE SNCVARCHAR\(40\) INT --&gt; SNCVARCHAR\(40\) failing due to impactful\_transaction\_timeout '. As it's failing and retrying in a loop, it causes DB growth to navigate to 90%. It is almost recurring at an interval of every couple of days. Sometimes the job is killed and sometimes it automatically finishes after ~12 hours.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UI Field Administration

 PRB2002879

</td><td>

A staged value change isn't working for styling changes to content in the **html-editor** field

</td><td>

The normalized field value used for comparison leverages textContent, which doesn't account for style changes.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2084728

 [KB3237302](https://hi.service-now.com/kb_view.do?sysparm_article=KB3237302)

</td><td>

There's broken workspaces and dashboards and issues with plugin functionality after an instance clone

</td><td>

Dashboard and data visualization library has been broken after instance clone. This occurs under the following conditions: Instance clone is from the Australia version to the Zurich version \(or vice versa\); it excludes attachment data.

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

Access Analyzer

 PRB2141185

</td><td>

Turn off all Access Auditor Suite scan checks for Access Analyzer

</td><td>

Access Analyzer's Access Auditor Suite currently runs all 8 scan checks \(Inactive users with assigned roles, External users with access to classified data, Empty ACL, Dormant user account, ACLs with entirely invalid roles, Access controls on UI Page, Access controls on Tables, Access controls on CCSI\). These checks must be turned off instance-wide until the scan-performance root cause is fixed. The action is to turn off all 8 scan checks \(and their scheduled jobs\) suite-wide.

</td><td>

 

</td></tr><tr><td>

Access Control

 PRB2087294

</td><td>

A public page in ServiceNow isn't accessible for unauthenticated users in a different language than English

</td><td>

With non-English languages, the survey form isn't loading on the portal and displays an error: 'Buď nejste oprávněni, nebo záznam není platný'. In English it means, 'Either you are not authorized or the entry is not valid for guest/external users'.

</td><td>

1.  Navigate to an instance.
2.  Navigate to a survey table asmt\_metric\_type and make any survey public to test.
3.  Impersonate a guest user/access as a non-logged in user.
4.  Navigate to the ESC portal.
5.  Try to open a survey.

 Expected behavior: The survey page should load on all languages

 Actual behavior: The survey's public page isn't loading on the Czech \(non-English\) language for guest/non-logged in users.

</td></tr><tr><td>

Advanced Work Assignment

 PRB2096697

</td><td>

When upgrading from Yokohama to Australia, the live agent availability check breaks until the update completes

</td><td>

 

</td><td>

1.  Create an instance in Yokohama.
2.  Upgrade to Australia.
3.  During the upgrade, test agent chat.

 Expected behavior: Users are able to request a live agent.

 Actual behavior: Attempting to connect to a live agent produces a 'live agent unavailable' message.

</td></tr><tr><td>

Advanced Work Assignment

 PRB2103268

</td><td>

Agents get work items assigned in the 'Away' and 'Offline' states intermittently

</td><td>

Users must manually opt-in to receive the fix for PRB2103268.

</td><td>

 

</td></tr><tr><td>

Agent Chat

 PRB2123459

</td><td>

Fix the dual channel issue for timeout reason

</td><td>

In Australia, a new inbox-dedicated AMB channel /awa/inbox\_work\_item/ was introduced and old channel /awa/work\_item/ is continued to use for Next Experience subscriptions when inbox desktop notifications are enabled and for openframe use cases. A new work item rejection called 'TIMEOUT\_​DUE\_​TO\_​AMB \_​CONNECTION\_​LOST' is introduced to segregate the timeouts and AMB disconnection scenarios. However, since the timeout job is checking for subscriptions for both channels before deciding to use the new rejection reason, there are cases where the AMB subscriptions are lost from a new inbox channel but are still present for the previous channel. The work item rejections are classified as timeout instead of AMB disconnection. In the cases where the inbox subscription isn't active, the rejection should be classified as TimeOut due to the AMB connection lost.

</td><td>

1.  Enable desktop notifications for an agent.
2.  Have two tabs, one with inbox and one with Next Experience.
3.  Delete the AMB subscription for the 'Inbox' tab.
4.  Notice that when an incoming work item isn't accepted/rejected, a rejection record is created.
5.  Check the rejection reason.

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2139525

</td><td>

Async FDIH tool with GenAI input transformation leaves the user's session impersonating the AI agent; the next request is demoted to guest and the user is logged out

</td><td>

When an off-Glide tool executed in ASYNC-mode goes through the FDIH pre-processor and its inputs the needed GenAI transformation, the request ends while the session is still impersonating the agent's run-as user. The matching restore never runs. The next request on the same session sees the mismatch, Glide ends the impersonation, and the request \(and the user's browser session\) becomes 'guest'. The user's chat or workspace session is dropped mid-conversation. On an instance where a guest fails the 'execute tool' ACLs, the next tool call returns 403 'User Not Authorized / Failed API level ACL Validation'. The tool requests run in the user's own browser session \(same session id for browser and tool calls on both instances\), so the leak affects the live UI session.

</td><td>

 

</td></tr><tr><td>

AI Agents

 PRB2143570

</td><td>

When upgrading to the latest app-itsm-aia, the agent turns inactive, overriding the configuration values

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2121339

</td><td>

True-up the Widget Builder Managed app

</td><td>

 

</td><td>

Compare the Widget Builder Managed app against the latest version.

 Expected behavior: The Widget Builder Managed app is trued-up.

 Actual behavior: Observe that it's out of sync with the latest version.

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2137114

</td><td>

AIExperience​Records​Change​Listener uses GlideRecord query, creating a callstack, which has potential to create lock-order inversion

</td><td>

Lower layer calling into upper layer code is prone to dead lock issues.

</td><td>

 

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2037573

</td><td>

Text search v4 searches don't include a child table's column in the list view for CMDB tables

</td><td>

When searching for a table, it includes all columns in the current table, not including child tables' columns. This usually isn't an issue when searching in the parent table list view, since the parent list view only contains the parent list view column. But for cmdb\_ci, people have the 'name' column on both cmdb\_ci and its child table. The child table's column is overriding the parent table's column with the same name.

</td><td>

1.  Have ts\_index\_name for cmdb\_ci\_appl and make it as v4 format.
2.  Verify that CMDB has text\_index = true in the sys\_dictionary table.
3.  Navigate to the cmdb\_ci\_appl table.
4.  Find a record which has non-empty **Name** field.
5.  Navigate to the cmdb\_ci list view.
6.  Search for the **Name** field value.

 Notice that the record isn't returned.

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2108001

</td><td>

The AI Search preview 'Text only view' displays no regular search results, and 'Generate Regular Search Results Templates transform' returns no items when no search application is given

</td><td>

In AI Search Preview \(/​now/​ais-​preview-​utility/​preview\)​,​ 'Text only view' \(preview by search profile\) shows only Genius results. The server returns hits, but searchResultsTemplates.items is \[\], so 'Preview all search results' displays the empty state. Each search logs: 'No Search Context Config ID provided as input to Generate Regular Search Results transform'.

</td><td>

1.  Log in as an admin.
2.  Open /​now/​ais-​preview-​utility/​preview.​
3.  Choose 'Text Only View'.
4.  Choose the search profile 'Service Portal Default Search Preview'.
5.  Search for 'email'.

 Expected behavior: Regular result cards.

 Actual behavior: Only the Genius card is shown, regular results are empty, and the error is logged in syslog.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2090197

</td><td>

RW WatcherCache throws/logs a caught NullPointerException on every persisted-responder sync-on-restart event

</td><td>

The impact is cosmetic but noisy. It fires on every real node restart and every InstanceStateManager transition to ONLINE, on every node in the cluster, each time logging a warning and full stack trace. The intended orphan-responder cleanup still runs correctly beforehand; cache eviction still completes; the exception is fully swallowed and doesn't propagate to Cluster​Cache​Synchronizer/​Cache​Flush​Synchronizer,​ so no other flush-chunk entries are affected. There's no data-integrity or functional regression. It's pure log noise that trips stack-trace-based alerting/monitoring.

</td><td>

 

</td></tr><tr><td>

Attachments to Records

 PRB2057344

</td><td>

An attachment preview overlay is missing a background color when Document Viewer is turned off, and it causes **Close**, **Delete**, and **Download** buttons to become imperceivable in Workspace

</td><td>

When Document Viewer is turned off instance wide via the com.snc.documentviewer. enable\_document\_viewer' system property, the attachment preview falls back to a light DOM overlay instead of mounting the 'sn-document-viewer' web component. On the Zurich release, this fallback overlay carries 'background-color: rgba\(0, 0, 0, 0.85\)', giving the preview a consistent opaque backdrop. On the Australia release, the same element has no 'background-color' set. As a result, whatever page content sits behind the overlay \(navigation bar, banners, other open windows\) shows through, and the **Close**, **Delete**, and **Download** buttons rendered on the overlay become difficult or impossible to see depending on what is behind them.

</td><td>

1.  Document Viewer must be turned off instance wide \(create or set the system property 'com.snc.documentviewer. enable\_document\_viewer' to 'false'\).
2.  On an Australia instance, log in as a user with sufficient rights to open an incident in Service Operations Workspace.
3.  Open any incident record in Service Operations Workspace.
4.  Open the **Attachments** panel.
5.  Select an attachment. If there is no attachment, attach one in the incident.
6.  Select the attachment to open the preview overlay.

 Expected behavior: The attachment preview overlay renders with an opaque background \(background-color: rgba\(0, 0, 0, 0.85\), as present on Zurich\), so the **Close**, **Delete**, and **Download** buttons remain visible against a consistent backdrop regardless of the page content behind the overlay.

 Actual behavior: No background-color applied. The overlay renders transparent; underlying page content shows through, and the **Close**, **Delete**, and **Download** buttons become imperceivable in places.

</td></tr><tr><td>

Audit History

 PRB2074184

</td><td>

Unable to locate the **Generate Estimate** button in the Audit Management Console

</td><td>

 

</td><td>

1.  Navigate to Audit Management Console in the left navigation.
2.  Open any table.
3.  Select the **Retention** tab.
4.  Select the **Automatically Purge Audit Records** toggle.
5.  Select **Value** from the menu.

 Expected behavior: The 'Generate Estimate' section should be displayed.

 Actual behavior: The 'Generate Estimate' section isn't displayed.

</td></tr><tr><td>

Authentication

 PRB2123096

 [KB3229041](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229041)

</td><td>

client-certificate \(mTLS\) authentication is unreachable on GIG-dispatched requests as AdaptedHttpServletRequest never sets javax.​servlet.​request.​X509​Certificate,​ causing 401 errors for all cert-auth clients \(ATF cloud runners\)

</td><td>

When GIG is enabled, every client that authenticates by X.509 client certificate receives HTTP 401. The ADC verifies the certificate correctly and forwards it in the X-Client-Cert header, and gig-server forwards that header verbatim to Glide. Glide then fails to use it, because its mutual-auth entry point gates on a Tomcat-connector-only request attribute that does not exist on a GIG-dispatched request. ATF cloud runners could not authenticate. 937 distinct transactions failed certificate lookup; 766 HTTP 401 responses on /​api/​now/​sn\_​atf\_​tg/​is\_​test\_​gen\_​started.​ Zero cloud runners registered in sys\_atf\_agent for the GIG-enabled run. ATFResource​Locker.​waiting​For​Cloud​Runner\(\)​ therefore never cleared, and the suite ended with 1,186 tests 'Test execution canceled by System'. The identical suite with GIG turned off on the same instance registered runners normally \(346 sys\_atf\_agent records\) and produced 0 cancellations from this cause.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Automated Test Framework \(ATF\)

 PRB2080594

</td><td>

Add gating for enable/disable code coverage in server side steps

</td><td>

ATFCodeCoverageProcessingJob is inserted after disabling code coverage.

</td><td>

1.  Disable code coverage.
2.  Run an ATF test.

 Expected behavior: The ATFCodeCoverageProcessingJob should not be in the sys\_trigger.

 Actual behavior: The ATFCodeCoverageProcessingJob is inserted.

</td></tr><tr><td>

Base Asset Management

 PRB2086057

 [KB3157107](https://hi.service-now.com/kb_view.do?sysparm_article=KB3157107)

</td><td>

The system property 'glide.​itam\_​ update\_​ci\_​ status\_​from\_​ritm' is reset to true on an Australia upgrade

</td><td>

When this property is turned on, any update to the configuration\_item field on a requested item \(RITM\), whether through manual updates, catalog client scripts, integrations, bulk operations, or other mechanisms, causes the associated CI to be reset to 'Pending Install' and reassigned to the RITM's 'Requested For' user, regardless of the CI's actual deployment or assignment state. As a result, actively deployed or correctly assigned assets may be unintentionally reverted to 'Pending Install' and reassigned to an incorrect user simply because the configuration\_item field was modified on an unrelated RITM. This behavior is likely why new installations default the property to false, while upgraded instances retain the legacy true setting for backward compatibility.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Base Asset Management

 PRB2112124

</td><td>

A model category update fails with 'Invalid 'Install base item class' selected' when the current application is in global

</td><td>

On Australia and later, the class dropdowns on model category only display classes from the application currently being worked in. Classes from other applications don't appear, or can't be saved.

</td><td>

1.  Provision an instance with 'Customer Install Base Management' installed, and a model category record \(cmdb\_model\_category\) whose install base item class \(install\_base\_item\_class\) is 'Install Base Item \[sn\_install\_base\_item\]'.
2.  Log in as an admin.
3.  Set the application picker to 'global'.
4.  Navigate to cmdb\_model\_category.list.
5.  Open 'Test Plan \(IB Scope Only\)- New'.

The application \(sys\_scope\) displays 'global', and 'Install base item class' displays 'Install Base Item \[sn\_install\_base\_item\]'.

6.  Edit any field.
7.  Select **Update**.

 Expected behavior: The record saves.

 Actual behavior: The update is rejected and two error banners appear.

</td></tr><tr><td>

Basic Authentication

 PRB2108746

</td><td>

Basic Authentication restriction gate increments sys\_user.failed\_attempts and can lock out users with valid credentials

</td><td>

When SNCRestrict​ Basic​Auth​User​ Authentication​Gate. ​is​Allowed\(\)​ denies a Basic Auth API call, the platform treats the denial as an invalid password. It fires the login.failed event, and the 'SNC User Lockout Check with Auto Unlock' script action increments sys\_user. failed\_attempts. After glide.user. max\_unlock\_attempts denials \(default 5, so lockout happens on the 6th\), the user gets locked\_out = true. The gate only runs after the password \(and MFA\) check has succeeded, so every increment comes from a request with valid credentials that was blocked by policy. The affected users are interactive \(Normal / LDAP\) users, so they also get locked out of the UI. When enforcement turns on, any leftover integration, script or tool still using an interactive user's credentials will lock that user out of the UI after a few calls, potentially for many users at once on the enforcement date. There's misleading audit and security telemetry: failures are recorded as INVALID\_PASSWORD and each denial produces two failure events, which can trigger brute-force or credential-stuffing alerts for requests with valid credentials. There's inconsistent with Auth Policy denials, which already avoid loginFailed\(\).

</td><td>

 

</td></tr><tr><td>

Cloud Provisioning and Governance

 PRB2073048

</td><td>

Cloud Event handlers fail after a Zurich upgrade due to the run\_handler\_script field type

</td><td>

Cloud Event handlers fail to execute after upgrading in Zurich, returning the error 'Error running event handler'. Investigation identified that the 'run\_handler\_script' field in the sn\_cmp\_cloud\_event\_handler table is incorrectly typed as 'String' instead of 'Script', triggering a security restriction that prevents cross-scope script evaluation. Splunk log errors: 'WARNING: Security restricted: GlideScopedEvaluator: Prohibited non-script-typed field cross-scope evaluation, field 'run\_handler\_script' has type 'string'.

</td><td>

 

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2140076

 [KB3234619](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234619)

</td><td>

An upgrade can stall in the fix script sys\_​script\_​fix\_​ 63fb4f7d47 c7431078d 1f43c736d43c2 on instances with a large sys\_audit

</td><td>

Some upgrades may take a long time when processing CMDB identification comparison records. On instances that have IRE comparison data \(created when static vs. dynamic identification comparison is enabled\), the upgrade may appear stuck. This is most likely when the audit history is large. During the upgrade, a CMDB fix script fills in new display fields on existing comparison records. On instances with large audit history for the related configuration items, this step can run for many hours or days and delay the upgrade.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

CMDB Query Builder

 PRB2020428

</td><td>

CMDBGroup. getAllCIByDomainId silently under-populates svc\_ci\_assoc when start-node pagination crosses multiple batches

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2082455

</td><td>

Updates in cmdb\_multisource\_data bypass the statement batcher and defeat db\_in\_place\_update

</td><td>

On a large mixed-workload performance instance, a single update against cmdb\_multisource\_data executed 84,090,689 times in a 13.95-hour window \(1,674/sec sustained\) and is believed to be the instance's largest single generator of WAL, contributing to read-replica lag. Two independent problems make each of these writes far more expensive than it needs to be: 1. The write is not eligible for the in-place update optimization. 2. The write never enters the statement batcher. Measured impact in the 13.95h window: ~2.2 database backends continuously executing this statement plus ~1.8 backends parked waiting on the application between round trips; estimated ~100 GB of WAL excluding full-page images. Approximately 93% of observed consecutive updates to the same row changed nothing but last\_discovered, so the large majority of this write volume carries no new information.

</td><td>

 

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2114011

</td><td>

A de-duplication task changes to a 'complete' state even when a related items merge fails

</td><td>

retVal is overridden with the last row inside RelatedItemMerger. This can cause the code to think all related items are successfully merged \(even if the ones in between fail, and the last one succeeds\).

</td><td>

1.  Create two servers with the same serial number ABC123 and names 'Server A' \(kept\) and 'Server B' \(duplicate\).
2.  Create a de-duplication task containing both servers.
3.  Create incidents with Configuration Item = Server B, with one incident with the **Short Description** 'FAIL' and three incidents with the **Short Description** 'OK'.
4.  Create a 'before update' business rule on the incident with the condition that the **Short Description** is 'FAIL' and set the script: as current.setAbortAction\(true\);.
5.  Check that reconcile\_​duplicate\_​related\_​table\_​config has no row for the incident with 'ignore errors' on.
6.  Remediate the task.
7.  Select **Server A** for the main CI.
8.  In related items, select only **incidents**.
9.  For the duplicate action, select **Delete**

 Expected behavior: The FAIL incident still points to Server B. The work notes report a related-items merge error. The delete is aborted, so Server B still exists. The task ends in closed-pending / complete-with-error.

 Actual behavior: The work notes say 'Successfully merged related items'. Server B is deleted. The FAIL incident points to a CI that no longer exists. The task closes as complete.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2119178

 [KB3234971](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234971)

</td><td>

Certification tasks aren't generated when re-running a policy

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Content Experiences

 PRB2087836

</td><td>

News results aren't rendered correctly for non-admin users and links to the platform record URL instead of the portal page

</td><td>

News results aren't rendered with the correct EVAM template and links resolve to the platform record URL instead of the portal page for users without elevated roles, and it gives an error: 'Security constraints prevent access to requested page'.

</td><td>

 

</td></tr><tr><td>

Content Experiences

 PRB2088225

 [KB3160300](https://hi.service-now.com/kb_view.do?sysparm_article=KB3160300)

</td><td>

The 'RSVP Confirm' email sends incorrect company event start/end times after Content Publishing, Content Experience and Content Analytics were upgraded to their latest versions

</td><td>

After updating Content Publishing, Content Experience and Content Analytics to their latest versions \(around 4:45pm ET on 8/26/26\), the user started receiving emails with incorrect date/time/timezones. Emails created before the plugin upgrade on 8/26 display the correct date/time in EDT. Emails created after the plugin upgrade on 8/27 display the incorrect time \(not just a time zone difference\), followed by EST EDT.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Content Publishing

 PRB1991239

</td><td>

The **Preview Content** button isn't displaying a approval request on the 'ToDos' page on ESC

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Content Publishing

 PRB1994607

</td><td>

Text goes backwards in the Content Library's Content Editor text block

</td><td>

When editing text in the Rich Content Editor's text block, the text is entered from right to left \(RTL\) instead of the expected left‑to‑right direction.

</td><td>

1.  Navigate to **Content Publishing** &gt; **Content Library** &gt; **Create New**.
2.  Create a rich content.
3.  Open the editor.
4.  Add a text.
5.  Align to center.
6.  Highlight the text and select **I** \(italicized\).
7.  Highlight the text and select **B** \(bold\).
8.  Select outside the text component in the blank canvas.
9.  Edit the text by select the text component within text component.

 See that the entered text goes backwards \(right to left\).

</td></tr><tr><td>

Contract Management

 PRB2097009

 [KB3222919](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222919)

</td><td>

Missing field-level write ACLs on ast\_​contract\_​instance.​ast\_​contract and ast\_contract\_instance.ci\_item block non-admin users from adding CIs to contracts via Asset Workspace

</td><td>

When a non‑admin user \(for example, a user with the contract\_manager role\) tries to add a CI to the 'Assets Covered' related list of a contract in Asset Workspace, a 'Successfully added x items to the list' message displays, but no CI\(s\) are add\(ed\) to the list. This behavior is caused by missing field‑level write ACLs on the ast\_​contract\_​instance.​ast\_​contract and ast\_contract\_instance.ci\_item fields, which are now enforced by the platform's security checks.

</td><td>

 

</td></tr><tr><td>

Contract Management

 PRB2124576

 [KB3237459](https://hi.service-now.com/kb_view.do?sysparm_article=KB3237459)

</td><td>

The **Save** on a 'Contract' form inflates currency values by 100

</td><td>

Users may experience an issue on the 'Contract' form in Contract Management. When a user's language and region use a comma as the decimal separator \(for example, German-Austria or Portuguese-Brazil\), the payment amount, tax cost and total cost can be multiplied by 100 after the contract is saved. For example, 1.234,50 can become 123.450,00. This can lead to incorrect contract values.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Customer Central

 PRB2113156

</td><td>

The 'Customer History' search ignores a custom date range

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Customer Service Management Workspace

 PRB2145416

</td><td>

Update the Customer Central version in Customer Service Management Workspace for true-up

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Customer Success Management

 PRB2106197

</td><td>

The **Save details** UI action does not trigger any alerts or info messages

</td><td>

 

</td><td>

1.  Create an onboarding case with the sn\_acct\_lc.agent role.
2.  Complete the steps until testing and training phase.
3.  Navigate to first activity in testing and training phase\( Go-Live Change Request\)

 Observe that in when trying to change the stage to assess it, this requires the assignment group to not be empty, but the field is not visible in the activity form. Instead, it is present once opening the record. After the state change, there is no info message to show the state change was successful.

</td></tr><tr><td>

Database Persistence - Data Dictionaries

 PRB2067156

</td><td>

Child tables don't inherit all\_tables.\* attributes on table per partition \(TPP\) tables

</td><td>

 

</td><td>

1.  Add the 'all\_​tables.​allow​Huge​Alter=​true' attribute on CMDB \(or any other tpp table\).
2.  Get a child table and look up the attribute.
3.  The child table should inherit the attribute.

</td></tr><tr><td>

Database Persistence - Data Dictionaries

 PRB2088721

</td><td>

On Oracle databases, reference fields on table per partition \(TPP\) tables don't reuse existing columns because of a data type mismatch

</td><td>

On instances using an Oracle database, adding a reference field to a child table of a Configuration Management Database \(CMDB\) table doesn't reuse existing eligible database columns. Instead, a new column is created, because the database reports existing reference columns with a different data type than the new field.

</td><td>

Create a child table of the cmdb or cmdb\_qb\_result\_base table that includes a reference field.

 Notice that none of the existing eligible base instance columns are selected for reuse, and a new column is created instead.

</td></tr><tr><td>

Database Persistence - Data Dictionaries

 PRB2097064

</td><td>

Increasing precision in combination with a scale on decimal causes a schema change to fail due to an impactful transaction timeout

</td><td>

Increasing the scale of a decimal field on a table with millions of rows can cause the schema change to fail because it times out.

</td><td>

1.  Add a decimal column test\_decimal to a table.
2.  After insertion, change the scale by adding an attribute scale such that 'scale=4' and up the length by 1 to 16.

 Observe it's not an online alter. While this change should pass on the local, it will fail when on financial clients with millions of rows.

</td></tr><tr><td>

Database Persistence - Graph

 PRB2034830

</td><td>

Graph queries against cmdb\_ci must consider legacy cases that don't extend from CMDB

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Database Persistence - Graph

 PRB2096105

</td><td>

GlideRecordDynamic drops readable rows when security filtering crosses the preloaded cache boundary

</td><td>

Glide​Record​Dynamic.​load​Row​From​Table\(\)​ calls precache\(\) only once before entering its security-filtering loop. When consecutive rows fail Row​Security​Analyzer.​check​Access\(\)​,​ the loop increments fCurrentRow without refreshing the cache. Once fCurrentRow &gt; fPreCachedRowNum, later rows are checked against the previous cache window. Their sys\_ids are absent from the cached GlideRecord, so gr.find\(\) returns false, unable to retrieve the record, and the complete row is dropped, even when the user has read access. This causes incomplete and potentially inconsistent results depending on row order, query limit, and ACL distribution.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Graph

 PRB2126660

 [KB3233450](https://hi.service-now.com/kb_view.do?sysparm_article=KB3233450)

</td><td>

CMDB Query Builder V2 returns incomplete results for multiple 'Class is a' conditions joined by an 'OR'

</td><td>

When a node filter contains multiple 'Class is a' \(INSTANCEOF\) conditions joined by an 'OR', Query Builder V2 generates a query containing only the first branch. The remaining branches are silently dropped, resulting in incomplete results.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2059147

</td><td>

Allow users to run new Data Anonymization jobs even when a previous job has resulted in an error

</td><td>

If an anonymization jobs goes into an 'Error' state, an attempt to start any new anonymization job fails. This is because the job in the 'Error' state is considered as a 'conflicting job' as long as the rollback context associated with it is still valid. The only action a user can take at this point is to rollback the error job and then start the new job. In case the user wants to ignore the job in error \(and leave the partially anonymized data as it is\) and proceed with running a new job, it's not allowed due to the validation mentioned above. This creates an ability to mark an 'Error' job as 'Complete', which makes starting a new job possible.

</td><td>

1.  Run an anonymization job that results in an error state.
2.  Make sure rollback context is created as partial data was anonymized.
3.  Make sure rollback is still valid \(not expired\).
4.  Try to run another anonymization job \(with conflicting fields\).

 Observe an error message about a conflicting job is displayed and the new anonymization job couldn't be run.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2079238

</td><td>

Now Assist and Data Kit anonymization fails

</td><td>

Now Assist and Data Kit anonymization fails because of empty data pattern in the 'advance' policy. This is caused if there's an app compatible with multiple platform versions and policy xmls refer to an outdated 'Data pattern' table.

</td><td>

An app ships an XML with an outdated 'Data pattern' table.

 See that the existing fix script fails to fix such data pattern on those app upgrade.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2114151

</td><td>

DataPrivacyAPI channel calls using Named Entity Recognition \(NER\) patterns fail when the 'include mapping' flag is set to true

</td><td>

For NER processing, regex masked data is sent for scanning. However, when the response is evaluated and the substring match is performed on NER output, instead of using regex masked data, it used original input, which is shorted length if 'includeMappings: true' is requested in the API call.

</td><td>

 

</td></tr><tr><td>

Data Snapshots

 PRB2094452

</td><td>

StackOverflowError in AnalyticsSourceLoader during a partial upgrade

</td><td>

On a multi-node instance with data snapshots installed, upgrading from Zurich to Australia can cause a node to fail with a StackOverflowError. This happens when a cache flush or AnalyticsSource cache refresh occurs during the upgrade. AnalyticsSourceLoader keeps trying to add hierarchy metadata in a loop for a column that isn't present.

</td><td>

1.  Provision an instance with multiple nodes and data snapshots installed on the Zurich release.
2.  Enable a few indicators.
3.  Verify that a few data snapshots records exist.
4.  Upgrade the instance to Australia.

 Expected behavior: When the column isn't present, AnalyticsSourceLoader exits without adding hierarchy metadata.

 Actual behavior: AnalyticsSourceLoader keeps trying to add hierarchy metadata in a loop and fails with a StackOverflowError.

</td></tr><tr><td>

Demand Management

 PRB2124753

 [KB3234775](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234775)

</td><td>

An error is during every update/delete operation on dmn\_demand records

</td><td>

The error message: 'Conditon 'Condition: \(!Glide​Plugin​Manager .​is​Active\('sn\_​align\_​ws'\)​ \|\| !new sn\_​align\_​ws. ​Demand​Smart​Assessment​Utils\(\)​.​ is​Smart​Assessment​Applicable \(current.​get​Unique​Value\(\)​\)​\)​;​ Filter Condition: stateVALCHANGES ^state=-4^EQ' in business rule 'Populate Metric Results' on dmn\_demand: MM\_ZurichDemandTest2 evaluated to null; skipping business rule'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Document Viewer

 PRB2127290

</td><td>

The **Redact PDF** button appears when the document is viewed using the Document Viewer

</td><td>

There is inconsistent visibility of the **Redact PDF** button in the Next Experience Document Viewer.

</td><td>

Select the **View** option for any attached PDF document.

 Observe the **Redact PDF**button.

</td></tr><tr><td>

Dynamic Scheduling

 PRB2115816

</td><td>

Dynamic Scheduling isn't assigning agents when the 'Capacity' plugin is active for the tasks with break embedding enabled

</td><td>

Dynamic Scheduling fails to assign agents for tasks with embedBreak \(break-embedding\) enabled while the 'FSM Capacity Management' plugin is active. Affected tasks incorrectly fail with 'No work blocks are available for the specified time window. The task cannot be scheduled' even though a valid work block had already been found for an agent.

</td><td>

1.  Install the 'Capacity' plugin.
2.  Enable break embedding for one of the tasks.
3.  Select **Auto assign** \(DS based\).

 Check that it's unable to assign the task to agents, even agents that have proper work schedules which can accommodate the task.

</td></tr><tr><td>

Dynamic Schema

 PRB2086695

 [KB3231116](https://hi.service-now.com/kb_view.do?sysparm_article=KB3231116)

</td><td>

The platform gloms string fields to the Dynamic Schema JSONB column of a dynamic\_attribute\_store field, which causes errors as non-JSON strings can't be stored in JSONB columns

</td><td>

The Dynamic Schema product added a new type dynamic\_attribute\_store which stores JSON data, the attributes of which can be queried and updated via Glide. In sys\_glide\_object, this type extends String. MariaDB is not impacted as it doesn't have a JSON specific column type and the platform uses mediumtext. However, on RaptorDB, there's a JSONB datatype which has specific support/optimizations for JSON content and rejects non-JSON formatted strings. When a new string field is added, if it is glommed to a JSONB column, then it appears broken to the end user who is attempting to store arbitrary non-JSON string values.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Flow Engine

 PRB2141728

</td><td>

Flows on a parent table with 'Run on current and extended tables' don't fire for child-table records when the record trigger cache is on

</td><td>

 

</td><td>

1.  Create a table child task \(child\_task\) that extends a task.
2.  Don't create any flow or trigger on child\_task.
3.  Create and activate a flow Run\_onExtended\_Flow with:
    1.  Trigger: Created or Updated on Task
    2.  Condition: Short description contains Test
    3.  Run Trigger: For every update
    4.  Advanced Options: Run on current and extended tables
    5.  Action: Log info
4.  Set the system property com.​glide. ​flow\_​trigger.​ disable\_​record \_​trigger\_​cache to false.
5.  Create a child\_task record with Short description Test 1.
6.  Update that record.
7.  Open **Flow Designer** &gt; **Executions** \(or sys\_flow\_context.list\) and filter on Run\_onExtended\_Flow.

 Expected behavior: The flow runs once for the insert \(step 5\) and once for the update \(step 6\).

 Actual behavior: The flow doesn't run for either the insert or the update.

</td></tr><tr><td>

GraphQL API

 PRB2073825

</td><td>

GraphQL doesn't allow snc\_external access if the gateway API \(/api/now/graphql\) is made private

</td><td>

Added a new system property, glide.​graphql.​ require\_​snc\_​internal \(default: true\), to control whether the GraphQL API \(/api/now/graphql\) requires the internal role. When glide.​graphql. ​allow\_​public\_​ rest\_​service\_​access is false, authenticated external \(snc\_external\) users were rejected with 'External User Not Authorized'. Set glide.​graphql.​require\_​snc\_​internal to false to allow those users. The default behavior is unchanged.

</td><td>

Set the system property glide.​graphql. ​allow\_​public\_​ rest\_​service\_​access to false.

 Notice that any inbound graphql call from an authenticated but non-internal user \(snc\_external\) fails with: '\{'error':\{'message': 'External User Not Authorized', ​'detail':​''\}​,​'status':​'failure'\}​'.​

</td></tr><tr><td>

HR Service Delivery

 PRB2068391

</td><td>

The HRSD AI agent run-as user has no configuration to bypass COE security policies

</td><td>

The run-as user of the HRSD AI agent and has no way to bypass COE security policies, so HR case rows are stripped at runtime and the agentic workflow returns no similar records.

</td><td>

1.  Create a COE Security Policy \(sn\_​hr\_​core\_​ coe\_​security\_​policy,​ Type = Read\) covering some existing HR cases.
2.  Impersonate the agent and list sn\_hr\_core\_case.

Observe that the rows are gated by the policy are not returned.

3.  Run the 'Predict service and transfer HR Cases' agentic workflow test against one of those HR cases.

 Observe this results in no similar HR cases being returned.

</td></tr><tr><td>

Impact Foundations

 PRB2125987

</td><td>

Glide scripts are required for Impact data transport between a user's instance and an Internal Impact \(IDI\) instance

</td><td>

A transport mechanism is being released for Impact onboarding and offboarding. It replaces the existing transport mechanism, which uses Service Bridge and fails often for users during onboarding and offboarding. The new transport needs two global scripts to support onboarding and offboarding.

</td><td>

 

</td></tr><tr><td>

Key Management Framework \(KMF\)

 PRB2037034

</td><td>

Instance PKI Certificate Generator fails with 'badly formatted directory string' due to non-RFC-compliant DN escaping in X500ValueEscaper

</td><td>

KMF's X500​Value​Escaper.​dquote​If​Necessary\(\)​ produces RFC-noncompliant DN strings by wrapping comma-containing values in double quotes and escaping inner quotes with backslash \(\\'\), which violates RFC 4514 standards. BouncyCastle's strict RFC 4514-compliant X500Name parser correctly rejects these malformed strings during DN reconstruction.

</td><td>

 

</td></tr><tr><td>

Key Management Framework \(KMF\)

 PRB2078585

</td><td>

Key Management Framework \(KMF\) issuance forces all RDN values to DERUTF8String, breaking DER of parsed certification names and risking name-chaining failures

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Knowledge Management

 PRB2069976

 [KB3155628](https://hi.service-now.com/kb_view.do?sysparm_article=KB3155628)

</td><td>

The **Comments** field in the kb\_feedback table isn't converting special characters

</td><td>

In the **Comments** field in the kb\_feedback table, if the comments section is entered with any special characters, ASCII is generated.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Knowledge Management

 PRB2088639

</td><td>

Opening a knowledge article from Premium Chat sources allows horizontal scrolling on mobile Safari, causing a poor user experience despite having no large images or text

</td><td>

The issue only happens on iOS Safari. There's no such issue on Android Chrome.

</td><td>

1.  Log in to an instance.
2.  Open a portal with Premium Chat turned on.
3.  Search for 'What's spam'.
4.  Select the source link that opens the KB article.
5.  Try scrolling the KB article in different directions.

 Expected behavior: The KB article should only be scrollable vertically, to align with mobile scrolling behavior.

 Actual behavior: The KB article can be scrolled horizontally, causing poor user experience.

</td></tr><tr><td>

List Administration

 PRB1940372

</td><td>

A cache issue where the influx of hash = -1962423347 SELECT sys\_ui\_list0.\`sys\_id\` FROM \(\(sys\_ui\_list sys\_ui\_list0 query when incident\_list.do transactions are active

</td><td>

 

</td><td>

 

</td></tr><tr><td>

List Controller

 PRB1975958

</td><td>

Non-admins are unable to access the 'LIST' page in the CSM/ FSM workspace when the user does not have access to the first category displayed on the list

</td><td>

When opening the CSM workspace and the list page, no lists open. The page shows the following error: 'Exception encountered processing path: /​Glide​List​Layout\_​Query/​get​List​Layout - You do not have access to this table.' This occurs only when the user does not have read access to the first list on the page.

</td><td>

1.  Log in to an instance.
2.  Create a table in the sys\_db\_object table. For example, snc\_list\_issue and make sure to create an access control so only users with a certain role, such as snc\_list\_issue\_user\_role, has read access to this table.
3.  As an admin user, create a sys\_ux\_list\_category record for CSM workspace with the order -999999.
4.  Create a sys\_ux\_list record for CSM workspace for the table created in Step 2 with the category from Step 3.
5.  Create a user with the snc\_internal role and the sn\_customerservice\_agent role. Do not assign the new role snc\_list\_issue\_user\_role created.
6.  Create a sys\_ux\_applicability record with just the snc\_internal role.
7.  Create a corresponding sys\_ux\_applicability\_m2m\_list record.
8.  Assign it to the list created in Step 4.

 Expected behavior: The page shows all lists and categories the user has access to. When opening the specific list the user doesn’t have access to, it should display an error.

 Actual behavior: The lists or categories that the user has access to don’t show up at all, and the page displays error.

</td></tr><tr><td>

Local DB Login

 PRB2115916

</td><td>

Deep link is lost after a local login when the session switches nodes, and the user lands on the default home page instead of the requested URL

</td><td>

After a local \(username/password\) login that started from a deep link, the user lands on the default home page \(/now/nav/ui\) instead of the requested URL. The user is logged in; only the deep link is lost. No error is logged. When login\_redirect.do is served by a different node, the user lands on the default home page. The user is still logged in; only the deep link is lost. When both requests are served by the same node, the deep link works.

</td><td>

 

</td></tr><tr><td>

Mobile Platform

 PRB2096328

</td><td>

Logo read is blocked for non-admin users

</td><td>

sys\_sg\_logo has create/write/delete ACLs scoped to the mobile\_admin role, but no corresponding read ACL for that role. Read access relies solely on the existing deny-unless-authenticated ACL, which only suppresses an explicit deny and never grants access by itself. On instances with glide.sm.default\_mode=deny \(the shipped default\), that left sys\_sg\_logo readable only by admin via the global default-deny record/\*/read wildcard ACLs. mobile\_admin users could not open or view the 'New' form \(rendered completely empty\) despite create/write being correctly granted. This adds an explicit, role-gated allow read ACL for mobile\_admin \(plus its role link\), matching the table's existing create/write/delete pattern.

</td><td>

1.  On an instance with glide.sm. default\_mode=deny \(default\), identify a table whose only read ACL is decision\_type=deny, security\_​attribute=​ User​Is​Authenticated \(sys\_id 239bdf0c 47d23110ba 46ff58936d4330\)​,​ with no other read ACL on the table \(for example, sys\_sg\_logo, sys\_sg\_mobile\_builder\_config\).
2.  Log in or impersonate as any non-admin user \(the role is irrelevant, as it reproduces even with zero roles\).
3.  Open the table's list view or attempt new GlideRecord\(table\).canRead\(\).

</td></tr><tr><td>

Multi-provider Single Sign-on \(SSO\)

 PRB2120523

</td><td>

A node switch after multi-factor authentication completion breaks SSO single logout

</td><td>

No LogoutRequest/end\_session is sent \(SAML, OIDC\).

</td><td>

 

</td></tr><tr><td>

Now Assist Nextwave Experience

 PRB2096461

</td><td>

The NextWave Live Agent continues showing the routing spinner after the agent has accepted and joined the conversation from a custom topic

</td><td>

 

</td><td>

1.  Open Premium Chat.
2.  Invoke a custom topic configured to connect to a Live Agent.
3.  Trigger the Live Agent handoff from the custom topic.
4.  From the agent side, accept the incoming conversation.
5.  Verify that the agent successfully joins the conversation.

 Observe that in the client-side Premium Chat UI, 'Routing you to a live agent…' continues spinning and the estimated wait time remains visible even though the agent has already joined.

</td></tr><tr><td>

OAuth

 PRB2112901

</td><td>

The **Active** checkbox is unchecked for oauth\_admin, and changes to OAuth Application User aren't saved

</td><td>

Two issues were found on the client credentials integration page in Inbound Integrations. 1. A user with only the oauth\_admin role sees the active checkbox unchecked on an active integration. An admin sees it checked on the same record. 2. Changing an OAuth Application User on an existing integration shows the success message, but the change is not saved. The same change on the classic Application Registry form saves correctly.

</td><td>

 

</td></tr><tr><td>

OAuth

 PRB2128088

</td><td>

OAuth traffic can't be rate-limited per user, allowing a single caller to abuse API traffic without throttling

</td><td>

The ADC/network team enforces per-user rate limits by mapping each authenticated request to its user. For OAuth-authenticated requests, Glide doesn't return any caller identifier, so the ADC cannot map the bearer token to its user. As a result, OAuth traffic bypasses the per-user rate limiting already applied to basic auth — a single OAuth client can issue requests at an unbounded rate, enabling rate limit abuse and potential denial-of-service impact on the instance.

</td><td>

1.  Send a request authenticated with a valid OAuth access token.
2.  Inspect the response headers.

</td></tr><tr><td>

OneExtend

 PRB2117273

</td><td>

OneExtendService Off-Glide execution of the Record Summarization capability returns a null transaction ID, breaking mobile summarization and resolution notes flow

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2091386

</td><td>

OutOfMemoryError parses a large global dashboard preference blob during migration to per-dashboard format

</td><td>

Dashboard​Preference​Helper .​migrate​If​Needed fully deserializes the blob into an org.json.JSONObject before even checking whether migration is needed, on every bookmark check/toggle. On accounts where this blob has grown large enough, the full parse exhausts heap and the request fails with OutOfMemoryError.

</td><td>

1.  Seed a test user's com.​snc.​par.​ dashboards.​ui.​preferences sys\_user\_preference record with a blob exceeding ~32M characters.
2.  As that user, load the dashboard list, or toggle a bookmark on any dashboard.

 Expected behavior: The bookmark state resolves without loading the entire legacy blob into memory at once, regardless of its accumulated size. Migration to per-dashboard format does not read full blob.

 Actual behavior: OutOfMemoryError \(or severe GC pressure / request timeout\) on the full-blob parse.

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2099138

</td><td>

The classic 'Reporting' table and 'Data Visualization' table need to be process separated for zboot users

</td><td>

ServiceNow developed both classic dashboards and classic reports as process separated, which means pa\_dashboard table and sys\_report table were having columns sys\_overrides. pa\_dashboards were directly configured on the app-analytics repository. sys\_reports was mistakenly configured under the domain separation plugin in the Glide repository. In 2016, the CSM team removed sys\_overrides from sys\_reports only for zboot users, but upgrading users continued to have that column. This leads to users from 2012 have classic reporting as process separated, and they have had the same till date. Also, new users from 2016 have classic reporting as data-separated. Since reports/data visualisations are usually part of dashboards, both should stay process separated. For zbooting users, both classic content \(pa\_dashboards and sys\_report\) and Next Experience content \(par\_dashboard, par\_visualization, analytics\_visualization, par\_component\) should stay as process-separated. All these tables should have sys\_overrides column in their dictionary.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2099145

 [KB3225014](https://hi.service-now.com/kb_view.do?sysparm_article=KB3225014)

</td><td>

Users who have classic reports as 'Process Separated' are forced to use them as 'Data Separated'

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Platform Licensing

 PRB2087750

</td><td>

An App Engine subscription is unmapped automatically when users upgrade to Australia

</td><td>

After an upgrade, two custom tables \(sn\_​admin\_​ center\_​admin\_​ center\_​custom\_​table,​ app\_​engine\_​global\_​custom\_​table\)​ lost their App Engine entitlement mapping in ua\_custom\_table\_inventory, with no config or subscription change behind it. The only trigger was system.upgraded. The root causes is system.upgraded fires Usage​Analytics​Script​Utils.​ handle​Post​Upgrade​Activities\(\)​,​ which is SMV1 code, not SMV2. That chain runs UALicensePostUpgradeJob &gt; UALicenseDownloaderJob &gt; postProcess\(\) &gt; platLicPostProcess\(\), which checks Licensing​Utils. ​does​SKUAllotment​Exist \(PLATFORM\_​ONLY\_​SKU\_​TYPE\)​ against UALicArtifactMgr's in-memory cache. On a freshly upgraded node, that cache hadn't loaded yet, since PR \#167689 removed the synchronous getInstance\(\).initialize\(\) call at startup to save ~4 minutes of boot time, trusting the daily Licensing Engine job to warm it instead. The allotment check can't tell 'no allotment' apart from 'cache not loaded yet,' received an empty result, and called unmap​Custom ​Table​From​Allotment\(\)​,​ stripping both entitlements.

</td><td>

 

</td></tr><tr><td>

Platform Runtime

 PRB2070688

</td><td>

DB Connection pool exhaustion due to threads stuck waiting to acquire ASystemInclude's JVMLock

</td><td>

This issue occurred while upgrading from the Zurich release to the Australia release.

</td><td>

 

</td></tr><tr><td>

Platform Runtime

 PRB2137099

</td><td>

ProtectedScriptFilterListener calling TimelimitedRole introduces a lock-inversion problem, causing connection pool exhaustions

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2133609

 [KB3234172](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234172)

</td><td>

After a branch rejoin, Playbook activities are skipped on new runs after the playbook UI's 'Ideal Path' saves an incorrect branch\_condition in PDModelCache

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Pricing for Order Management for CSM

 PRB2120249

 [KB3229090](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229090)

</td><td>

Price Management 15.x ships PricingEngineCacheUtil with a colliding sys\_id, and Product Catalog doesn't load on a quote

</td><td>

During an Australia upgrade, the 'Product Catalog' tab on a quote in CSM/FSM Configurable Workspace never finishes loading and stays on 'Please Wait'. Price Management \(sn\_csm\_pricing\) 15.0.0, the version installed by the Australia true-up and shown as the latest available in the store, still ships the PricingEngineCacheUtil script include with the non-unique sys\_id a1b2c3d4e 5f6a7b8c9d0e 1f2a3b4c5d6.​ On Australia, that sys\_id already belongs to the Global Application Menu 'Keyboard Shortcuts' \(UX Keyboard Shortcut plugin\). Because of the clash, the script include is never created, and every pricing path that builds PricingUtils fails with 'undefined is not a function'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Process Mining Workspace

 PRB2111366

</td><td>

The 'Review and mine' page displays 'Total applied: 13' in improvement opportunities, but the table is empty with 'No data to display'

</td><td>

Due to this, users can't verify or review which opportunities run before they select **Mine Project**.

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2112451

</td><td>

The 'Notes' preview doesn't apply the note's variant filter for a note created before an upgrade

</td><td>

A note created on Yokohama with a variant filter \(1 route\) no longer applies that filter in preview after the upgrade. The note card still lists 'Applied Filters: Variants \(1\): 1 route' and preview mode is active \('Stop preview' is shown\). The process map zoom changes to 100%, but the map and the 'Variants' tab stay unfiltered and show all 88 variants. A note created on the same instance after the upgrade applies its variant filter correctly, so this looks like a migration or upgrade problem with saved note filter data.

</td><td>

 

</td></tr><tr><td>

Product Support for Technology

 PRB2146079

 [KB3239366](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239366)

</td><td>

Re-introducing the system property 'sn\_​ind\_​tsm\_​core.​ major\_​case\_​affected\_​ account\_​threshold' in TSM Core

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Catalog

 PRB2128806

</td><td>

The legacy Expert Panel Advanced Redirect scripts fail after upgrading Australia due to sandbox execution changes

</td><td>

Following an Australia upgrade, the legacy Expert Panel/Wizard Advanced Redirect scripts may fail during execution, preventing the expected redirect.

</td><td>

1.  Open a legacy Expert Panel/Wizard configured with an Advanced Redirect Panel.
2.  Ensure that the Advanced Redirect script assigns the target URL to the answer variable.
3.  Execute the Wizard and proceed to the redirect step.

Observe that the redirect fails with a KittyScript evaluation error.


 Expected behavior: The wizard should evaluate the Advanced Redirect script and navigate to the configured destination.

 Actual behavior: The redirect fails with a KittyScript syntax error and an associated ClassCastException in Expert​Panel​Redirect​URL .​generate​Redirect.​

</td></tr><tr><td>

Service Catalog

 PRB2129608

 [KB3230708](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230708)

</td><td>

Add a system property to enable/disable sys\_id validation of reference-type catalog variable values

</td><td>

'Stored XSS via unvalidated reference-type catalog variable' was fixed by validating, in CartRecord, that reference-type \(type=8\) variable values are 32-char hex sys\_ids before they are persisted to sc\_item\_option.value. Any value that is not a valid sys\_id is now discarded and replaced with the variable's own initial/default value. This is a behavior change. Users who intentionally submit non-sys\_id values for reference variables \(for example display values, encoded or custom keys, or values resolved later by scripts or integrations through the Cart API, the classic catalog form, or Scripted REST\) silently lose that data after an upgrade, with no way to restore the previous behavior.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

ServiceNow Otto for Customer Service Management \(CSM\)

 PRB2069127

 [KB3229719](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229719)

</td><td>

Case Summarization 'Key actions taken' renders raw JSON in the workspace and 'object Object' in Otto, but the LLM response correct

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Portal Core Widgets

 PRB2092704

 [KB3219680](https://hi.service-now.com/kb_view.do?sysparm_article=KB3219680)

</td><td>

Custom search placeholder text is no longer honored on Employee Center sub pages after upgrading to Australia

</td><td>

When Now Assist is enabled, sub pages in Employee Center \(for example, topic and catalog pages\) show the default search placeholder instead of the customized text. The dashboard is not affected.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Stream Connect Core

 PRB2094648

</td><td>

There's missing certificates during upgrades

</td><td>

 

</td><td>

1.  Install the com.glide.hub. stream\_connect. replication.kafka.
2.  Upgrade to Australia.
3.  Check if the certificates for STREAM\_CONNECT\_HERMES\_MID is there.

</td></tr><tr><td>

Stream Connect

 PRB2064950

</td><td>

The 'U2' dashboard doesn't reflect the same statistics as the SC dashboard for store-app

</td><td>

 

</td><td>

1.  Navigate to the 'U2' dashboard.
2.  Check the 'streamconnect' dashboard for data usage.

 They should have different numbers on Australia onwards instances.

</td></tr><tr><td>

Survey Management

 PRB2133443

</td><td>

Surveys' 'public survey' displays a blank screen instead of the message 'You are not authorized or the record is not valid' for logged users

</td><td>

 

</td><td>

1.  Create a public survey definition or open an existing one.
2.  Make the survey public.
3.  Select **View survey URL**.
4.  Copy and paste this survey in the next tab to make sure accessing the survey as a logged user.

 Observe that a blank page appears instead of a page with an error: 'You are not authorized or the record is not valid'.

</td></tr><tr><td>

System Import Sets

 PRB2100495

</td><td>

Multiple transforms per the 'Import set transform' job don't work with domain separation

</td><td>

 

</td><td>

1.  Create a domain-separated instance.
2.  Turn off the two import set transformer jobs.
3.  Use 'insert multiple' to insert data from users with two domains.
4.  Turn on one import set transformer job.

 Note that all concurrent import set jobs processed as the same user, and not the user who created the concurrent import set job record.

</td></tr><tr><td>

System Import Sets

 PRB2102760

 [KB3238814](https://hi.service-now.com/kb_view.do?sysparm_article=KB3238814)

</td><td>

Post and pre scripts aren't running on 'Scheduled Data Imports' \(scheduled\_data\_import\)

</td><td>

On scheduled\_data\_import, post\_script, pre\_script, and partition\_script are set to the 'Script' type. However, there's user instances that still have these fields set to the type 'String'. This prevents the script from being run.

</td><td>

 

</td></tr><tr><td>

System Scheduler

 PRB2093016

</td><td>

Cluster​Control.​ get​Pause​Control​For​Read\(\)​ rebuilding a full GlideRecord triggers rhino environment initialization

</td><td>

During a CPU regression investigation, the dominant driver was traced to the 'Implementation Jobs Monitor' scheduled job firing far more frequently than its configured 2-minute repeat \(its sys\_trigger next\_action/run\_start were stuck at 1970-01-01, so the scheduler treated it as perpetually overdue and re-armed it roughly every 0.27s instead of every 120s\). That trigger-timestamp defect has already been filed/fixed separately. While reviewing the code this hot job exercises, a secondary, independent inefficiency was found in Cluster​Control.​get​Pause​Control​For​Read\(\)​ that is worth fixing on its own merits, since it sits on a path called very frequently regardless of the trigger bug. On every cache hit, it reconstructs a full GlideRecord purely to hand the caller a read-only view. The two known callers only ever read scalar state off the result. Neither caller updates the record, dot-walks to related records, or otherwise needs live GlideRecord semantics — both only need PAUSED and optionally PAUSE\_COUNT, plus an exists/valid check. The cache already holds a raw table snapshot; rebuilding a GlideRecordFactory/ GlideRecordITable object graph around it on every call is unnecessary allocation and CPU work for something that could be served from a tiny cached immutable value object computed once when the cache is populated.

</td><td>

 

</td></tr><tr><td>

Telemetry Glide Infrastructure

 PRB2136283

</td><td>

Users can't Mosaic topics on instances where NextWave isn't enabled

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Trace Collector \(Glide Family Channel\)

 PRB2115797

</td><td>

The GCP Trace Collector proxy support is missing

</td><td>

The GCP Trace Collector is unable to retrieve traces. The MID traffic bound does not show in proxy for GCP.

</td><td>

1.  Configure the trace collector for GCP.
2.  Setup proxy settings for MID.
3.  Restart MID.

 Notice that the MID traffic bound for GCP does not show in proxy.

</td></tr><tr><td>

Transaction Management

 PRB2031525

</td><td>

In Australia, a new release code causes deadlocks and JVM to restart

</td><td>

Both conditions must hold simultaneously for the buggy path to execute: 1. Memory​Pressure​State​Monitor.​is​Memory​Pressure​High\(\)​ returns true — old generation is approaching saturation. 2. At least one guest session exists in fGlideSessionIdToSession — only guests are placed into fGuestSessionsForEviction \(logged-in users are skipped at SyncedSessions.java:183\). These two preconditions are produced naturally by mixed real-world workloads.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2070744

</td><td>

There's a StackOverflowError during the cancellation of transactions

</td><td>

In a recent upgrade, exhaustion of the DBConnection pool caused several upgrade threads to be cancelled, leading to unexpected failures and issues after the upgrade. However, during the cancellation, there's StackOverflow errors. It's not clear whether these errors affected the upgrade itself, but they should be addressed.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2094765

</td><td>

The default thread pool shouldn't survive when GIG is enabled

</td><td>

There's elevated CPU/context-switch overhead on GIG-enabled nodes, scaling with the idle default thread count and transaction rate. There's no functional/correctness impact — it's wasted CPU from idle threads participating in the work-stealing wakeup.

</td><td>

1.  Set property gig.glide.enable to true on an instance.
2.  Access /threads.do on the instance in a browser.

 Expected behavior: There shouldn't be any default threads visible on the page.

 Actual behavior: Default threads survive and can be seen on the page.

</td></tr><tr><td>

Transaction Management

 PRB2098679

</td><td>

Add aUI/API identifier in transaction logs for each request with GIG ON

</td><td>

With GIG enabled, every request is executed on the same fixed thread pool, so all transactions look the same in the localhost logs. Nothing on the \*\*\* end line says whether a transaction was a UI request or an API request. That makes debugging and observability harder: triaging slow or failing transactions, Splunk queries, and comparing UI and API latency or volume on an instance all depend on telling the two apart.

</td><td>

1.  Access any page in any GIG-enabled instance.
2.  Check localhost logs for that transaction.

 Since all the requests are executed on fixed thread pool, there's no way to tell if the request was a UI request or API request.

</td></tr><tr><td>

UI Actions

 PRB2113286

</td><td>

After upgrading Australia, public and guest users are blocked from UI actions that were previously accessible

</td><td>

Setting the com.glide. ui\_actions\_ require\_auth\_ when\_no\_roles system property to false doesn't restore the previous behavior for UI actions that have no roles.

</td><td>

1.  Create the com.​glide.​ui\_​actions \_​require\_​auth\_​when\_ ​no\_​roles system property and set it to 'false'.
2.  Open a new incognito window and navigate to the instance login page without logging in.
3.  Open the browser inspector console and send a POST request to the /api/now/sp/uiaction/&lt;sys\_id&gt; endpoint to run the UI action that creates a table from the v\_table\_creator table. Include only a table label and name in the request \(for example, 'KX Guest Tbl' and 'u\_kx\_guest\_1'\).

 Expected behavior: The response contains a business rule error because the request doesn't declare any fields for the table, which shows that the UI action started running.

 Actual behavior: The response doesn't contain the business rule error, which shows that the UI action didn't run.

</td></tr><tr><td>

UI Form Administration

 PRB1971299

</td><td>

When leaving an unsaved task, the pop-up modal shows the incorrect component name

</td><td>

When the user access a UI16 form from a dashboard page, then leaves the form without saving changes, a confirmation modal is displayed. The first letter of the 'component or element' is trimmed in the modal.

</td><td>

1.  Log in to an instance.
2.  Navigate to a dashboard that has a data visualization component.
3.  Access the component.
4.  Navigate to the form record.
5.  Make some changes in the form, but don't save it.
6.  Select the **Back** button on the form \(not the browser **Back** button\).

 Expected behavior: A confirmation modal is displayed with the text: 'Do you want to save changes to Critical Task assigned before leaving this page? Your changes will be lost if you leave now.'

 Actual behavior: A confirmation modal is displayed with the text: 'Do you want to save changes to ritical Task assigned before leaving this page? Your changes will be lost if you leave now.'.

</td></tr><tr><td>

UI Form Administration

 PRB2106325

</td><td>

The number of drafts isn't loading

</td><td>

Upon loading, it displays \(0\), but has drafts. On selection, it loads the drafts.

</td><td>

 

</td></tr><tr><td>

UI Form Administration

 PRB2106340

</td><td>

The user's side bar preference in full composer isn't retained

</td><td>

 

</td><td>

1.  Open the full composer.
2.  Drag the side bar to a certain position.
3.  Reload the page.

 See that it sets back to center.

</td></tr><tr><td>

UI Form Administration

 PRB2106785

</td><td>

The MIM genAI variable resolution worked without selecting in the composer by switching the template, but now, in Australia, users need to focus on the composer to trigger it

</td><td>

 

</td><td>

1.  Navigate to major incident., select communicate tab.
2.  Select **Compose** of one of the email mass communication.
3.  Ensure that templates are configured for incident\_alert\_task.

</td></tr><tr><td>

Upgrade Monitor

 PRB2099412

</td><td>

Skipped records display an incorrect count in Australia's Upgrade Monitor

</td><td>

Skipped records in Upgrade Monitor display incorrectly. Selecting the **Total** hyperlink gives correct results.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2081413

</td><td>

The 'Attachment' page opens in the background

</td><td>

 

</td><td>

1.  Configure a tab component in a record page.
2.  Create an event so that its triggered when the tab collapsed.
3.  The event should be triggered conditionally \(Condition: Collapsed = false\).

 Expected behavior: On the selection of the tab component, the event should be fired.

 Actual behavior: The event isn't fired.

</td></tr><tr><td>

UX Framework

 PRB2097942

 [KB3230718](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230718)

</td><td>

NullPointer Exceptions on uxapp.do transactions cause CSRF token failures

</td><td>

Users are unable to access the instance and receive 401 authentication errors after upgrades. $uxapp.do begins to throw an exception.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UX Framework

 PRB2106453

</td><td>

'sn-canvas-tabs-menu' menu items aren't announced by screen readers on Service Operations Workspace and Customer Service Management/Field Service Management \(Public\) workspaces

</td><td>

Menu items \('New Interaction', 'New Incident', 'New Change Request', 'New Problem'\) aren't announced by NVDA and JAWS screen readers from Australia nightly builds onwards. The same menu items are properly announced on the Zurich nightly build.

</td><td>

1.  Navigate to Service Operations Workspace's home.
2.  Turn on NVDA or JAWS.
3.  Open the **+** \(create new\) menu.
4.  Listen for screen reader announcements.

 Expected behavior: Menu items should be announced as they are on Zurich nightly.

 Actual behavior: Menu items are silent on Australia nightly. NVDA and JAWS announce nothing. Menu items are properly announced on Zurich nightly.

</td></tr><tr><td>

Versatile Node and Cluster Configuration

 PRB2122332

</td><td>

A gateway thread pool can't be sized per role and participation

</td><td>

Under GIG, the gateway fixed thread pool is sized only by whether a node is a worker. All worker nodes share one instance-wide allow-list \(the worker cap, API\_INT by default\), and every other node shares one instance-wide glide.​gateway \_​fixed\_​thread\_​pool .​core\_​size / max\_size pair. An instance that runs several worker pools can't size them separately.

</td><td>

1.  On a GIG-enabled instance, run two worker pools with different roles, for example sys\_cluster\_state.role = Worker on some nodes and Worker.Reporting on others.
2.  Try to give the Worker.Reporting nodes a different gateway pool size from the 'Worker' nodes.

 Observe there's no setting for it: both pools get the same worker cap from glide.​gateway\_​ fixed\_​thread\_​pool.​worker \_​semaphore\_​allowlist,​ and changing core\_size / max\_size affects every non-worker node on the instance. Users expect an operator can size the gateway pool for one role \(and participation\) without affecting other nodes.

</td></tr><tr><td>

Virtual Agent

 PRB2065521

</td><td>

The NextWave-only skill provenance filter is bypassed when a conversation has no deployment channel

</td><td>

Skill​Applicability​Provenance​Helper returns true for any provenance when the experience is null.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2096880

 [KB3235312](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235312)

</td><td>

Double line breaks \(\\n\\n\) fail to render correctly in Virtual Agent responses in Australia

</td><td>

After an upgrade of the instance to Australia, the line breaks are not working. \\\\n is not adding any space to the next line.

</td><td>

1.  Navigate to a later Australia instance.
2.  Create any topic with the line breaks \(\\n\\n\).
3.  The line breaks aren't working.

 Expected behavior: When entered \\n\\n, the line breaks should be rendered properly.

 Actual behavior: Line breaks aren't rendering properly.

</td></tr><tr><td>

Virtual Agent

 PRB2108552

</td><td>

Message​Batching​Session .​send​Texts​To​Translation​ If​Applicable\(\)​ clears the cached session's conversationId, so later sends fail with Dynamic Translation on

</td><td>

A fix of SessionManager. getChannelSession so that MessageBatchingSession and MacMessage BatchingSession are constructed with the conversation ID. MessageBatchingSession. getConversation\(\) depends on that ID for its live lookup. The fix doesn't cover a second place where the ID is lost. With dynamic translation active, the cached session's conversationId is reset to an empty string after the first translation batch.

</td><td>

1.  Use an off-Glide conversation \(global\_​channel\_​on\_​conversation=​NASS,​ model\_type=llm, global\_client\_mode=OFF\_GLIDE\) with a requester language different from the source language and Dynamic Translation enabled.
2.  Send a message that triggers a bot reply with translatable text. This runs send​Texts​To​Translation​If​Applicable\(\)​.​
3.  Cause any further outbound activity on the same session that doesn't carry a conversation ID on its context.

 The session calls getConversation\(\) with an empty ID, and the conversation faults or messages aren't delivered.

</td></tr><tr><td>

Virtual Agent

 PRB2119287

</td><td>

Duplicate system 'primary' tasks from concurrent tool-execution loads \(race condition\) break off-Glide topic recovery

</td><td>

When an off-Glide topic finishes, the pop reload fails with 'Cannot recover task - task no longer exists', and the user sees 'Sorry, there was a problem'. Log query results: 49 failed conversations across six instances in two days. Every failed conversation follows the same pattern: the first tool call that loads the conversation is a non-topic tool with an agent ID, and a topic tool runs later.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2122019

</td><td>

Support nested agent calls from the topic-based AI Connector node

</td><td>

A topic that launches a nested Off-Glide agent leaves the holder task in the awaiting state until the agent signals completion. If that completion never arrives \(the agent hangs, the pod restarts, or the callback is lost\), nothing on the Glide side recovers. The holder stays waiting, the in-flight topic tool is never closed back, and the user's later messages are dropped. Nested agents can also launch further nested agents, and nothing identifies which agent a completion or tool call belongs to.

</td><td>

1.  Have an instance with Off-Glide/NextWave/PremiumChat turned on and a Virtual Agent topic that has an AI Connector node launching an agent.
2.  Use one agent whose tool is another topic that also launches an agent, for the nested case.
3.  Set com.​glide.​cs.​ nested\_​agent.​await \_​timeout\_​seconds to a small value, such as 60.
4.  Start a conversation and trigger the topic that launches the agent.
5.  While the agent is running, stop the agent or its orchestrator so it never sends completion.
6.  Wait past the timeout. The holder task stays in the awaiting state.
7.  Type a message.

 Observe that it is dropped and the conversation never recovers.

</td></tr><tr><td>

Virtual Agent

 PRB2137761

</td><td>

Switching from the standard chat to Premium Chat causes disruption in Teams' conversations

</td><td>

 

</td><td>

1.  Start a conversation in the standard chat in Teams.
2.  In the middle of the conversation, switch to Premium Chat.

 Expected behavior: The conversation stays in standard chat mode until the conversation ends.

 Actual behavior: The conversation faults.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2101579

</td><td>

In Enhanced Chat, after 'New chat', an attached file is stored under the previous conversation and Doc Q&amp;A doesn't start

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Work Order Management

 PRB2072163

 [KB3159532](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159532)

</td><td>

sm\_config.do is inaccessible for all users, including for admins

</td><td>

When users open the Security Incident Configuration page, a generic 'Security constraints prevent access to requested page' error appears, regardless of the user's role. The page fails to load because an unguarded call to global.WMFilters\(\) in the sm\_configuration\_body.xml template throws an exception when the Work Management plugin isn't installed. This structural failure blocks access for every user, including administrators, and prevents configuration of Security Incident settings.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Work Order Management

 PRB2081978

 [KB3221425](https://hi.service-now.com/kb_view.do?sysparm_article=KB3221425)

</td><td>

A regression breaks Field Service Management \(FSM\) time card creation on work order tasks \(WOT\)

</td><td>

Field technicians report that time card entries aren't created when using the record time feature on WOTs after an upgrade was applied. Investigation identified a code change in the TimeRecordingHelper Script Include where getRefRecord\(\) calls were replaced by a new getTaskRecord\(\) function, which fails to resolve task records correctly. This causes the business rule condition to evaluate as false, preventing time card creation. The issue started immediately after patch deployment.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Work Order Management

 PRB2097852

</td><td>

After an Australia upgrade, a work order task \(WOT\) substate remains in 'Work in Progress' after the WOT is closed as 'closed incomplete'

</td><td>

 

</td><td>

1.  Navigate to an instance.
2.  Search for a WOT in 'Work In Progress'.
3.  Impersonate the **Assigned to** user.
4.  Select **Close incomplete**.

 Observe that the WOT remains active. The **Closed** field is empty and the substate remains in 'Work in Progress'.

</td></tr><tr><td>

Workplace Central Event Planner

 PRB2088158

</td><td>

'Schedule' view time navigation arrows don't work for dates more than 2 months in the future

</td><td>

The 'Schedule' view should move forwards or backwards through the selected time intervals when the arrows are clicked \(30 or 60 minutes\). However, the arrows don't function as expected and the displayed time doesn't change. The view appears to become unresponsive to the time navigation controls. The issue is consistently reproducible when the selected date is more than two months in the future. The issue occurs in both '1 Hour' view and '30 Minute' view. The 'Week' view isn't affected and behaves as expected.

</td><td>

 

</td></tr><tr><td>

Workplace Reservation Management

 PRB2112219

</td><td>

In 'Browse near a person', 'Card' and 'Schedule' display only the first page of spaces, and the rest never load

</td><td>

In 'Browse near a person', 'Card' and 'Schedule' views list only the first page of available spaces \(the 'default page size' setting, for example 3 or 6\) and never load the rest. The list says 'Showing N results' as if it were complete, and there is no **Show more** button. In 'Browse all', the same search keeps loading pages until the list is complete. Map view loads every space on the floor, so a space that is missing from 'Card' and 'Schedule' can still be booked from the map. An employee booking near a colleague sees only the closest few spaces and cannot see or select the others. If those few do not fit \(capacity, services, time\), or the user wants several desks near the colleague, the other free spaces aren't reachable in 'Card' and 'Schedule', and the user isn't told that more exist. All matching spaces should load as the user scrolls, as in 'Browse all'.

</td><td>

 

</td></tr><tr><td>

Workplace Reservation Management

 PRB2113945

</td><td>

Invitees receive an iCalendar \(.ics\) with the 'series canceled' email, but opening it adds the cancelled series to their calendar

</td><td>

When the organizer cancels a recurring reservation series, each invitee gets the email '&lt;organizer&gt; has canceled their reservation series for ...'. This email has a calendar.ics attached. The file is an ordinary 'add this event' file, so an invitee who opens it adds the cancelled series to their calendar. The organizer's own cancel email \('Reservation series was canceled for ...'\) correctly has no .ics.

</td><td>

 

</td></tr><tr><td>

Zing Text Indexing and Search Engine

 PRB2083455

</td><td>

Allowlisting should be allowed for the kb\_knowledge table for text\_search v4 format

</td><td>

 

</td><td>

 

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Australia Patch 8m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238694)
-   [Australia Patch 8m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237332)
-   [Australia Patch 8 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238693)
-   [Australia Patch 8 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237331)
-   [Australia Patch 8 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235241)
-   [Australia Patch 8 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233635)
-   [Australia Patch 8](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-8.md)
-   [Australia Patch 7m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238691)
-   [Australia Patch 7m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237329)
-   [Australia Patch 7m W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235238)
-   [Australia Patch 7m W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233634)
-   [Australia Patch 7 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238685)
-   [Australia Patch 7 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237328)
-   [Australia Patch 7 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235236)
-   [Australia Patch 7 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233633)
-   [Australia Patch 7 Hotfix 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7-hf-3-PO.md)
-   [Australia Patch 7](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7.md)
-   [Australia Patch 6m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238683)
-   [Australia Patch 6m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237327)
-   [Australia Patch 6m W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235233)
-   [Australia Patch 6m W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233632)
-   [Australia Patch 6 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238682)
-   [Australia Patch 6 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237326)
-   [Australia Patch 6 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235232)
-   [Australia Patch 6 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233630)
-   [Australia Patch 6](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-6.md)
-   [Australia Patch 5c W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238681)
-   [Australia Patch 5c W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237325)
-   [Australia Patch 5c](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3231189)
-   [Australia Patch 5b W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238678)
-   [Australia Patch 5b W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237324)
-   [Australia Patch 5b W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235231)
-   [Australia Patch 5b W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233629)
-   [Australia Patch 5a W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238679)
-   [Australia Patch 5a W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237332)
-   [Australia Patch 5a W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235229)
-   [Australia Patch 5a W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233628)
-   [Australia Patch 5](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-5.md)
-   [Australia Patch 4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-4.md)
-   [Australia Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-3.md)
-   [Australia Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-2.md)
-   [Australia Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-1.md)
-   [Australia security and notable fixes](https://www.servicenow.com/docs/r/release-notes/australia-security-notables.html)
-   [All other Australia fixes](https://www.servicenow.com/docs/r/release-notes/australia-all-other-fixes.html)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/available-versions.md)

