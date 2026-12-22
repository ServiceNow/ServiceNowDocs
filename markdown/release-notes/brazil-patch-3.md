---
title: Brazil Patch 3
description: The Brazil Patch 3 release contains important problem fixes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/brazil-patch-3.html
release: brazil
topic_type: reference
last_updated: "2026-12-08"
reading_time_minutes: 77
breadcrumb: [Patches and hotfixes]
---

# Brazil Patch 3

The Brazil Patch 3 release contains important problem fixes.

-   **Brazil Patch 3 was released on December 8, 2026.**
    -   Build date: 12-03-2026\_1614
    -   Build tag: glide-brazil-08-25-2026\_\_patch3-11-02-2026

**Important:** For more information about how to upgrade an instance, see .

For more information about the release cycle, see the [ServiceNow Release Cycle](https://support.servicenow.com/kb_view.do?sysparm_article=KB0547244).

**Note:** This ServiceNow AI Platform® major family release is now available in ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

For a downloadable, sortable version of the fixed problems in this release, click [here](https://downloads.docs.servicenow.com/enus/brazil/rn/patches/PRBs-B03.00.xlsx).

## Overview

Brazil Patch 3 includes 222 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-bp3.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Brazil Patch 3 includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Brazil Patch 3, refer to [KB3234716](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3234716).

## Changes in Brazil Patch 3

See the following Now Support Knowledge Base articles for more information about upgrading to Brazil Patch 3:

-   [KB3237184](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237184)
-   [KB3235732](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235732)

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

Flow Engine

 PRB2036311

 [KB3141836](https://hi.service-now.com/kb_view.do?sysparm_article=KB3141836)

</td><td>

The SLA Percentage Timer flow action overwrites the paused task\_sla with stale GlideRecord state

</td><td>

Users see SLA timers that continue to accrue elapsed time while the underlying task is paused, and the breach state may flip incorrectly.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2100398

</td><td>

Next Experience shell displays a stale 'Leave page' prompt after saving a classic form when the browser doesn't fire unload

</td><td>

After a classic form inside the Next Experience shell is submitted, the next shell navigation or redirect can show the 'Leave page' unsaved-changes prompt although nothing is unsaved. Records save correctly; the prompt is the only problem. Only some users are affected: Chromium-based browsers \(Chrome, Edge\) where the page unload event has been turned off as part of Chromium's gradual unload phase-out. It's not reproducible in Firefox.

</td><td>

 

</td></tr><tr><td>

PAXE Record Experience

 PRB2138130

 [KB3238207](https://hi.service-now.com/kb_view.do?sysparm_article=KB3238207)

</td><td>

The Reference preview \(i\) icon freezes form on RITM with the multi line text variable in Brazil

</td><td>

Users experience form freezing when selecting the \(i\) icon next to the Requested Item \(RITM\) reference field in Native UI, preventing the preview pop-up from displaying. The issue occurs intermittently after the first successful preview.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Platform Analytics Component API

 PRB2056137

</td><td>

In Data Visualization, the 'Not used in any dashboard' card displays incorrect metrics

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2099138

</td><td>

The classic 'Reporting' table and 'Data Visualization' table need to be process separated for zboot users

</td><td>

ServiceNow developed both classic dashboards and classic reports as process separated, which means pa\_dashboard table and sys\_report table were having columns sys\_overrides. pa\_dashboards were directly configured on the app-analytics repository. sys\_reports was mistakenly configured under the domain separation plugin in the Glide repository. In 2016, the CSM team removed sys\_overrides from sys\_reports only for zboot users, but upgrading users continued to have that column. This leads to users from 2012 have classic reporting as process separated, and they have had the same till date. Also, new users from 2016 have classic reporting as data-separated. Since reports/data visualisations are usually part of dashboards, both should stay process separated. For zbooting users, both classic content \(pa\_dashboards and sys\_report\) and Next Experience content \(par\_dashboard, par\_visualization, analytics\_visualization, par\_component\) should stay as process-separated. All these tables should have sys\_overrides column in their dictionary.

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2070851

</td><td>

The sp-tinymce-editor fails to render on the ESC portal, and ais-ux-bundle corrupts global tinymce object after sp\_min.jsx load.

</td><td>

The TinyMCE rich-text editor \(sp-tinymce-editor\) does not render on any ESC portal page that uses it. The 'Add notes' label appears but the editor area is blank. This issue affects WSD Reservation Details \(Add Notes\) and ESC KB Article View \(Add Comment\).

</td><td>

 

</td></tr><tr><td>

UI Field Administration

 PRB2128974

 [KB3233305](https://hi.service-now.com/kb_view.do?sysparm_article=KB3233305)

</td><td>

Instances on the Brazil release via upgrade or a newly provisioned the HTML type variable displays JavaScript code in plain text in the Legacy Portal

</td><td>

The HTML variable is displaying the JavaScript code in the form view.

</td><td>

Refer to the listed KB article for details.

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

Access Analysis Instrumentation API

 PRB2139535

</td><td>

The core sn\_acl\_ai\_agents 1.0.4 depends on sn\_genai\_platform 13.x, which installs the AI app stack and causes ~375 zboot errors

</td><td>

The BP2m zboot has 375 error lines, while previous releases have 19 to 22 errors.

</td><td>

1.  Run the BP2m \(brazil-patch2m\) zboot / DB-dump build \(run on 2026-11-08\).
2.  Ensure the localhost log 'sn\_acl\_ai\_agents 1.0.4' is loaded as CORE \(BP2m-LocalHost\_logs.txt lines 876759-878242\) and registers a dependency on sn\_genai\_platform:13.0.0.
3.  Ensure sn\_genai\_platform 13.2.0 is auto-installed with its AI dependency tree. In this scenario, there are ~120 extra AI apps compared to previous releases.

 Observe that the zboot error file has ~375 error lines.

</td></tr><tr><td>

Access Analyzer

 PRB2141185

</td><td>

Turn off all Access Auditor Suite scan checks for Access Analyzer

</td><td>

Access Analyzer's Access Auditor Suite currently runs all 8 scan checks \(Inactive users with assigned roles, External users with access to classified data, Empty ACL, Dormant user account, ACLs with entirely invalid roles, Access controls on UI Page, Access controls on Tables, Access controls on CCSI\). These checks must be turned off instance-wide until the scan-performance root cause is fixed. The action is to turn off all 8 scan checks \(and their scheduled jobs\) suite-wide.

</td><td>

 

</td></tr><tr><td>

Access Control

 PRB2071424

</td><td>

Delegated developers are blocked from creating/updating records on sysevent\_email\_action due to new ACLs from the 'Notifications Email Agents' plugin

</td><td>

After upgrading the Now Assist Suite, new ACLs added by the 'Notifications Email Agents' plugin prevent delegated developers from creating or updating records in the sysevent\_email\_action table within scoped applications. The ACLs require the sn\_notif\_agents.notification\_generator role, which is intended for AI notification agents, not delegated developers. Now Assist features shouldn't impact unrelated platform functionality.

</td><td>

1.  In a development instance, impersonate 'FinanceApp Admin'.
2.  Switch to 'Finance Core' application scope.
3.  Navigate to the sysevent\_email\_action table.

Observe that the **New** button is missing so the user can't create new records

4.  Open an existing record in 'Finance Core' scope.
5.  Attempt to edit the record.

Observe that editing is blocked.

6.  In a sandbox instance without the 'Notifications Email Agents' plugin, repeat the steps.

 Observe that the **New** button is available and records can be edited.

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

Activity Stream Compose Component

 PRB2032875

</td><td>

Highly threaded emails with multiple block quotes render as unreadable in the 'Conversation' tab

</td><td>

 

</td><td>

1.  Navigate to any workspace, such as Service Operations Workspace.
2.  Open any record from the list.
3.  Reply to that email from inbox.

This reply should appear in the 'Conversation' section.

4.  Reply back to this new email.
5.  Repeat for 7-8 replies.

 Observe that it reaches a point where users see one letter per row.

</td></tr><tr><td>

Advanced Work Assignment

 PRB2096697

</td><td>

When upgrading from Yokohama to Australia, the live agent availability check breaks until the update completes

</td><td>

 

</td><td>

1.  Create instance in Yokohama.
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

In Australia, a new inbox-dedicated AMB channel /awa/inbox\_work\_item/ was introduced and old channel /awa/work\_item/ is continued to use for Next Experience subscriptions when inbox desktop notifications are enabled and for openframe usecases. A new work item rejection called 'TIMEOUT\_​DUE\_​TO\_​AMB\_​CONNECTION\_​LOST' is introduced to segregate the timeouts and AMB disconnection scenarios. However, since the timeout job is checking for subscriptions for both channels before deciding to use the new rejection reason, there's cases where the AMB subscription is lost from a new inbox channel but is still present for the previous channel. The workitem rejections are classified as timeout instead of AMB disconnection. In the cases where inbox subscription isn't active, the rejection should be classified as TimeOut due to the AMB connection lost.

</td><td>

1.  Enable desktop notifications for an agent.
2.  Have 2 tabs, 1 with the inbox and 1 with Next Experience.
3.  Delete the AMB subscription for the 'Inbox' tab.
4.  See that when an incoming work item isn't accepted/rejected, a rejection record is created.
5.  Check the rejection reason.

</td></tr><tr><td>

Agile Development

 PRB2144637

</td><td>

Strategic planning true up

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2139525

</td><td>

Async FDIH tool with GenAI input transformation leaves the user's session impersonating the AI agent; the next request is demoted to guest and the user is logged out

</td><td>

When an off-Glide tool executed in ASYNC-mode goes through the FDIH pre-processor and its inputs the needed GenAI transformation, the request ends while the session is still impersonating the agent's run-as user. The matching restore never runs. The next request on the same session sees the mismatch, Glide ends the impersonation, and the request \(and the user's browser session\) becomes 'guest'. The user's chat or workspace session is dropped MID-conversation. On an instance where a guest fails the 'execute tool' ACLs, the next tool call returns 403 'User Not Authorized / Failed API level ACL Validation'. The tool requests run in the user's own browser session \(same session id for browser and tool calls on both instances\), so the leak affects the live UI session.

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

 PRB2121332

</td><td>

Update the Karuna-glide managed app version in base instance apps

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

 PRB2106537

</td><td>

The Missing searchProfileDetails logic causes a 'Search GQL' error during the upgrade from Zurich/Australia to Brazil

</td><td>

The 'Search GQL' error occurs, and no results are returned.

</td><td>

1.  Open an AI Search enabled instance.
2.  Upgrade the instance.
3.  Utilize one of the breakpoints to pause the upgrade between when the Glide Java code has been upgraded, but the plugin XMLs haven't been loaded yet.
4.  Perform a search in the portal.

 Notice that not results are returned.

</td></tr><tr><td>

AI Security and Privacy Backend

 PRB2129231

</td><td>

Fix the true up version for excessive Now Assist consumption

</td><td>

This issue is related to PRB2093989.

</td><td>

1.  Install the AI Security and Privacy app version 6.0.10.
2.  Verify the AICT Security Threat Analyzer agent state.

 Expected behavior: It should be inactive.

 Actual behavior: It is active.

</td></tr><tr><td>

Application Install Engine

 PRB2101357

</td><td>

The PPL Batch installation doesn't report upgrade failures properly and doesn't upgrade dependencies properly

</td><td>

The batch installation reports a success even though the dependency wasn't upgraded.

</td><td>

1.  Open an Australia instance.
2.  Install a sys\_suite\_config.
3.  Upgrade an app in the suite to a higher version with dependencies also on a higher version than current.

 Observe dependency is not upgrade and the user sees the following log: 'PluginFilter registrar says plugin sn\_itsm\_va is already at that version, assigned version '9.3.2.'.

</td></tr><tr><td>

Asset Management Common

 PRB2086050

 [KB3157123](https://hi.service-now.com/kb_view.do?sysparm_article=KB3157123)

</td><td>

The system property 'sn\_​contract\_​enable\_​renewal\_​flow' is reset to 'false' on the Common v15 upgrade

</td><td>

The system property value is changed to 'false' after the upgrade when it should remain 'true'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2090197

</td><td>

RW WatcherCache throws/logs a caught NullPointerException on every persisted-responder sync-on-restart event

</td><td>

The impact is cosmetic but noisy. It fires on every real node restart and every InstanceStateManager transition to ONLINE, on every node in the cluster, each time logging a warning and full stack trace. The intended orphan-responder cleanup still runs correctly beforehand; cache eviction still completes; the exception is fully swallowed and doesn't propagate to Cluster​Cache​Synchronizer/​Cache​Flush​Synchronizer,​ so no other flush-chunk entries are affected. There's no data-integrity or functional regression. It's pure log noise that trips stack-trace-based alerting/monitoring.

</td><td>

 

</td></tr><tr><td>

Authentication Factors

 PRB2102312

</td><td>

Cookie-exchange voice calls get 403 from agents\_authorized and user\_context on track/bnowassist

</td><td>

 

</td><td>

1.  Use an instance on any track/bnowassist build.
2.  As a logged-in user, start an AI Voice WebRTC session so the cookie-exchange access token \(bff\_cookie\_exchange\) is minted.
3.  With that token, call POST /api/sn\_voice\_aia/ai\_voice\_agent/agents\_authorized and POST /api/sn\_voice\_aia/ai\_voice\_agent/user\_context.

 Observe that there is 403 on both, VoiceServiceInfo is empty, and the call continues as guest and the caller is prompted for a soft-PIN.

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

Base Asset Management

 PRB2086057

 [KB3157107](https://hi.service-now.com/kb_view.do?sysparm_article=KB3157107)

</td><td>

The system property 'glide.​itam\_​update\_​ci\_​status\_​from\_​ritm' is reset to true on an Australia upgrade

</td><td>

When this property is turned on, any update to the configuration\_item field on a requested item \(RITM\), whether through manual updates, catalog client scripts, integrations, bulk operations, or other mechanisms, causes the associated CI to be reset to 'Pending Install' and reassigned to the RITM's 'Requested For' user, regardless of the CI's actual deployment or assignment state. As a result, actively deployed or correctly assigned assets may be unintentionally reverted to 'Pending Install' and reassigned to an incorrect user simply because the configuration\_item field was modified on an unrelated RITM. This behavior is likely why new installations default the property to false, while upgraded instances retain the legacy true setting for backward compatibility.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Base Asset Management

 PRB2112124

 [KB3239254](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239254)

</td><td>

A model category update fails with 'Invalid 'Install base item class' selected' when the current application is in global

</td><td>

On Australia and later, the class dropdowns on model category only display classes from the application currently being worked in. Classes from other applications don't appear, or can't be saved.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Basic Authentication

 PRB2108746

</td><td>

Basic Authentication restriction gate increments sys\_user.failed\_attempts and can lock out users with valid credentials

</td><td>

When SNCRestrict​Basic​Auth​User​Authentication​Gate.​is​Allowed\(\)​ denies a Basic Auth API call, the platform treats the denial as an invalid password. It fires the login.failed event, and the 'SNC User Lockout Check with Auto Unlock' script action increments sys\_user.failed\_attempts. After glide.user.max\_unlock\_attempts denials \(default 5, so lockout happens on the 6th\), the user gets locked\_out = true. The gate only runs after the password \(and MFA\) check has succeeded, so every increment comes from a request with valid credentials that was blocked by policy. The affected users are interactive \(Normal / LDAP\) users, so they also get locked out of the UI. When enforcement turns on, any leftover integration, script or tool still using an interactive user's credentials will lock that user out of the UI after a few calls, potentially for many users at once on the enforcement date. There's misleading audit and security telemetry: failures are recorded as INVALID\_PASSWORD and each denial produces two failure events, which can trigger brute-force or credential-stuffing alerts for requests with valid credentials. There's inconsistent with Auth Policy denials, which already avoid loginFailed\(\).

</td><td>

 

</td></tr><tr><td>

Cache

 PRB2108823

</td><td>

Disable by default and make it as an opt-in feature in Ambient Query Caching

</td><td>

 

</td><td>

1.  Update the glide.query\_cache.enabled to be false by default.
2.  Check the instance to ensure the that QC is disabled by default.
3.  Enable the property.

 Observe if the QC is enabled after the change.

</td></tr><tr><td>

Cloud Provisioning and Governance

 PRB2073048

 [KB3233868](https://hi.service-now.com/kb_view.do?sysparm_article=KB3233868)

</td><td>

Cloud Event handlers fail after a Zurich upgrade due to the run\_handler\_script field type

</td><td>

Cloud Event handlers fail to execute after upgrading in Zurich, returning the error 'Error running event handler'. Investigation identified that the **run\_handler\_script** field in the sn\_cmp\_cloud\_event\_handler table is incorrectly typed as 'String' instead of 'Script', triggering a security restriction that prevents cross-scope script evaluation. Splunk log errors: 'WARNING: Security restricted: GlideScopedEvaluator: Prohibited non-script-typed field cross-scope evaluation, field 'run\_handler\_script' has type 'string'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

CMDB CI Class Manager

 PRB2137054

 [KB3233428](https://hi.service-now.com/kb_view.do?sysparm_article=KB3233428)

</td><td>

Calling GlideRecord.getValue\(\) on the cmdb\_rel\_type parent/child **Descriptor** field returns translated text in Java Layer

</td><td>

The Java getValue is returned non-English, which is not expected. However, JS getValue still returns English text, which is expected.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB1995308

 [https://support.servicenow.com/kb?id=kb\_article\_view&amp;sysparm\_article=KB2935998](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2935998)

</td><td>

There's a CDSM sync issue between Hardware Asset and CI

</td><td>

When a CI's lifecycle stage and status are explicitly set \(for example, Deploy / Test\), those values are unexpectedly overwritten after the CI is synchronized with its associated hardware asset. The overwritten values reflect a different lifecycle stage \(for example, Inventory / Available\) that does not match what was originally configured on the CI.

</td><td>

Refer to the listed KB article for details.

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

Contract Management

 PRB2097009

 [KB3222919](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222919)

</td><td>

Missing field-level write ACLs on ast\_​contract\_​instance.​ast\_​contract and ast\_contract\_instance.ci\_item block non-admin users from adding CIs to contracts via Asset Workspace

</td><td>

When a non‑admin user \(for example, a user with the contract\_manager role\) tries to add a CI to the 'Assets Covered' related list of a contract in Asset Workspace, a 'Successfully added x items to the list' message displays, but no CI\(s\) are add\(ed\) to the list. This behavior is caused by missing field‑level write ACLs on the ast\_​contract\_​instance.​ast\_​contract and ast\_contract\_instance.ci\_item fields, which are now enforced by the platform's security checks.

</td><td>

 

</td></tr><tr><td>

Customer Central

 PRB2113156

</td><td>

The 'Customer History' search ignores a custom date range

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

Child tables don't inherit all\_tables attributes on TPP tables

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

Create a child table of the CMDB or cmdb\_qb\_result\_base table that includes a reference field.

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

Database Persistence - Data Scale

 PRB2126688

</td><td>

Passing MetaAttributes is causing a Concurrent​Modification​Exception in the postgres JDBCdriver

</td><td>

The error is happening all over Brazil installations.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Graph

 PRB2096105

</td><td>

GlideRecordDynamic drops readable rows when security filtering crosses the preloaded cache boundary

</td><td>

GlideRecordDynamic.loadRowFromTable\(\) calls precache\(\) only once before entering its security-filtering loop. When consecutive rows fail RowSecurityAnalyzer.checkAccess\(\), the loop increments fCurrentRow without refreshing the cache. Once fCurrentRow &gt; fPreCachedRowNum, later rows are checked against the previous cache window. Their sys\_ids are absent from the cached GlideRecord, so gr.find\(\) returns false, unable to retrieve the record, and the complete row is dropped, even when the user has read access. This causes incomplete and potentially inconsistent results depending on row order, query limit, and ACL distribution.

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

Database Views

 PRB2062667

 [KB3153669](https://hi.service-now.com/kb_view.do?sysparm_article=KB3153669)

</td><td>

Platform Analytics indicators no longer generate scores after upgrading to Australia

</td><td>

After upgrading to the Australia release, Performance Analytics indicators that use a database view as the facts table no longer generate scores in domain separated instances.

</td><td>

Refer to the listed KB article for details.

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

On a multi-node instance with Data snapshots installed, upgrading from Zurich to Australia can cause a node to fail with a StackOverflowError. This happens when a cache flush or AnalyticsSource cache refresh occurs during the upgrade. AnalyticsSourceLoader keeps trying to add hierarchy metadata in a loop for a column that isn't present.

</td><td>

Provision an instance with multiple nodes and Data snapshots installed on the Zurich release.

 1.  Enable a few indicators.
2.  Verify that a few Data snapshots records exist.
3.  Upgrade the instance to Australia.

 Expected behavior: When the column isn't present, AnalyticsSourceLoader exits without adding hierarchy metadata.

 Actual behavior: AnalyticsSourceLoader keeps trying to add hierarchy metadata in a loop and fails with a StackOverflowError.

</td></tr><tr><td>

Declarative Actions

 PRB2116360

</td><td>

The cache for Form Declarative Actions is not invalidated when sys\_​declarative\_​action\_​assignment records are updated

</td><td>

 

</td><td>

1.  Create a new Form declarative action by navigate to **All** &gt; **Form Actions** &gt; **New**.
2.  Associate the declarative action to the Incident Action Layout in SOW.
3.  Navigate to an Incident record in SOW.

Observe that the action is false.

4.  Update the declarative action record to hide the action by either seting **Active** to false, or updating 'Script condition' to 'false'.
5.  Navigate back to the incident record in SOW and reload the page.

 Expected behavior: The action should be hidden since it is no longer applicable.

 Actual behavior: The action remains visible.

</td></tr><tr><td>

Demand Management

 PRB2124753

 [KB3234775](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234775)

</td><td>

An error is during every update/delete operation on dmn\_demand records

</td><td>

The error message: 'Conditon 'Condition: \(!Glide​Plugin​Manager.​is​Active\('sn\_​align\_​ws'\)​ \|\| !new sn\_​align\_​ws.​Demand​Smart​Assessment​Utils\(\)​.​is​Smart​Assessment​Applicable\(current.​get​Unique​Value\(\)​\)​\)​;​ Filter Condition: stateVALCHANGES^state=-4^EQ' in business rule 'Populate Metric Results' on dmn\_demand: MM\_ZurichDemandTest2 evaluated to null; skipping business rule'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Developer Sandboxes

 PRB2098871

 [KB3227181](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227181)

</td><td>

Enabling the sandbox plugin with default controller=2 on the plugin installation will potentially handicap instances with &gt; 2 nodes

</td><td>

In this issue only two nodes are in rotation for the base instance URL instead of five.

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

Email Notifications

 PRB2083210

</td><td>

Pass the reply ID and response type in a payload when performing pre-send validation

</td><td>

 

</td><td>

1.  Select **Reply** in an activity stream in a configurable send-enabled instance.
2.  Try to send.

 Before sending, the validation must catch the reply ID and response type so that further custom logic can be written to the reply ID.

</td></tr><tr><td>

Email Notifications

 PRB2088304

</td><td>

**Send Email** button on sys\_email\_draft records doesn't send email in the Unified IT Service Management \(ITSM\) Workspace

</td><td>

In the Unified IT Service Management \(ITSM\) Workspace, selecting the **Send Email** button on a sys\_email\_draft record does nothing. No email is sent, no outbound email record is created, no message appears, and the draft remains unchanged. The same action works correctly on the standard form.

</td><td>

1.  Navigate to a workspace.
2.  Open an incident with an ongoing email chain.
3.  Navigate to the 'Email' tab.
4.  Select an existing received or sent email.
5.  Select **Reply**, **Reply All**, or **Forward**.
6.  Verify that a sys\_email\_draft record opens.
7.  Populate the email content and update the To email ID.
8.  Select **Send Email**.

 Expected behavior: The email is sent, an outbound email record is created, and the draft transitions to the sent state.

 Actual behavior: No email is sent, no message appears, and the draft remains unchanged.

</td></tr><tr><td>

Email Notifications

 PRB2088516

</td><td>

Response templates aren't appearing in 'Apply response templates' \(3-dot picker\) when replying to an email in Interaction/CSM Workspace

</td><td>

When a user selects **Reply** on an existing email in the workspace email composer, response templates configured for the parent table don't appear in the 'Apply response templates' \(3-dot menu\) picker, though they display correctly in the right-side 'Response Templates' panel. Reproducible on instances post-Australia and not specific to any custom configuration, group visibility setup, or table.

</td><td>

 

</td></tr><tr><td>

Email Notifications

 PRB2088516

</td><td>

Response templates aren't appearing in 'Apply response templates' \(3-dot picker\) when replying to an email in Interaction/CSM Workspace

</td><td>

When a user selects **Reply** on an existing email in the workspace email composer, response templates configured for the parent table don't appear in the 'Apply response templates' \(3-dot menu\) picker, though they display correctly in the right-side 'Response Templates' panel. Reproducible on instances post-Australia and not specific to any custom configuration, group visibility setup, or table.

</td><td>

 

</td></tr><tr><td>

Email Notifications

 PRB2128019

</td><td>

**The Preview Notification** button is broken in Brazil

</td><td>

The issue occurs when previewing simple email notifications containing only HTML tags and text, where the preview shows a message instead of the expected text. The problem is isolated to the preview function; actual email sending works correctly.

</td><td>

1.  Open a simple email notification such as 'Incident commented for ITIL'.
2.  Remove all content from Message HTML except the html tag and text.
3.  Select the **Preview Notification** button.
4.  Observe that the preview shows a message instead of the expected text, and that removing all 'style' tags from the HTML allows the preview to display correctly.

 Expected behavior: Preview shows the text content left in the Message HTML.

 Actual behavior: Preview shows a message instead of the text.

</td></tr><tr><td>

Flow Engine

 PRB2063806

</td><td>

Flow Designer subflow execution error

</td><td>

 

</td><td>

1.  Log in to the thunderdome as an admin user.
2.  Open the subflow 'Initiate Dispute from Transaction or Case'.

 Observe the logs.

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
4.  Set the system property com.​glide.​flow\_​trigger.​disable\_​record\_​trigger\_​cache to false.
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

Added a new system property, glide.​graphql.​require\_​snc\_​internal \(default: true\), to control whether the GraphQL API \(/api/now/graphql\) requires the internal role. When glide.​graphql.​allow\_​public\_​rest\_​service\_​access is false, authenticated external \(snc\_external\) users were rejected with 'External User Not Authorized'. Set glide.​graphql.​require\_​snc\_​internal to false to allow those users. The default behavior is unchanged.

</td><td>

Set the system property glide.​graphql.​allow\_​public\_​rest\_​service\_​access to false.

 See that any inbound graphql call from an authenticated but non-internal user \(snc\_external\) fails with: '\{'error':\{'message':'External User Not Authorized',​'detail':​''\}​,​'status':​'failure'\}​'.​

</td></tr><tr><td>

GRC: Continuous Authorization and Monitoring

 PRB2121820

</td><td>

Authorization boundary fields are missing after an upgrade from Zurich to Australia 22.x.x app versions

</td><td>

This issue occurs after upgrading the instance from Zurich to Australia with the CAM WS plugin with true up version.

</td><td>

 

</td></tr><tr><td>

Guided Tours

 PRB2096815

</td><td>

Unable to create tours on UI26 pages \(aiux/ui/&lt;table-name&gt;\_list.do\)

</td><td>

The underlying page for the URLs is the same but the parsing logic is failing to treat these URL as same context.

</td><td>

1.  Navigate to **Create new tour** page.
2.  Select **AI Experiences**.
3.  Paste in the path '/​aiux/​ui/​incident\_​list.​do'.

 Expected behavior: The**Create tour** button is enabled.

 Actual behavior: The**Create tour** button isn't enabled.

</td></tr><tr><td>

Hermes \(Family\)

 PRB2051477

 [KB3152907](https://hi.service-now.com/kb_view.do?sysparm_article=KB3152907)

</td><td>

The Hermes topic inspector falsely displays the 'unreadable messages' pop-up

</td><td>

A modal alert was introduced in the Hermes Topic Inspector to handle unreadable messages — conditions such as unsupported compression types that cause a page crash. An issue has been identified where this modal triggers incorrectly due to the improper evaluation of the unreadable\_messages flag, preventing users from inspecting topics even when no unreadable messages are present. As a result, users are unable to inspect Hermes topics despite no actionable error condition existing, resulting in unnecessary disruption to monitoring and troubleshooting workflows.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Hermes \(Family\)

 PRB2063154

</td><td>

Access on the hermes\_usage\_metrics table for the LES admin \(sn\_logstoanalytics.admin\) role

</td><td>

The LES admin \(sn\_logstoanalytics.admin\) role is missing.

</td><td>

1.  Navigate to **All** &gt; **hermes\_usage\_metrics.list** table.
2.  Select the **3 dots \(...\)** on any column.
3.  Navigate to**Configure** &gt; **Table**.
4.  Scroll down to bottom.
5.  Open ACL for Read operation.

 Observe that the LES admin \(sn\_logstoanalytics.admin\) role is missing.

</td></tr><tr><td>

Horizon iFrame Component

 PRB2094839

</td><td>

Unable to render 'allow clipboard-read' for the UI Builder \(UIB\) iFrame component

</td><td>

 

</td><td>

In the UIB iFrame component, manually add 'clipboard-read'.

 Observe that it didn't let it be rendered in iFrame.

</td></tr><tr><td>

HR Service Delivery

 PRB2068391

</td><td>

The HRSD AI agent run-as user has no configuration to bypass COE security policies

</td><td>

The run-as user of the HRSD AI agent and has no way to bypass COE security policies, so HR case rows are stripped at runtime and the agentic workflow returns no similar records.

</td><td>

1.  Create a COE Security Policy \(sn\_hr\_core\_coe\_security\_policy, Type = Read\) covering some existing HR cases.
2.  Impersonate the agent and list sn\_hr\_core\_case.

Observe that the rows are gated by the policy are not returned.

3.  Run the 'Predict service and transfer HR Cases' agentic workflow test against one of those HR cases.

 Observe this results in no similar HR cases being returned.

</td></tr><tr><td>

HR Service Delivery

 PRB2089613

</td><td>

Add a reusable impersonation API in the global scope to be used by HR Service Delivery apps

</td><td>

 

</td><td>

 

</td></tr><tr><td>

HTML Field Type Editor

 PRB2111324

</td><td>

The **TinyMCE** button ring borders do not reflect ServiceNow theme colors

</td><td>

 

</td><td>

1.  Open a demonightlybrazil instance.
2.  Switch to the Dark CVD Red Green theme in Preferences.
3.  Open any incident record page in SOW. .
4.  Switch to the 'Email' tab in the Activity Stream.
5.  Tab across the toolbar buttons.

 Expected behavior: The**Toolbar** button border color should match the globally defined ServiceNow border color for the particular theme.

 Actual behavior: It does not match, and always shows a bluish border irrespective of theme.

</td></tr><tr><td>

HTML Field Type Editor

 PRB2121201

</td><td>

In workspaces the Worknotes/comments text areas become too small and not accessible when additional toolbar items are expanded

</td><td>

 

</td><td>

1.  Open any Brazil instance.
2.  Navigate to SOW.
3.  Open any record.
4.  In the worknotes/ comments, expand the rich editor tool bar.

 Notice that the text area to enter words is very small and not displayed when the window is re-sized.

</td></tr><tr><td>

HTML Field Type Editor

 PRB2127116

</td><td>

In the workspace HTML editor, the Table of Contents **Update** button moves to a random position when hovered so it can't be clicked

</td><td>

 

</td><td>

1.  Open a record with an **HTML** field in a workspace, such as Service Operations Workspace\)
2.  Ensure tableofcontents is in glide.ui.html.editor.toolbar and glide.​ui.​html.​editor.​enabled\_​plugins.​
3.  In the HTML editor, add two lines and set them to Heading 1 and Heading 2.
4.  Put the cursor above them and insert a Table of Contents.
5.  Add a new line below and set it to Heading 3.
6.  Select inside the Table of Contents block
7.  Hover over the **Update** button, then select it.

Observe the console warnings when this happens: The component must be in a context to execute: triggerEvent — Update is not in context. The component must be in a context to execute: triggerEvent —is not in context. The component must be in a context to execute: triggerEvent —is not in context.


 Expected behavior: The**Update** button stays in place when hovered. Selecting it updates the TOC to include the new Heading 3 entry.

 Actual behavior: Hovering the**Update** button makes it jump somewhere different each time. The select doesn't register, and the TOC isn't updated. The tooltip stays floating in the HTML editor, and the warnings above are logged.

</td></tr><tr><td>

Identity

 PRB2081645

</td><td>

The job 'IAM Generate Federated ID for Table-sys\_user' causes a lock timeout

</td><td>

It's caused by the job ' 'IAM Generate Federated ID for Table-sys\_user', as it's running an update on the sys\_user table with a massive record. It also locks up another API call which has an update on the same table. It's better to cut this update into small batch to avoid the lock issue.

</td><td>

 

</td></tr><tr><td>

Impact Foundations

 PRB2125987

</td><td>

Glide scripts are required for Impact data transport between a user's instance and an Internal Impact \(IDI\) instance

</td><td>

A transport mechanism is being released for Impact onboarding and offboarding. It replaces the existing transport mechanism, which uses Service Bridge and fails often for users during onboarding and offboarding. The new transport needs two global scripts to support onboarding and offboarding.

</td><td>

 

</td></tr><tr><td>

Incident Management

 PRB2130068

</td><td>

Creating an outage from an incident in SOW does not populate task\_outage

</td><td>

Creating an outage from an incident in SOW correctly populates cmdb\_ci\_outage.task\_number but does not create a record in task\_outage, so it does not appear in the incident's related list.

</td><td>

1.  Open SOW.
2.  Open an incident.
3.  Select **Create outage**.
4.  Populate the configuration item.
5.  Confirm that the number and task number are populated and correct.
6.  Save it.

 Expected behavior: Cmdb\_ci\_outage and task\_outage records are created. The new outage is included in parent incident's outages related list after refreshing.

 Actual behavior: The task\_outage record is not created, and the new outage is not in Outages related list.

</td></tr><tr><td>

Incident Management

 PRB2142206

</td><td>

The incident\_state field is not getting updated when commenting on an incident by a caller

</td><td>

 

</td><td>

1.  Create an incident.
2.  Move the state to 'On Hold' and 'Awaiting caller' with the reason, 'Let the caller comment on incident'.

 Observe that the incident state is moved to 'In progress' but the **Legacy** field in incident table incident\_state remains in the same state.

</td></tr><tr><td>

Instance Data Replication \(IDR\)

 PRB1994565

</td><td>

If the shared key is expired before activating the consumer set, consumer set cannot be activated

</td><td>

The message, 'Shared key corresponding to shared key id %s is not found.' is triggered when the shared key expires before activating the consumer set.

</td><td>

1.  Set idr.shared.key.expiration to 300,000 on the producer side \(5 minutes\).
2.  Create a producer replication set,.
3.  Activate it.
4.  Create a consumer replication set.
5.  Approve the subscription from the producer side.
6.  Let the shared key expire from the producer side.
7.  Attempt to activate the consumer.

 Expected behavior: There is a mechanism to detect when shared key has expired, similar to auto-shared key recovery when the consumer shared key is missing.

 Actual behavior: The producer is not able to send the CONSUMER\_ACTIVATION payload due to mismatched shared keys between the producer and consumer.

</td></tr><tr><td>

ISA Equipment Model

 PRB2108745

</td><td>

Brazil compatibility fix for OT main bundle

</td><td>

 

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

Local DB Login

 PRB2115916

</td><td>

Deep link is lost after a local login when the session switches nodes, and the user lands on the default home page instead of the requested URL

</td><td>

After a local \(username/password\) login that started from a deep link, the user lands on the default home page \(/now/nav/ui\) instead of the requested URL. The user is logged in; only the deep link is lost. No error is logged. When login\_redirect.do is served by a different node, the user lands on the default home page. The user is still logged in; only the deep link is lost. When both requests are served by the same node, the deep link works.

</td><td>

 

</td></tr><tr><td>

Multi-provider Single Sign-on \(SSO\)

 PRB2120523

</td><td>

A node switch after multi-factor authentication completion breaks SSO single logout

</td><td>

No LogoutRequest/end\_session is sent \(SAML, OIDC\).

</td><td>

 

</td></tr><tr><td>

Next Experience All Menu

 PRB2091536

 [KB3159690](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159690)

</td><td>

The Next Experience 'All' menu fails or takes longer to load

</td><td>

The issue occurs in Zurich, Australia, and Brazil.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2039347

</td><td>

Pop-up modals for elements in the Next Experience banner are misaligned to the icons

</td><td>

This issue occurs in Australia.

</td><td>

1.  Log in to an Australia instance
2.  From the banner, select the **Notifications Bell** or the **PA** icon.

 Observe that the pop-up modal expands down from the **Domain** icon or the search bar, not the icon that was just selected.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2057599

</td><td>

Navigation from the **Action** button doesn't work

</td><td>

No navigation occurs or the expected page doesn't load.

</td><td>

1.  Open the application or webpage containing the **Action** button.
2.  Select the **Action** button intended to trigger navigation.

 Observe that no navigation occurs or the expected page doesn't load.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2077076

</td><td>

In NextWave, the voice input keyboard shortcut doesn't work when the Otto panel is open

</td><td>

 

</td><td>

1.  Log in to an instance.
2.  Once loaded, press Opt + Shift + V.

Observe that Otto opens with voice input enabled.

3.  After speaking the question, submit the query.
4.  When Otto is open, press the shortcut again.

 Observe that the voice input doesn't activate.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2090838

</td><td>

'Say hello to ServiceNow Otto' pop-up appears over the Clone Admin Console authentication flow, disrupting the authentication flow each time

</td><td>

The pop-up has no persistent dismiss option and it reappears on reload/reflow of the page. The portal-only system property doesn't suppress it in this flow.

</td><td>

1.  Trigger the Instance Clone authentication flow \(Clone Admin Console\).

Observe that the 'Say hello to ServiceNow Otto' pop-up renders over the authentication UI.

2.  Attempt to dismiss it.

 Observe that the pop-up has no persistent dismiss option and it reappears on reload/reflow of the page.

</td></tr><tr><td>

Now Assist Nextwave Experience

 PRB2096461

</td><td>

The Nextwave Live Agent continues showing the routing spinner after the agent has accepted and joined the conversation from a custom topic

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

Two issues were found on the client credentials integration page in Inbound Integrations. A user with only the oauth\_admin role sees the active checkbox unchecked on an active integration. An admin sees it checked on the same record. Changing an OAuth Application User on an existing integration shows the success message, but the change is not saved. The same change on the classic Application Registry form saves correctly.

</td><td>

 

</td></tr><tr><td>

OAuth

 PRB2128088

</td><td>

OAuth traffic can't be rate-limited per user, allowing a single caller to abuse API traffic without throttling

</td><td>

The ADC/network team enforces per-user rate limits by mapping each authenticated request to its user. For OAuth-authenticated requests, Glide doesn't return any caller identifier, so the ADC cannot map the bearer token to its user. As a result, OAuth traffic bypasses the per-user rate limiting already applied to basic authentication — a single OAuth client can issue requests at an unbounded rate, enabling rate limit abuse and potential denial-of-service impact on the instance.

</td><td>

1.  Send a request authenticated with a valid OAuth access token.
2.  Inspect the response headers.

</td></tr><tr><td>

OneExtend

 PRB2101779

</td><td>

IT Service Management \(ITSM\) Zero Touch Service Desk Agent \(DARE\) executions have empty AI usage logs

</td><td>

Assist consumption reporting is incomplete for the ITSM agent. Its execution records have empty AI usage log values, so its usage can't be reliably reported in the dashboard.

</td><td>

1.  Open **Execution Plans** in the instance.
2.  Filter the **Agent** field for ITSM Zero Touch Service Desk Agent \(DARE\).
3.  Review the **AI usage** log field on the matching completed or terminated records.
4.  Open **AI Agent Analytics** &gt; **Assist consumption** and check the ITSM agent's consumption.

</td></tr><tr><td>

OneExtend

 PRB2106957

</td><td>

Add default assists for AI\_AGENT strategy in cases where licensing metadata isn't added

</td><td>

Currently, there's no default assists setup for AI\_AGENT strategy. Agentic uses tiers for licensing and default isn't needed. But for ZTSD, special handling is added and a default for Agentic is needed.

</td><td>

 

</td></tr><tr><td>

OneExtend

 PRB2117273

</td><td>

OneExtendService Off-Glide execution of the Record Summarization capability returns a null transaction ID, breaking mobile summarization and resolution notes flow

</td><td>

 

</td><td>

 

</td></tr><tr><td>

OneExtend

 PRB2121845

</td><td>

When an agents calls a skill, then calls another skill, the sub components don't get triggered

</td><td>

When the agent calls a skill, calls another skill, then calls a script, the script call \(or any other component\) doesn't happen. When triggering the parent skill from skill kit, it works.

</td><td>

 

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2096133

</td><td>

The 'Please disable your pop-up blocker to use this feature' dialogue box appears and blocks it after an upgrade to Brazil

</td><td>

The pop-up window appears briefly and then immediately disappears. The following error message is displayed: 'Please disable your pop-up blocker to use this feature.'.

</td><td>

1.  Open a Brazil instance.
2.  Navigate to any list view.
3.  Add the '**Assigned to** field' as a column if it is not already displayed.
4.  Double-click the '**Assigned to** field' for one of the records.
5.  Select the **Search** icon.

 Expected behavior: The dialogue box should not appear.

 Actual behavior: The dialogue box of 'Please disable your pop-up blocker to use this feature' appears.

</td></tr><tr><td>

PAXE Record Experience

 PRB2106325

</td><td>

The number of drafts isn't loading

</td><td>

Upon loading, it displays \(0\), but has drafts. On selection, it loads the drafts.

</td><td>

 

</td></tr><tr><td>

PAXE Record Experience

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

PAXE Record Experience

 PRB2106785

</td><td>

The MIM genAI variable resolution worked without selecting in the composer by switching the template, but now, in Australia, users need to focus on the composer to trigger it

</td><td>

 

</td><td>

1.  Navigate to major incident., select communicate tab.
2.  Select **Compose** of one of the email mass communication.
3.  Ensure that templates are configured for incident\_alert\_task.

</td></tr><tr><td>

Platform Analytics Component API

 PRB2056137

</td><td>

In Data Visualization, the 'Not used in any dashboard' card displays incorrect metrics

</td><td>

 

</td><td>

 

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

Platform Analytics Dashboard

 PRB2119164

</td><td>

Users are unable to switch dashboards in the Application Portfolio Management workspace after upgrading the Enterprise Architecture workspace to Brazil

</td><td>

Enterprise Architecture workspace Brazil Upgrade: Unable to switch dashboards in the Application Portfolio Management workspace.

</td><td>

1.  Open the Enterprise Architecture workspace
2.  Open the 'Dashboards' tab.
3.  Switch the dashboard.

 Observe that the user cannot display this dashboard, and that this occurs for every dashboard.

</td></tr><tr><td>

Platform Analytics Dashboard

 PRB2129845

</td><td>

A non-admin user can edit a dashboard on a Brazil instance but not on previous releases

</td><td>

A non-admin user is able to see and use the **Edit** button on a Platform Analytics dashboard in the Brazil instance, which should not be allowed based on sharing permissions.

</td><td>

1.  Log in to the Brazil instance as an admin user.
2.  Navigate to the dashboard.
3.  Confirm the **Edit** button is visible and functional.
4.  Impersonate a non-admin user.
5.  Open the same dashboard URL.

Observe that the **Edit** button is visible and usable, allowing edits despite restricted sharing roles.

6.  Repeat steps 1 to 6 on an instance on a previous release to confirm the **Edit** button is not visible to non-admin users.

 Expected behavior: Non-admin users should not see or be able to use the**Edit** button.

 Actual behavior: Non-admin users can see and use the**Edit** button on an instance on a previous release.

</td></tr><tr><td>

Platform Licensing

 PRB2087750

</td><td>

An App Engine subscription is unmapped automatically when users upgrade to Australia

</td><td>

After an upgrade, two custom tables \(sn\_​admin\_​center\_​admin\_​center\_​custom\_​table,​ app\_​engine\_​global\_​custom\_​table\)​ lost their App Engine entitlement mapping in ua\_custom\_table\_inventory, with no config or subscription change behind it. The only trigger was system.upgraded. The root causes is system.upgraded fires Usage​Analytics​Script​Utils.​handle​Post​Upgrade​Activities\(\)​,​ which is SMV1 code, not SMV2. That chain runs UALicensePostUpgradeJob &gt; UALicenseDownloaderJob &gt; postProcess\(\) &gt; platLicPostProcess\(\), which checks Licensing​Utils.​does​SKUAllotment​Exist\(PLATFORM\_​ONLY\_​SKU\_​TYPE\)​ against UALicArtifactMgr's in-memory cache. On a freshly upgraded node, that cache hadn't loaded yet, since PR \#167689 removed the synchronous getInstance\(\).initialize\(\) call at startup to save ~4 minutes of boot time, trusting the daily Licensing Engine job to warm it instead. The allotment check can't tell 'no allotment' apart from 'cache not loaded yet,' received an empty result, and called unmap​Custom​Table​From​Allotment\(\)​,​ stripping both entitlements.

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

 PRB2080757

</td><td>

The 'Regions' attributes are missing on a form when users create a Dynamic Translation connection

</td><td>

An error displays.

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

Process Mining Workspace

 PRB2109032

</td><td>

A project created in Yokohama is missing in Brazil

</td><td>

 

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

Project Management

 PRB2033720

</td><td>

Duplicate cost plan breakdown records are created

</td><td>

When a cost plan is created or updated, the system needs to find or create a task-type breakdown record in the cost\_plan\_breakdown table for each fiscal period and expense type combination. The logic for this lives in PPMRollup RecordFinder. findOrCreate RollupRecord ForEntity\(\). The method works as follows: Query cost\_plan\_breakdown for a record matching task + fiscal\_period + expense\_type + breakdown\_type. If no record is found, insert a new one. These are two separate database operations with no locking between them. When two threads execute this logic concurrently for the same cost plan and fiscal period — which happens when a Flow Designer flow triggers cost plan creation actions in parallel, or when two events \(resource\_​plan.​update\_​cost\_​plan\)​ are fired simultaneously for the same resource plan — both threads perform the existence check at the same time, both find zero records, and both proceed to insert. Since there is no unique constraint on the cost\_plan\_breakdown table for the combination of task + fiscal\_period + expense\_type + breakdown\_type, both inserts succeed and two identical logical records are created. The DB logs from the instance show two INSERT statements into cost\_plan\_breakdown for the exact same task, fiscal\_period, and expense\_type, executed 2ms apart on two separate scheduler worker threads \(worker.4 and worker.6\) in different transactions.

</td><td>

 

</td></tr><tr><td>

Recommended Actions

 PRB2126305

</td><td>

The **Search** tab count, header message count, and results are rendered based on previously cancelled filters even though no filter is applied

</td><td>

 

</td><td>

1.  Open any case in the CSM Workspace.
2.  Navigate to **Recommended actions** &gt; **Search** tab &gt; **Filters**.
3.  Select any source, for example, 'Cases'.
4.  Select **Cancel/Back**.
5.  Observe that results do not change.
6.  Select **Filters**.
7.  Select **Apply**.

 Expected behavior: Since it is a cancelled filter and not applied, there should not be any change in results or counts

 Actual behavior: The results are filtered based on the 'Cases' source, and the**Search** tab count and the header message changed.

</td></tr><tr><td>

Request Management

 PRB2104678

</td><td>

Unnecessary extra section on KB Article Template form post upgrading to BP1 from AP4

</td><td>

 

</td><td>

Navigate to the form for creating a KB article Notice the extra collapsible section.

</td></tr><tr><td>

Restricted Caller Access \(RCA\)

 PRB2109946

 [KB3229093](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229093)

</td><td>

Update set artifacts imported to a Brazil instance are assigned random scopes

</td><td>

On Brazil instances, artifacts created in the global scope can be assigned to an unrelated scope when an update set containing them is committed. Affected artifacts \(for example, business rules or script includes\) then don't behave as global, which breaks functionality. This happens when the background worker that commits the update set keeps the scope of a restricted caller access record it invalidated during an earlier commit.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Seismic Framework

 PRB2095480

</td><td>

The Service Operations Workspace \(SOW\) Services Overview 'Running transaction' banner is a false positive, and inflates WPT UI timings

</td><td>

On the SOW 'Services Overview' page \(/now/sow/srm-services\), a 'Running transaction: N Seconds' banner appears and keeps counting up \(observed values ranging from ~24s to 423s across runs\) well after the page content has visibly finished loading.

</td><td>

1.  Navigate to **Service Operations Workspace** &gt; **Services**.
2.  Load the 'Services Overview' page.

Observe the 'Running transaction: N Seconds' banner.

3.  Navigate to **DevTools** &gt; **Network** tab.
4.  Confirm no single request is running for a duration matching the banner's counter
5.  Run a WPT capture against this page/list view.

 Notice that visual 'Complete' does not stabilize until the banner stops updating or is dismissed, inflating the reported load time.

</td></tr><tr><td>

Server-side scripts

 PRB2117048

</td><td>

KittyScript should invoke security callback on new

</td><td>

 

</td><td>

WIP.

</td></tr><tr><td>

Service Catalog

 PRB2128806

</td><td>

The legacy Expert Panel Advanced Redirect scripts fail after upgrading Australia due to sandbox execution changes

</td><td>

Following the Australia Patch 5a upgrade, the legacy Expert Panel/Wizard Advanced Redirect scripts may fail during execution, preventing the expected redirect.

</td><td>

1.  Open a legacy Expert Panel/Wizard configured with an Advanced Redirect Panel.
2.  Ensure that the Advanced Redirect script assigns the target URL to the answer variable.
3.  Execute the Wizard and proceed to the redirect step.

Observe that the redirect fails with a KittyScript evaluation error.


 Expected behavior: The Wizard should evaluate the Advanced Redirect script and navigate to the configured destination.

 Actual behavior: The redirect fails with a KittyScript syntax error and an associated ClassCastException in Expert​Panel​Redirect​URL.​generate​Redirect.​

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

Session Management

 PRB1787884

 [KB1651518](https://hi.service-now.com/kb_view.do?sysparm_article=KB1651518)

</td><td>

There's a translation error on automatic session expiry in the activated German language package

</td><td>

The translation error on the automatic session expiry and activated language package always shows the message in English: 'Required to provide Auth information'.

</td><td>

1.  Hop to any Washington DC or later instance.
2.  Install any Language Plugin, such as French or German.
3.  Set the property to 'glide.ui.session\_timeout' to two minutes.

 Observe that a pop-up occurs in English with the message, 'Session expired \(401\) Required to provide Auth information. In German for example, it should translate to 'Sitzung abgelaufen \(401\).'.

</td></tr><tr><td>

Standard Ticket Page

 PRB2128450

</td><td>

The 'Activity' tab fails with JSONException JSONObject\[user\_id\] not found for Japanese users when the incident has a sent email for the Service Portal Standard Ticket

</td><td>

The ITIL user sees '読み取り可能なコメントフィールドがありません' \(No readable comment field\) in the 'Activity' tab, and admin users see 'org.json.JSONException: JSONObject\[user\_id\] not found.'.

</td><td>

1.  Create a user with the ITIL role and the 'Language = Japanese'.
2.  Create an incident.
3.  Add a sys\_email record to it with 'Type = sent'.
4.  Impersonate the user.
5.  Open /​sp?​id=​ticket&amp;​table=​incident&amp;​sys\_​id=​.​

 Expected behavior: The 'Activity' tab shows the**Comment** field and the activity stream, including the email entry.

 Actual behavior: The 'Activity' tab shows '読み取り可能なコメントフィールドがありません' \(No readable comment field\). Admins also see 'org.json.JSONException: JSONObject\[user\_id\] not found. - Failing widget: 'Standard Ticket Conversations' \(a54beb3a87f10010e0ef0cf888cb0bba\)​ called from: 'Standard Ticket Tab' \(d1cfa4ea131d0810da297ad66144b091\)​'.​

</td></tr><tr><td>

Strategic Planning

 PRB2098902

 [KB3228833](https://hi.service-now.com/kb_view.do?sysparm_article=KB3228833)

</td><td>

Design issues in the 'Team settings' page

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Stream Connect Core

 PRB2094648

</td><td>

There are missing certificates during upgrades

</td><td>

 

</td><td>

1.  Install the com.glide.hub. stream\_connect. replication.kafka.
2.  Upgrade to Australia.
3.  Check if the certificates for STREAM\_CONNECT\_HERMES\_MID is there.

</td></tr><tr><td>

Stream Connect Core

 PRB2112974

</td><td>

Performance issues when opening a Stream Producer configuration once it has days of related CDC Statistics

</td><td>

When a Stream Producer uses the JavaScript Object Notation \(JSON\) serializer, reference fields aren't written in a consistent format. A reference field is written as an object with sys\_id and display\_value when the referenced record has a display value, but otherwise as a plain string. Consumers that use a fixed schema or typed parsing can fail when the field changes shape between messages.

</td><td>

1.  Create a Stream Producer configuration on the incident table with the JavaScript Object Notation \(JSON\) serializer.
2.  Insert an incident with the **Caller** field set to a user that has a name.
3.  Insert an incident with the **Caller** field empty.
4.  Insert an incident with the **Caller** field set to a user whose name is blank.
5.  Compare the current.caller\_id field across the three Kafka messages.

 Expected behavior: The caller\_id field is always an object with sys\_id and display\_value, and the values are empty strings when there is nothing to show.

 Actual behavior: The incident with a named caller produces an object. The incidents with an empty caller or a caller with a blank name produce a plain string \(an empty string or the sys\_id\).

</td></tr><tr><td>

Survey Management

 PRB2115103

</td><td>

The Performance dashboard on KDEV after upgrading to v1.2.2 is missing prior dashboard improvements, and shows identical values for routing journey metrics 1 and 2

</td><td>

After upgrading ITSM L1 AI Specialist, some of its content may not get updated. The Performance dashboard, for example, may show older content: routing journey metrics 1 and 2 show the same value, and the counts and rate metrics section is missing from the 'Detailed view' tab.

</td><td>

1.  On KDEV upgraded to v1.2.2, open the AIS performance dashboard.
2.  Navigate to the routing journey section.
3.  Compare metric 1 and metric 2.

Observe that both show the same value.

4.  Open the 'Detailed view' tab.

 Observe that the counts and rate metrics section is not present.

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

Refer to the listed KB article for details.

</td></tr><tr><td>

System Scheduler

 PRB2093016

</td><td>

Cluster​Control.​get​Pause​Control​For​Read\(\)​ rebuilding a full GlideRecord triggers rhino environment initialization

</td><td>

During a CPU regression investigation, the dominant driver was traced to the 'Implementation Jobs Monitor' scheduled job firing far more frequently than its configured 2-minute repeat \(its sys\_trigger next\_action/run\_start were stuck at 1970-01-01, so the scheduler treated it as perpetually overdue and re-armed it roughly every 0.27s instead of every 120s\). That trigger-timestamp defect has already been filed/fixed separately. While reviewing the code this hot job exercises, a secondary, independent inefficiency was found in Cluster​Control.​get​Pause​Control​For​Read\(\)​ that is worth fixing on its own merits, since it sits on a path called very frequently regardless of the trigger bug. On every cache hit, it reconstructs a full GlideRecord purely to hand the caller a read-only view. The two known callers only ever read scalar state off the result. Neither caller updates the record, dot-walks to related records, or otherwise needs live GlideRecord semantics — both only need PAUSED and optionally PAUSE\_COUNT, plus an exists/valid check. The cache already holds a raw table snapshot; rebuilding a GlideRecordFactory/ GlideRecordITable object graph around it on every call is unnecessary allocation and CPU work for something that could be served from a tiny cached immutable value object computed once when the cache is populated.

</td><td>

 

</td></tr><tr><td>

Table Administration and Data Management

 PRB2032949

 [KB3158455](https://hi.service-now.com/kb_view.do?sysparm_article=KB3158455)

</td><td>

Online alter isn't selected if there's a type change through an update set causing rapid WAL growth

</td><td>

The 'Fix Shadow Table Schema' job triggers the following alter on shadow tables failing and retrying in a loop: 'ALTER TABLE sh$sn\_ind\_tmt\_orm\_product ALTER COLUMN 'u\_product\_order\_item\_id' TYPE SNCVARCHAR\(40\) INT --&gt; SNCVARCHAR\(40\) failing due to impactful\_transaction\_timeout '. As it's failing and retrying in a loop, it causes DB growth to Navigate to 90%. It is almost recurring at an interval of every couple of days. Sometimes the job is killed and sometimes it automatically finishes after ~12 hours.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Telemetry Glide Infrastructure

 PRB2096511

</td><td>

The UserPropertyChangeSyncJob runs for hours after the re-seed threshold is hit: pollAndGetLatestRecordTime\(\) reads and deserializes the entire remaining CDC queue

</td><td>

The 'User Property Change Sync Job' ran 29.5 hours when it normally takes 5 to 25 minutes on the instance. As a result, one scheduler worker is busy for the duration, the next daily run is skipped, and the UXA user-property data lags until the run finishes.

</td><td>

1.  Open a production instance with UPS enabled \(glide.​analytics.​user\_​props.​feature.​enabled=​true\)​ with at least one **sys\_user** field configured in sys\_​analytics\_​user\_​property\_​config.​
2.  Run a bulk update touching many sys\_user \(or sys\_user\_has\_role\) records so that cdc\_queue\_uxa\_user\_props has well over 50,000 entries beyond the threshold \(for example, update 1M+ users, or a full IAM federated ID regeneration\).
3.  Run the 'User Property Change Sync Job' scheduled job.

 Expected behavior: After the threshold is hit, the job creates the CDC re-seed request and finishes within seconds, regardless of the size of the remaining backlog.

 Actual behavior: The job sends ~50,000 changes, then keeps running. The memory-watcher stacks show User​Property​Change​Poller.​poll​And​Get​Latest​Record​Time &gt; ReplicationTableReader.poll &gt; Glide​Record​Replicated​Entry​Converter.​to​Entry.​ The runtime grows linearly with the number of remaining queue entries \(hours for millions\).

</td></tr><tr><td>

Telemetry Glide Infrastructure

 PRB2099481

</td><td>

The CDC re-seed returns zero rows when the glide.sys.date\_format is not y'yyy-MM-dd', createCDCSeedRecord builds the filter in the display format, and gs.dateGenerate parses internal format

</td><td>

When the User Property Change Sync Job crosses glide.​analytics.​user\_​prop\_​change.​threshold \(default 50K\), User​Property​Change​Poller.​create​CDCSeed​Record\(\)​ creates a CDC re-seed to cover the skipped changes. It formats the window ends with getDisplayValue\(\) with the system display format and stores them in the filter as gs.​date​Generate\('&lt;date&gt;​',​'&lt;time&gt;​'\)​.​ Then gs.dateGenerate parses with the internal format yyyy-MM-dd HH:mm:ss. With any other date format, the parse fails and returns an empty value, the BETWEEN side becomes sys\_created\_on IS NULL, and the re-seed matches 0 rows. The user-properties REST endpoint answers '200' with an empty users array \(render\_size: 39\) and the Valk sync service logs, 'Total of 0 rows inserted'. Every change past the threshold is never synced to UXA, so user filters stay stale for the affected users.

</td><td>

1.  On a test instance set the glide.sys.date\_format to 'dd-MMM-yyyy'.
2.  Set glide.​analytics.​user\_​prop\_​change.​threshold to '10'.
3.  Queue more than 10 changes \(for example, insert or delete a few sys\_user\_has\_role rows\).
4.  Run the 'User Property Change Sync Job'.
5.  Open the new CDC row in sys\_analytics\_user\_prop\_sync.

Observe that filter\_condition contains a dd-MMM-yyyy date inside gs.dateGenerate. For example, gs.​date​Generate\('08-​Oct-​2026',​'08:​44:​39'\)​.​

6.  Request /​api/​now/​analytics/​user-​properties?​sync\_​id=​ \(KAA-signed, or watch the Valk sync service log for that sync\_id\).

 Expected behavior: The response contains the users changed in the skipped window.

 Actual behavior: The empty users array \(render\_size 39\) and 'Total of 0 rows inserted' occur. The same steps return the users with glide.​sys.​date\_​format=​yyyy-​MM-​dd.​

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

 PRB2097102

</td><td>

Disable loanable semaphores by default in Brazil

</td><td>

 

</td><td>

 

</td></tr><tr><td>

UI Actions

 PRB2113286

</td><td>

After upgrading Australia, public and guest users are blocked from UI actions that were previously accessible

</td><td>

Setting the com.glide. ui\_actions\_ require\_auth\_ when\_no\_roles system property to false doesn't restore the previous behavior for UI actions that have no roles.

</td><td>

1.  Create the com.glide.ui\_actions\_require\_auth\_when\_no\_roles system property and set it to 'false'.
2.  Open a new incognito window and navigate to the instance login page without logging in.
3.  Open the browser inspector console and send a POST request to the /api/now/sp/uiaction/&lt;sys\_id&gt; endpoint to run the UI action that creates a table from the v\_table\_creator table. Include only a table label and name in the request \(for example, 'KX Guest Tbl' and 'u\_kx\_guest\_1'\).

 Expected behavior: The response contains a business rule error because the request doesn't declare any fields for the table, which shows that the UI action started running.

 Actual behavior: The response doesn't contain the business rule error, which shows that the UI action didn't run.

</td></tr><tr><td>

UI Field Administration

 PRB2104012

</td><td>

The TinyMCE editor iframe has no title in Brazil, and the frame does not have an accessible name \(axe frame-title, WCAG 4.1.2\)

</td><td>

 

</td><td>

1.  Log in to an instance as crm.admin.
2.  Open the CRM Workspace.
3.  Open the case.
4.  In the Activity Stream 'Compose', select **Comments**.
5.  Select the editor.
6.  Right-click inside the editor area.
7.  Choose 'Inspect'.
8.  In the Elements panel, select the parent **&lt;iframe class='tox-edit-area\_\_iframe'&gt;**.
9.  Look at the iframe's attributes, and at Computed Properties.
10. Observe the name in the Accessibility pane.
11. Run an AXE DevTools scan.
12. Select the pop out in the modeless window.
13. Repeat steps 1 to 10 for the editor inside the modeless.
14. Repeat the steps on crmagentxaustralia to compare.

 Expected behavior: The editor iframe has a non-empty accessible name, as it does on Australia \(title='Rich Text Area'\), both inline and in the modeless. AXE reports no frame-title violation.

 Actual behavior: In Brazil, iframe.tox-edit-area\_\_iframe has no title attribute. It is computed accessible name is empty, inline and in the modeless. AXE reports frame-title on both iframes. On Australia, the same steps pass.

</td></tr><tr><td>

UI Field Administration

 PRB2132632

 [KB3231012](https://hi.service-now.com/kb_view.do?sysparm_article=KB3231012)

</td><td>

Markdown KB articles render blank in kb\_view, and kb\_view\_common\_content loads missing scripts/​sn-​markdown-​editor/​markdown-​editor-​bundle.​min.​js \(404\)

</td><td>

After upgrading Buildtools1 \(BT1\), every knowledge article with article\_type = markdown displays no body content in the classic kb\_view.do page. The header, author info and 'Helpful?' footer render, but the article body is empty.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UI Field Administration

 PRB2143018

</td><td>

Character-limit field messages cannot be disabled

</td><td>

 

</td><td>

1.  Initiate any base instance.
2.  Proceed to any workspace by navigating through **Workspaces** &gt; **Service Operations Workspace \(SOW\)** &gt; **List** &gt; **Incidents** &gt; **New**.
3.  **Select** fields like **Short Description**and **Number**.

Observe the field messages.


 Expected behavior: Users are provided an option for to enable/disable field messages.

 Actual behavior: Field messages regarding character limitation is displayed for input fields. These messages may clutter the form view.

</td></tr><tr><td>

Upgrade Center

 PRB2140323

</td><td>

The StackOverflow in NoMetadataColumnManager during node startup causes an instance outage

</td><td>

 

</td><td>

-.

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

 PRB2071698

</td><td>

Any error from the question wizard triggers false positive and 'running transactions' message and it stays forever in Catalog Builder

</td><td>

 

</td><td>

1.  Navigate to Catalog Builder.
2.  Create new catalog item.
3.  Choose a template.
4.  Tab into the 'Question' tab.
5.  Select **Insert new question**.
6.  Open the **Mandatory** field and create a question.
7.  Select **Insert question** again and try creating question with same name.

Observe that it will throw duplicate question error, which is expected.

8.  Close the question pop-up.

 Observe the running transaction message in the screen which is there and remains stuck.

</td></tr><tr><td>

UX Framework

 PRB2090859

</td><td>

Optimize static-​page-​fragment-​asset-​cache by making it a hard reference, using per-key locking, and lazily computing Static​Page​Fragment​Asset​Manifest only when static page-fragment asset data is requested

</td><td>

There are long running $uxapp.do transactions.

</td><td>

 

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

 PRB2098859

</td><td>

UXFSnapshot.saveUXFSnapshot re-binds an existing sys\_ux\_snapshot to a different step when the hash matches

</td><td>

One step's UXF snapshot can be silently taken over by another step. This is a write on a UXF-owned table that bypasses any record-level check on the original step.

</td><td>

1.  Navigate to Automated Test Framework &gt; Tests.
2.  Select **New**.
3.  Name it uxf-rebind-repro, then save.
4.  In the Test Steps related list, add two steps of any type. For example, use 'Open a Form' for both on any table.
5.  Open sys\_​atf\_​step\_​list.​do?​sysparm\_​query=​test.​name=​uxf-​rebind-​repro.​
6.  Right-click each step and choose 'Copy sys\_id'.
7.  Call the first one STEP\_A and the second STEP\_B.
8.  While logged in as an ATF user, open /sys\_uxf\_snapshot\_list.do in its own tab.
9.  Run this in the browser console, once for each step.
10. Open /sys\_uxf\_snapshot.do?sys\_id= and /​sys\_​uxf\_​snapshot\_​list.​do?​sysparm\_​query=​test\_​step=​.​

 Expected behavior: Step B gets its own new snapshot record, and step A keeps 6adf56b5…. Alternatively, the existing record is reused without changing which step owns it.

 Actual behavior: STEP\_A saves 200 \{'result':​'6adf56b53bfb47d097f3d1c693e45ace'\}​ and STEP\_B saves with the same hash: 200 \{'result':​'6adf56b53bfb47d097f3d1c693e45ace'\}​.​ This is the same sys\_id, so no new record was created for step B.

</td></tr><tr><td>

UX Framework

 PRB2105014

</td><td>

Survey Center updates for a new release

</td><td>

This is a product update.

</td><td>

 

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

Under GIG, the gateway fixed thread pool is sized only by whether a node is a worker. All worker nodes share one instance-wide allow-list \(the worker cap, API\_INT by default\), and every other node shares one instance-wide glide.​gateway\_​fixed\_​thread\_​pool.​core\_​size / max\_size pair. An instance that runs several worker pools can't size them separately.

</td><td>

1.  On a GIG-enabled instance, run two worker pools with different roles, for example sys\_cluster\_state.role = Worker on some nodes and Worker.Reporting on others.
2.  Try to give the Worker.Reporting nodes a different gateway pool size from the 'Worker' nodes.

 Observe there's no setting for it: both pools get the same worker cap from glide.​gateway\_​fixed\_​thread\_​pool.​worker\_​semaphore\_​allowlist,​ and changing core\_size / max\_size affects every non-worker node on the instance. Users expect an operator can size the gateway pool for one role \(and participation\) without affecting other nodes.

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

 PRB2091219

</td><td>

There's a usage log creation issue when running a tool

</td><td>

On a domain-separated instance, tool executions for AI agents running off-glide \(for example, a Zero Touch Service Desk worker triggered by an incident\) run in the run-as user's home domain instead of the conversation's domain. On-glide, the same tool executions run in the correct domain. As a result, tool execution records \(sn\_aia\_tools\_execution\) are created in the user's domain \(often global\), so they don't show up on the execution plan, which is in the correct domain. Skill usage logging fails with '\[OG\] Error while logging the usage of skill ...'. This also happens when the user's home domain can't see the conversation's domain \(for example, a sibling or child domain\).

</td><td>

1.  Enable domain separation.
2.  Log in as some user.
3.  Switch the domain to a different one.
4.  Start an offglide conversation.
5.  Select a topic.

 Observe that there's a usage log failure.

</td></tr><tr><td>

Virtual Agent

 PRB2094745

</td><td>

There's an ArrayIndexOutOfBoundsException in Agent​Tool​M2​MCache.​get​Cache​Value when cache key parts are all empty

</td><td>

AgentToolM2MCache. getCacheValue\(String key\) \(AgentToolM2MCache.java:32-33\) throws 'java.​lang.​Array​Index​Out​Of​Bounds​Exception:​ Index 0 out of bounds for length 0' when key.split\(DELIMITER\) is called on a key composed entirely of delimiter sequences. String.split\(\) strips all trailing empty strings from its result by default. If every field \(sysId, name, agentId, language\) passed into getCacheKey\(...\) is blank, the resulting key contains only delimiter text, and split\(DELIMITER\) collapses to a zero-length array. The subsequent keyParts\[0\] access on line 33 then throws the error.

</td><td>

1.  On an instance with an assistant configured for NextWave/premium chat, add a survey fallback.
2.  Save.
3.  Blank out the survey.
4.  Save.

This creates a record in the sys\_cs\_context\_profile\_tool table with an empty tool column.

5.  Navigate to Configured Assistant.
6.  Try to start a conversation.
7.  Expected behavior: The conversation starts correctly
8.  Actual behavior: Handshake fails with an ArrayIndexOutOfBounds exception.

</td></tr><tr><td>

Virtual Agent

 PRB2096880

 [KB3235312](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235312)

</td><td>

Double line breaks \(\\n\\n\) fail to render correctly in Virtual Agent responses in Australia

</td><td>

After an upgrade of the instance to Australia, the line breaks are not working. \\\\n is not adding any space to the next line.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Virtual Agent

 PRB2101261

</td><td>

The pipeline should allow for cases where the transition\_message from Planner 1 is empty

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2104912

</td><td>

The **Cancel** button is replaced with the **End Chat** button before the agent accepts the work item

</td><td>

 

</td><td>

1.  Start a chat from /sp.
2.  Try connecting to a live agent by having Fred Luddy online on a different browser.

 Observe that the **Cancel** button disappears and is replaced with the **End Chat** button before the work item is accepted.

</td></tr><tr><td>

Virtual Agent

 PRB2108552

</td><td>

Message​Batching​Session.​send​Texts​To​Translation​If​Applicable\(\)​ clears the cached session's conversationId, so later sends fail with Dynamic Translation on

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

When an off-Glide topic finishes, the pop reload fails with 'Cannot recover task - task no longer exists', and the user sees 'Sorry, there was a problem'. Log query results: 49 failed conversations across 6 instances in 2 days. Every failed conversation follows the same pattern: the first tool call that loads the conversation is a non-topic tool with an agent ID, and a topic tool runs later.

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
3.  Set com.​glide.​cs.​nested\_​agent.​await\_​timeout\_​seconds to a small value, such as 60.
4.  Start a conversation and trigger the topic that launches the agent.
5.  While the agent is running, stop the agent or its orchestrator so it never sends completion.
6.  Wait past the timeout. The holder task stays in the awaiting state.
7.  Type a message.

 See that it is dropped and the conversation never recovers.

</td></tr><tr><td>

Virtual Agent

 PRB2129844

</td><td>

The 'Unread' count is not updating for the **Now Assist Panel \(NAP\)** icon

</td><td>

The count on the **NAP** icon does not increase.

</td><td>

1.  Check the count in the **NAP** icon.
2.  Select the **NAP** icon.
3.  Enter 'what is spam'.
4.  Immediately close the NAP panel.
5.  Check if count increased by 1.

 Observe that the count did not increase.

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

Virtual Agent Web Client

 PRB2102644

</td><td>

The Doc Q&amp;A and Web Search icon in the chat panel are missing when entering these modes

</td><td>

This issue was observed in Brazil, but is visible as expected in Australia.

</td><td>

1.  Open /esc where the Enhanced Chat is enabled on a portal.
2.  Ensure to enable the doc Q&amp;A and web search feature enable in the assistant page.
3.  On the Enhanced chat input area, select the **Attachment** icon / **Web search** icon.

 Expected behavior: There should be a proper icon next to 'Ready for web' search message in the chat panel.

 Actual behavior: The icons are missing on a Brazil instance but visible in an Australia instance.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2142810

</td><td>

The legacy NLU web client renders links within the web client iframe instead of opening a new tab

</td><td>

 

</td><td>

1.  Enable the legacy NLU web client.
2.  Create an NLU topic with a script that returns a link.
3.  Navigate to /esc \(or whichever portal has the legacy NLU client\).
4.  Run the topic.
5.  Select the link in the response.

 Expected behavior: The link brings the user to a new tab.

 Actual behavior: . The link opens up in web client iframe.

</td></tr><tr><td>

Visual Task Boards

 PRB2101009

 [KB3235354](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235354)

</td><td>

VTB boards with relative date filters sync to zero cards after the javascript: term rejection

</td><td>

There are zero cards, even though the cars should match the date condition.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Visual Task Boards

 PRB2118361

</td><td>

The checklist item actions are distorted

</td><td>

 

</td><td>

1.  Create a data driven board.
2.  Open a card.
3.  Add a checklist item.

 Observe that the checklist item actions look distorted.

</td></tr><tr><td>

VMware Discovery

 PRB2084740

</td><td>

The ESX 'Create OS SW Record' business rule overwrites the SAM-owned active flag and deletes the install it just created when os\_version is blank

</td><td>

Two issues were discovered: Discovery overwrites the SAM-owned **Active** field and a blank os\_version makes the business rule delete the record it just created.

</td><td>

Scenario 1:

 1.  Install SAM Pro \(com.snc.samp.core\).
2.  Set the property 'com.​snc.​samp.​exclude\_​device\_​flag' to a **Boolean** field on cmdb\_ci\_hardware.
3.  Discover an ESX host via vCenter so a cmdb\_sam\_sw\_install row is created \(display\_name = ESX, publisher = VMware\).
4.  Set the exclude flag on that ESX CI.
5.  Run the scheduled job 'SAM - Adjust installs for excluded CIs'.

Observe that the install goes active = false.

6.  Re-run vCenter discovery for that host \(or update the ESX CI in any way\).

 Observe that 'active = true' is on the install record again, while primary\_key and discovery\_model remain empty.

 Scenario 2:

 1.  Take an ESX CI that has a non-empty OS \('ESX'\) and a clear os\_version.
2.  Update the CI so the BR fires.

 Observe that in sys\_audit / sys\_audit\_delete a cmdb\_sam\_sw\_install row is inserted and is immediately deleted in the same transaction, and that no install record remains for the host. When repeating this, it happens on every subsequent update of the CI.

</td></tr><tr><td>

Work Order Core

 PRB2145199

</td><td>

The Work Order Task \(WOT\) substate and state remain in 'Work in Progress' after being closed as 'Closed/incomplete'

</td><td>

 

</td><td>

1.  Open the instance.
2.  Search for a WOT in 'Work In Progress'.
3.  Impersonate the assigned user.
4.  Select **Close/incomplete**.

 Observe that the WOT remains active, state and substate are still in work in progress.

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

Workplace Calendar Synchronization

 PRB2108242

</td><td>

A yearly recurring reservation created via REST API gets weekly dates and fails to sync to Outlook with 'Invalid recurrence type: absoluteYearly'

</td><td>

 

</td><td>

1.  Use an Outlook \(Microsoft Graph\) synced room whose module allows recurring reservations, with no active virtual meeting provider and 'Apply to shift' off.
2.  As a WSD user, call POST /​api/​sn\_​wsd\_​rsv/​v2/​recurring\_​reservation/​create\_​series with:

Observe that the API returns 200 and creates the series.

3.  Check the dates of the two occurrences.
4.  Open the Create sync event for the series in sn\_wsd\_rsvsync\_event.

 Expected behavior: Occurrences are one year apart and the yearly series is created in Outlook, the same as daily, weekly and monthly series.

 Actual behavior: A yearly recurring series created through the REST API gets weekly dates instead of yearly dates. On an Outlook-synced room, the series is not created in Outlook. The sync event fails with 'Invalid recurrence type: absoluteYearly' and the reservations stay in 'Awaiting confirmation'.

</td></tr><tr><td>

Workplace Central Event Planner

 PRB2088158

</td><td>

'Schedule' view time navigation arrows don't work for dates more than 2 months in the future

</td><td>

The 'Schedule' view should move forwards or backwards through the selected time intervals when the arrows are clicked \(30 or 60 minutes\). However, the arrows don't function as expected and the displayed time doesn't change. The view appears to become unresponsive to the time navigation controls. The issue is consistently reproducible when the selected date is more than two months in the future. The issue occurs in both '1 Hour' view and '30 Minute' view. The 'Week' view isn't affected and behaves as expected.

</td><td>

 

</td></tr><tr><td>

Workplace Core

 PRB2145307

</td><td>

A yearly recurring reservation created via REST API gets weekly dates and fails to sync to Outlook with 'Invalid recurrence type: absoluteYearly'

</td><td>

A yearly recurring series created through the REST API gets weekly dates instead of yearly dates, for example 10 Nov 2026 and then 17 Nov 2026. On an Outlook-synced room, the series is not created in Outlook. The sync event fails with 'Invalid recurrence type: absoluteYearly' and the reservations stay in 'Awaiting confirmation'.

</td><td>

1.  Use an Outlook \(Microsoft Graph\) synced room whose module allows recurring reservations, with no active virtual meeting provider and 'Apply to shift' off.
2.  As a WSD user, call the API.

Observe that the API returns 200 and creates the series.

3.  Check the dates of the two occurrences.
4.  Open the Create sync event for the series in sn\_wsd\_rsvsync\_event.

 Observe the Outlook calendar.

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

Workplace Reservation Management

 PRB2117428

</td><td>

Users are not warned when adding too many attendees

</td><td>

 

</td><td>

1.  Allow invitees '=true'.
2.  Allow attendees based 'search=true'.
3.  Create a reservation.
4.  Only add visitors.

Observe that there is no warning about the capacity.

5.  Create a reservation.
6.  Only add colleagues.

 Observe that there is no warning about the capacity.

</td></tr><tr><td>

Workplace Reservation Management

 PRB2123123

</td><td>

After adding invitees, the availability status of invitees is blank for different date/time formats

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Workspace List Menu

 PRB2098914

</td><td>

Presentational List scrolls automatically to the top when records are selected towards the button of the list

</td><td>

 

</td><td>

1.  Navigate to any workspace which uses Presentational List.
2.  Select the records towards the end of the list on the same page.

 Notice that once the record is selected, the list automatically scrolls to the top.

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Brazil Patch 2 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237605)
-   [Brazil Patch 2 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237605)
-   [Brazil Patch 2 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235225)
-   [Brazil Patch 2 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233407)
-   [Brazil Patch 2m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238570)
-   [Brazil Patch 2m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237607)
-   [Brazil Patch 2m](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/bp2m-release-notes.md)
-   [Brazil Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-2.md)
-   [Brazil Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-1.md)
-   [Brazil security and notable fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-security-notables.md)
-   [All other Brazil fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-all-other-fixes.md)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/available-versions.md)

