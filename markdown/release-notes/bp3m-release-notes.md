---
title: Brazil Patch 3m
description: The Brazil Patch 3m release contains important problem fixes and updates to compatible ServiceNow Store applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/bp3m-release-notes.html
release: brazil
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 195
breadcrumb: [Patches and hotfixes]
---

# Brazil Patch 3m

The Brazil Patch 3m release contains important problem fixes and updates to compatible ServiceNow Store applications.

-   **Brazil Patch 3m was released on December 22, 2026.**
    -   Build date: 12-18-2026\_1150
    -   Build tag: glide-brazil-08-25-2026\_\_patch3m-12-08-2026

## Monthly "m" releases

Monthly "m" releases are now available for your ServiceNow AI Platform® instances. These releases, which are identified by an "m" in the release name, contain everything from the base family patches, the latest version of all AI applications, and those apps' supporting non-AI application dependencies.

For a downloadable, sortable version of the fixed problems in the Brazil Patch 3 release, click [here](https://downloads.docs.servicenow.com/enus/brazil/rn/patches/PRBs-B03.00.xlsx).

## Overview

Brazil Patch 3m includes 250 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-bp3.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Brazil Patch 3m includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Brazil Patch 3m, refer to [KB3242980](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3242980).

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

Activity Stream

 PRB2143568

</td><td>

Inserting an image into a rich text activity stream composer in the Seismic experience causes the image to show up separately in an activity stream

</td><td>

 

</td><td>

 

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

Code Signing

 PRB2107923

</td><td>

sys\_restricted\_caller\_access records aren't code signed in continuous integration \(CI\) builds

</td><td>

Restricted caller access \(RCA\) records in an app aren't code signed during the build, so the app artifact contains no Key Management Framework \(KMF\) signature records for them. As a result, generated RCA records are created in the 'Requested' state, which blocks access to the cross-scope privileges they define.

</td><td>

 

</td></tr><tr><td>

Column Level Encryption

 PRB2074404

</td><td>

An expanded encrypted query condition can exceed query size limit for large 'IN' clauses or multiple crypto modules

</td><td>

When a field is queried using an 'IN' clause with many values, the encrypted query processing expands each value into conditions for multiple crypto modules. The resulting query condition becomes larger than the supported limit. The encrypted query processing should handle large 'IN' clauses and/or a large number of crypto modules without exceeding the query condition limit.

</td><td>

 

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

 PRB2121357

 [KB3239831](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239831)

</td><td>

Flow engine fails the flow with a unique-key violation on sys\_flow\_report\_value when a REST step inside nested loops returns a non-zero status that the flow is designed to tolerate

</td><td>

A REST step that returns 404 and is deliberately tolerated inside a For Each → Do-until loop makes the engine insert the same row into sys\_flow\_report\_value twice. The unique index rejects it, the failed reporting write is treated as a flow error, and the whole flow fails.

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

 PRB2054103

</td><td>

The 'Yes/No' variables always show as 'true' in the list Data Visualization

</td><td>

The 'Yes/No' variable types are always displaying as 'true' for list type Data Visualizations in both Platform Analytics and UI Builder. The expectation is that the values would display as 'yes' or 'no' depending on the value submitted for them in the request item.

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

PAXE Multi-Record Experience

 PRB2122277

</td><td>

**Reference** field pop-ups in workspaces fail to load with a GraphQL ListLayoutSchemaQuery error

</td><td>

Workspace reference field pop-ups fail to load when users select a reference field. The error occurs in the GraphQL layer during ListLayout initialization, specifically when attempting to create a ReferenceListLayout. The underlying cause is a NullPointerException where fColumns is null, preventing the contains\(\) check from executing.

</td><td>

1.  Navigate to a case record in a workspace.
2.  Select any reference field.

 Observe that the reference field pop-up fails to load and an error appears in the browser console.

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

RESTMessageV2 API

 PRB2063244

</td><td>

There's an error posting message to endpoint due to badly formatted directory string

</td><td>

The RESTMessageV2 script works successfully in Yokohama, but it fails after upgrading to Australia.

</td><td>

 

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

Server-side scripts

 PRB2137740

</td><td>

RunScriptJob.evaluate ScriptExpression source supplier captures 'this', so cached Rhino expressions retain AsyncBusinessRuleScriptJob and its document GlideRecord

</td><td>

RunScriptJob.evaluate ScriptExpression passes GlideScopedEvaluator. withSourceSupplier\(...\) a lambda that calls the instance method appendFunction CallIfNeeded, so the lambda captures 'this' \(the whole job\) as well as scriptName. The evaluator hands that supplier to Rhino as the LazySourceCodeProvider of the compiled function \(GlideScopedEvaluator .java:430, .withSourceCode Supplier\(f​Source​Code​Supplier\)​\)​.​ The CompiledScript is stored in the Compiler.fExpressions cache \(Compiler$2, a ConcurrentLFUCache\). While the cache entry lives, it keeps the lambda, the job, and everything the job references, including fDocument \(the GlideRecord the business rule ran against\).

</td><td>

1.  Trigger many async business rules that run through AsyncBusinessRuleScriptJob.
2.  Take a heap dump.
3.  Inspect com.glide.script.Compiler &gt; fExpressions \(Compiler$2\).

</td></tr><tr><td>

Service Catalog

 PRB2127903

</td><td>

g\_form.clearValue\(\) and setValue\(\) don't work as expected on **Date** fields when accessibility is enabled

</td><td>

When the user preference glide.ui.accessibility is set to true, the g\_form methods clearValue and setValue don't work as expected from Catalog Client Scripts. The **Date** and **Date/Time** fields are affected, but **Text** fields are working as expected.

</td><td>

1.  Create a catalog item with a date/time variable.
2.  Create a catalog client script which runs g\_form.clearValue or g\_form.setValue on the date/time variable.
3.  In User Preferences, turn on **Accessibility**.
4.  Navigate to the catalog item.
5.  Select **Try it**.
6.  Fill out the form.

 Expected behavior: The onChange client script clears the**Date/Time** field.

 Actual behavior: The clearValue function seems to have no effect on the form.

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

Service Portal

 PRB2138662

</td><td>

'Create UC for SP items with roles' script causes widget access issues after Brazil upgrade

</td><td>

Users with only the 'snc\_internal' role experience missing taxonomy in the custom People Zone portal. New user criteria records created by the 'Create UC for SP items with roles' script are causing access issues on widgets. This issue affects the Employee Center Navigation widget and impacts portal-only users without additional roles or groups.

</td><td>

1.  As an admin, log in to a pre‑upgrade instance.
2.  Ensure the user criteria for the Employee Center is imported.
3.  Create a user that is assigned only the snc\_internal role.
4.  Impersonate that user.
5.  Navigate to https:​/​/​&lt;instance-​name&gt;​.​service-​now.​com/​esc.​
6.  Verify that the horizontal navigation menu is displayed.
7.  Upgrade the instance to the Brazil release.
8.  Impersonate the same snc\_internal‑only user again.
9.  Access the Employee Service Portal.

 Observe that the horizontal navigation menu is not displayed. The menu should remain visible for all users.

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

 PRB2118492

</td><td>

A plan can't be processed when glide.​upgrade.​plan.​instance\_​type = builder

</td><td>

 

</td><td>

 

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

 PRB2096617

</td><td>

In the HR Agent Workspace, the Preview Icon, which open the parent case record from HR task record, opens the default workspace view with a reference to the task table instead of the actual child table

</td><td>

library-uxf: strict === null / !== null checks introduced by the lint sweep \(DEF0711252\) no longer catch undefined.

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

 PRB2101107

</td><td>

Embedded Enhanced Chat plugin isn't included in the base instance

</td><td>

The Embedded Enhanced Chat plugin \(com.embedded\_enhanced\_chat\) isn't included in the base instance, so it doesn't appear in the list of plugins.

</td><td>

Refer to the listed KB article for details.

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

 PRB2136845

</td><td>

Embedded enhanced chat doesn't pass language correctly

</td><td>

 

</td><td>

In an embedded implementation, pass the session language.

 Observe the English, which is not the specified language.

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

 PRB2099691

</td><td>

The report on vtb\_card table fails with the message, 'Access to this content denied based on report\_view ACLs,' despite the ACL passing

</td><td>

 

</td><td>

1.  Open an Australia instance.
2.  Try to access a VTB based report using a user with the read access to those tables.

 Notice that the report does not display despite the user passing the Deny Unless ACL.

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
</table>## Fixes included in Brazil Patch 3

These prior versions contain PRB fixes that are also included with Brazil Patch 2. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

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

## Store app versions included in Brazil Patch 3m

<table id="table_amc_zm2_qlc"><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

AI Agents for Employee Experience

</td><td>

2.3.5

</td><td>

Updated to support the latest versions of the dependent apps.

</td></tr><tr><td>

AI Agents for ITAM

</td><td>

5.2.1

</td><td>

To improve transparency and consistency, AI Agents for ITAM no longer uses generic, size-based model references \(such as 'small' or 'large'\). All model prompts and configurations now reference specific model versions.

</td></tr><tr><td>

AI Analytics

</td><td>

5.5.4

</td><td>

Fixed: Defects.

</td></tr><tr><td>

AI Experience Framework

</td><td>

1.4.5

</td><td>

Feature list:

 Security Access to system properties through a REST endpoint is now more tightly restricted.

 Extension pages now keep their host section layouts, and the page and experience APIs serve the correct source AIX project.

 Page metrics no longer record every page load as a customer update.

 Zboot errors in the DMT track are resolved.

</td></tr><tr><td>

AI Experience Framework Builder

</td><td>

1.5.8

</td><td>

-   EmployeeWorks: Pagination controls are missing in widget library \(PRB2128798\).
-   Messaging improvements in loading state and widget ready stage during Otto/Chat, Build Service processing.

</td></tr><tr><td>

AIS ZTSD Gemma

</td><td>

1.0.7

</td><td>

Fixed: Correct the Catalog Item index configuration so that descriptions and variables are indexed and searchable.

</td></tr><tr><td>

Analytics Generation

</td><td>

4.1.25

</td><td>

Fixed an issue where Create a data visualization skill in the ServiceNow Otto Panel \(Now Assist Panel\) showed an error message and prevented users to follow up even after it had displayed the results correctly.

</td></tr><tr><td>

Build Agent \(Trial\)

</td><td>

2.7.2

</td><td>

-   Build Agent now correctly creates metadata records for generative AI logs, ensuring all log entries have corresponding metadata for improved traceability and reporting.
-   Build Agent refreshes authentication tokens for long-running conversations and Autonomous Engineer sessions, preventing unexpected authorization failures during extended operations.

</td></tr><tr><td>

Content Understanding

</td><td>

7.3.2

</td><td>

Renamed the 'Now LLM Integration DocIntel Gen AI' subflow to 'DocIntel Gen AI ML Processing' and updated the description.

</td></tr><tr><td>

Conversational Studio

</td><td>

14.0.4

</td><td>

-   Inactive Assistants are now available for Auto Evaluation. Admins can include inactive Assistants when creating evaluations, select them from the Assistant dropdown, and view evaluation results for these Assistants.
-   AI Agent asset links now route to the new Lux AI Agent Studio. When admins click an AI Agent asset from the Asset Library or Assistant asset pages, the system opens the new Lux AI Agent Studio URL, with all links updated from the previous studio.
-   The Topic-to-AI Agent migration tool API is now exposed to Moveworks. Customers can trigger the Topic-to-AI Agent migration tool directly from the Moveworks translation layer using the provided API or endpoint.
-   Manual Testing panel simulates Premium Chat experience for NextWave. Admins can use the Manual Testing feature to simulate Premium Chat conversations and view analysis results across all Asset Types for Skill Discovery, with designed empty, loading, and error states.
-   Bulk testing support for Topic-to-AI Agent migration tool. The migration tool can now be bulk tested on customer-cloned development instances, with updated evaluation flows supporting Conversational Evals for both Topics and AI Agents. Mock Assistants are created and linked for evaluation runs, and these are excluded from the Assistant Library and Assistants tab.

</td></tr><tr><td>

Employee Center

</td><td>

44.4.4

</td><td>

This release includes accessibility improvements and performance fixes.

</td></tr><tr><td>

Employee experience taxonomy

</td><td>

28.3.1

</td><td>

Version update to provide support for the Brazil release.

</td></tr><tr><td>

Employee Slate \(built for Now Assist\)

</td><td>

1.6.4

</td><td>

The fixes include:

 -   Mobile UI improvements.
-   Non-admin users are unable to view the case status created by them via chat.

</td></tr><tr><td>

Generative AI Controller

</td><td>

15.3.0

</td><td>

New: Enable Claude Opus 5.5 in restricted usage mode.

</td></tr><tr><td>

Goal Framework for SPM

</td><td>

2.13.1

</td><td>

-   Align goals and targets to fiscal periods to match your organization's goal and OKR processes.
-   Select a fiscal or Gregorian calendar for goals using a global system property.
-   Check-in frequencies follow the selected fiscal or Gregorian calendar.

 Added sn\_align\_core, com.snc.financial\_planning\_pmo, and com.snc.sdlc.agile.2.0 as dependencies of Goal Framework for SPM, in addition to the existing sn\_gf dependency.

</td></tr><tr><td>

Hardware Asset Management - Advanced

</td><td>

1.1.1

</td><td>

To improve transparency and consistency, Hardware Asset Management \(Advanced\) no longer uses generic model references \(such as 'small' or 'large'\). All model prompts and configurations now reference specific model versions.

</td></tr><tr><td>

Hardware Asset Management - Prime

</td><td>

1.1.1

</td><td>

To improve transparency and consistency, Hardware Asset Management \(Prime\) no longer uses generic model references \(such as 'small' or 'large'\). All model prompts and configurations now reference specific model versions.

</td></tr><tr><td>

Human Resources: Service Portal

</td><td>

44.4.4

</td><td>

This release includes accessibility improvements and performance fixes.

</td></tr><tr><td>

IT Service Management AI agent collection

</td><td>

12.1.1

</td><td>

Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on the incident assist task context, with the previous configurations kept at a lower priority.

 -   The Create change request AI agent could not add a work note to the change request it created unless the L1 Service Desk AI Specialist was installed.
-   The Get Okta Account Status tool used by the Okta subject-matter-expert AI agent had no role on its access control.

</td></tr><tr><td>

ITSM - Advanced

</td><td>

2.4.4

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

ITSM Autonomous Workforce

</td><td>

1.3.3

</td><td>

AI Admins can clear the assignment groups on the base L1 AI Specialist profile, because assignment groups are no longer a required section of the profile.

 -   The Catalog Agent ran its catalog submission and engagement tools with every role of the session that invoked it, so a privileged user or a prompt injection could submit catalog requests at that privilege level. The agent now runs with only the AI Specialist worker and service desk agent roles.
-   The AI Specialist's solution review treated personal data copied from the incident description, such as the caller's signature or a colleague's name, as exposed personal data, and reassigned incidents it would otherwise have resolved.
-   The incident outcomes on the Overview tab of the AI Specialist Performance dashboard included a User Exited outcome. Incidents the AI Specialist handed off that way, including ones recorded before the upgrade, now show as reopened, with rejected solution as the reassignment reason.
-   The Reasons for reassignment, Reasons for reassignment over time, and Routing decision criteria over time charts on the AI Specialist Performance dashboard counted incidents by the date the AI Specialist's run record was created and included incidents not yet closed, so they reported more reassignments than the Reassigned slice of the All incident outcomes chart. The dashboard's Date filter now applies to the incident closed date.
-   Work notes the AI Specialist posted when it asked the requester for more information or reassigned an incident to a human agent read as proposed solutions, because every work note was written from the Solution Proposed template.
-   Resolution notes lost their list numbering, bullets, headings, and table rows when the AI Specialist removed HTML formatting from them.
-   Links in comments the AI Specialist posted could break when HTML code tags were turned off, because formatting was removed before citations and links were processed.
-   Email addresses the AI Specialist redacted from incident comments showed as blank, because the redaction marker was rendered as an unknown HTML tag. Email addresses are now partly masked, and other redacted personal data shows a visible \[REDACTED\] marker.
-   The customer interaction limit took effect after three requester interactions, instead of the default of 10, when the maximum customer interactions setting was empty or zero.
-   The L1 Service Desk AI Specialist did not appear in the AI specialists list in Agent Studio after a fresh install.
-   The AI Specialist did not search the external search sources configured for it, such as web crawler search configurations, when it searched for knowledge articles.
-   Catalog submission failed with a misleading error stating that security constraints prevented access to the catalog item when the AI Specialist passed a knowledge article attachment in place of a catalog item.

</td></tr><tr><td>

ITSM - Foundation

</td><td>

2.4.4

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

ITSM L1 AI Specialist

</td><td>

1.3.4

</td><td>

AI Admins can clear the assignment groups on the base L1 AI Specialist profile, because assignment groups are no longer a required section of the profile.

 -   The Catalog Agent ran its catalog submission and engagement tools with every role of the session that invoked it, so a privileged user or a prompt injection could submit catalog requests at that privilege level. The agent now runs with only the AI Specialist worker and service desk agent roles.
-   The AI Specialist's solution review treated personal data copied from the incident description, such as the caller's signature or a colleague's name, as exposed personal data, and reassigned incidents it would otherwise have resolved.
-   The incident outcomes on the Overview tab of the AI Specialist Performance dashboard included a User Exited outcome. Incidents the AI Specialist handed off that way, including ones recorded before the upgrade, now show as reopened, with rejected solution as the reassignment reason.
-   The Reasons for reassignment, Reasons for reassignment over time, and Routing decision criteria over time charts on the AI Specialist Performance dashboard counted incidents by the date the AI Specialist's run record was created and included incidents not yet closed, so they reported more reassignments than the Reassigned slice of the All incident outcomes chart. The dashboard's Date filter now applies to the incident closed date.
-   Work notes the AI Specialist posted when it asked the requester for more information or reassigned an incident to a human agent read as proposed solutions, because every work note was written from the Solution Proposed template.
-   Resolution notes lost their list numbering, bullets, headings, and table rows when the AI Specialist removed HTML formatting from them.
-   Links in comments the AI Specialist posted could break when HTML code tags were turned off, because formatting was removed before citations and links were processed.
-   Email addresses the AI Specialist redacted from incident comments showed as blank, because the redaction marker was rendered as an unknown HTML tag. Email addresses are now partly masked, and other redacted personal data shows a visible \[REDACTED\] marker.
-   The customer interaction limit took effect after three requester interactions, instead of the default of 10, when the maximum customer interactions setting was empty or zero.
-   The L1 Service Desk AI Specialist did not appear in the AI specialists list in Agent Studio after a fresh install.
-   The AI Specialist did not search the external search sources configured for it, such as web crawler search configurations, when it searched for knowledge articles.
-   Catalog submission failed with a misleading error stating that security constraints prevented access to the catalog item when the AI Specialist passed a knowledge article attachment in place of a catalog item.

</td></tr><tr><td>

ITSM - Prime

</td><td>

2.4.4

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

Knowledge Graph

</td><td>

8.4.3

</td><td>

Minor defect fixes.

</td></tr><tr><td>

Milestones

</td><td>

2.9.2

</td><td>

Added Deny Unless ACLs for the sn\_milestones\_milestone table, aligned with the Enterprise-Wide Deployment Security September 2026 release.

 Moved the dictionary entry that adds the Partition column to the Milestones table from the Enterprise-Wide Deployment application to the Milestones application.

</td></tr><tr><td>

Portfolio Planning integrations for Shared Infrastructure

</td><td>

3.12.5

</td><td>

Updated supporting components in Strategic Planning Workspace and Portfolio Planning Workspace for compatibility with recent fixes and improvements.

 Resolved an issue where the planning item table was created in the Shared Infra scope.

</td></tr><tr><td>

Privacy Management Advanced

</td><td>

23.2.1

</td><td>

Privacy Management is now a required dependency for Privacy Management Advanced.

</td></tr><tr><td>

Process Mining

</td><td>

30.7.7

</td><td>

Fixes:

 -   Process Mining projects with a null template\_type value didn't appear in Process Mining Workspace and Analyst Workbench, even though they existed in the database. All available projects now appear in both Process Mining Workspace and Analyst Workbench.
-   The variant filters were not applied when clicking the 'Preview' button in the Notes feature. This issue is now fixed.

</td></tr><tr><td>

Process Mining Workspace Components

</td><td>

30.5.5

</td><td>

Fixes:

 -   Process Mining projects with a null template\_type value didn't appear in Process Mining Workspace and Analyst Workbench, even though they existed in the database. All available projects now appear in both Process Mining Workspace and Analyst Workbench.
-   The variant filters were not applied when clicking the 'Preview' button in the Notes feature. This issue is now fixed.

</td></tr><tr><td>

Service Graph Experience

</td><td>

1.0.3

</td><td>

Issue with loading widgets for Stale CI remediation, De-duplication CI remediation, and Impact analysis fixed.

</td></tr><tr><td>

ServiceNow EmployeeWorks Web App Base

</td><td>

2.5.4

</td><td>

Fixes include:

 -   Approval filter issues.
-   Request counts.
-   Pagination in Tasks and requests.

 A11y fixes include:

 Right-to-left language and dark theme display fixes across Tasks and Requests, Org Chart, Browse, and Quick Links.

</td></tr><tr><td>

ServiceNow Otto for Employee Experience

</td><td>

4.4.4

</td><td>

-   Added support for Claude Sonnet 4.6 and Google Flash 3.5 models as the default for summarization skill.
-   Retired the older models of Claude and Google Flash.

</td></tr><tr><td>

ServiceNow Otto for Hardware Asset Management

</td><td>

5.2.1

</td><td>

To maintain platform reliability and performance, several legacy models that have reached end of support are being retired. Each retired model has been replaced with its current, fully supported successor.

 Retired models: Claude \(small\), GPT \(small\), and Gemini \(small\).

 Replacement models: Claude Haiku 4.5, GPT-5.4 mini, and Gemini 3.5 Flash.

</td></tr><tr><td>

ServiceNow Otto for IT Service Management \(ITSM\)

</td><td>

18.1.1

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

ServiceNow Otto for Platform

</td><td>

13.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Advanced

</td><td>

3.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Foundation

</td><td>

3.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Prime

</td><td>

3.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Setup

</td><td>

6.2.2

</td><td>

New: Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

ServiceNow Otto for Setup Core

</td><td>

5.2.2

</td><td>

New: Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent

</td><td>

25.0.5

</td><td>

-   New: Admins can now configure advanced voice assistant behaviors through a unified user interface. Admins can enable or disable user interruption management, utterance labeling, transfer deflection, conversation cache, threat detection, dynamic voice pacing, agent matching, and live transfer safeguards directly in the admin interface. Each feature includes editable prompts and settings for granular control.
-   Admins can now enhance the Language and Voice admin page with improved layout and controls. The updated page covers all relevant states, supports auto-populated welcome messages when a secondary language exists, and exposes a dropdown for adding secondary languages. The 'What is a welcome message?' section is now presented as an accordion.
-   Admins can now adjust bot pacing \(TTS response speed\) in advanced settings. The response speed slider allows selection from slower to faster, with values stored for each assistant.
-   Admins can now link to UI16 condition setup for Promoted Items from the Assistant edit flow. A direct link enables admins to add conditions for Promoted Items, automatically adjusting their order based on defined criteria.
-   Admins can now pull persona customization data for audit purposes. Instance analyzer exports assistant persona and default persona values for all customer instances in a structured format.
-   Admins can now enable voice mode in Chat UI across all assistant deployments. A new configuration option allows the voice mode button to be shown for all assistants.
-   Admins can now test DTMF input in the Testing UI. During active voice mode test calls, a keypad icon opens a popup with a standard 12-key layout. Keypad input is sent as tones and displayed in the test transcript, supporting both single and multi-language scenarios.
-   Admins can now add omni agents alongside voice agents in the add voice agents modal and landing page. The interface supports adding both agent types for expanded coverage.
-   Changed: Admins experience improved user interface for Language and Voice page configuration. The welcome message auto-populates in English when a secondary language is present, the opening message and language input selection sections are updated, and the '+Add language' button is replaced by a dropdown.
-   Testing UI transcript bubbles have updated styling. Bubble padding is reduced, bubble size is wider, colors match the latest requester experience, and timestamp size is decreased for improved readability.
-   Testing UI now alerts when no AI agents are linked and moves the 'Switch to voice mode' banner to a tooltip. The interface provides clearer feedback and guidance during testing.
-   Admin Test UI now sends authentication tokens via request headers. This change improves authentication reliability during testing.
-   Fixed: Positive feedback header for Virtual Agent now matches the preview shown in Assistant Designer.
-   Conversation history is now correctly flushed before applying sensitivity filters, ensuring accurate filtering and transcript management.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent Configurations

</td><td>

20.0.2

</td><td>

Fixed: Defect fixes.

</td></tr><tr><td>

Setup Hub

</td><td>

4.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

Setup Hub Common

</td><td>

6.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

Setup Hub Config

</td><td>

6.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

Setup Hub Content

</td><td>

6.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

SPM Enterprise-Wide Deployment

</td><td>

1.1.1

</td><td>

-   Map dashboards to partitions in Demand Management to provide tailored layouts and settings for each partition. Administrators and users can view and manage dashboard-partition associations within the application.
-   Added partition support for portfolio and project mappings in the Portfolio Project \(pm\_m2m\_portfolio\_project\) table.
-   Users now see only the partitions they have access to when selecting from the Partition drop-down list in Demand Workspace, ensuring accurate visibility based on permissions.

</td></tr><tr><td>

Zero Touch Service Desk

</td><td>

3.4.8

</td><td>

-   Search and citations: Catalog Item is now a search source in the ZTSD Search Profile.
-   Domain-approved external citations are supported.
-   Admins can now see assignment groups on the specialist profile.
-   The agent preview pane opens automatically from the AI Agent card.
-   Hovering over agent and node map cards shows the full agent description.
-   Routing: A routing-only work note is posted when a routing rule reassigns the case.
-   The worker-specific reassign template is used when routing to a human.
-   Routing criteria are copied to a cloned AI Worker.
-   Links open in a new tab.
-   Portal URLs are now correct in the work notes.
-   KB and search: KB references are visible in ZTSD resolution when the caller has access to the article.
-   Transitively obtained references are checked against the search profile's scope.
-   Follow-up attachments are processed before a reply is posted.
-   The DARE MMS Attachment Extraction flow runs as the user instead of the system.

 Security: published support email addresses are now exempt from resolution redaction.

</td></tr></tbody>
</table>|App name|Last updated|Version number|
|--------|------------|--------------|
|App name|Version|Last updated|
|@devsnc/behavior-form-intent-translator|29.0.9|2026-03-12|
|@devsnc/behavior-list-intent-translator|29.0.9|2026-03-12|
|@devsnc/behavior-ui-interaction|30.0.7|2026-09-10|
|@devsnc/behavior-uibtk-media|30.1.3|2026-11-05|
|@devsnc/behavior-uibtk-supporting-records|30.1.3|2026-11-05|
|@devsnc/library-uibtk-caching|30.1.3|2026-11-05|
|@devsnc/library-uibtk-commons|30.1.3|2026-11-05|
|@devsnc/library-uibtk-macroponent|30.1.3|2026-11-05|
|@devsnc/library-uibtk-screen|30.1.3|2026-11-05|
|@devsnc/library-uibtk-undo-redo|30.1.3|2026-11-05|
|@devsnc/library-uibtk-ux-value-resolver|30.1.3|2026-11-05|
|@devsnc/library-uibtk-uxvalue|30.1.3|2026-11-05|
|@devsnc/sn-customer-activity|30.5.2|2026-12-08|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|@devsnc/sn-devops-pipeline|21.0.5|2022-08-04|
|@devsnc/sn-feedback|2.0.0|2025-12-11|
|@devsnc/sn-help-setup|30.0.6|2026-09-10|
|@devsnc/sn-interaction-builder|30.0.6|2026-09-10|
|@devsnc/sn-list-selector|26.1.3|2026-03-12|
|@devsnc/sn-par-calendar-connected|30.1.2|2026-09-10|
|@devsnc/sn-ui-interaction-modals|30.0.7|2026-09-10|
|@devsnc/sn-uibtk-actionable-list-item|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-builder-in-builder|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-client-state-config-panel|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-conditional-renderer|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-content-tree-picker|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-create-page|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-data-navigator|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-diff-renderer|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-domain-picker|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-draggable-dialog|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-draggable-list|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-editor-header|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-element-context-menu|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-element-navigator|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-element-properties-configuration-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-events-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-experience-assistant|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-extension-point-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-features-catalog-modal|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-form-factor-controls|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-formula-builder|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-icon|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-instance-config-editor|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-is-hidden-property-input|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-json-navigator|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-loader|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-mcp-event-definitions-config-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-mcp-props-config-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-menu-elements|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-minimized-dialogs-dropdown|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-modal|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-param-row|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-placeholder|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-preset-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-props-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-replace-component|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-scope-picker|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-script-config-panel|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-shelf-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-site-map|30.1.1|2026-11-05|
|@devsnc/sn-uibtk-stage-preview|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-stage-scale-controls|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-style-pane|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-style-provider|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-style-select|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-tabs|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-test-values-editor|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-text-link|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-toolbox|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-transaction-alert|30.1.3|2026-11-05|
|@devsnc/sn-uibtk-viewport-config-panel|30.1.3|2026-11-05|
|@devsnc/sn-vtb|26.0.1|2026-07-09|
|@devsnc/uibtk-api|30.1.3|2026-11-05|
|@devsnc/uibtk-uxf-assets|30.1.3|2026-11-05|
|@now-par-components/macroponent-provider|30.1.2|2026-09-10|
|@now-par-components/sn-par-additional-group-by|30.1.2|2026-09-10|
|@now-par-components/sn-par-breakdown-relation|30.1.2|2026-09-10|
|@now-par-components/sn-par-breakdowns|30.1.2|2026-09-10|
|@now-par-components/sn-par-chart-size|30.1.2|2026-09-10|
|@now-par-components/sn-par-color-selector|30.1.2|2026-09-10|
|@now-par-components/sn-par-colors|30.1.2|2026-09-10|
|@now-par-components/sn-par-data-sources|30.1.2|2026-09-10|
|@now-par-components/sn-par-date-input|30.1.2|2026-09-10|
|@now-par-components/sn-par-dot-walk|30.1.2|2026-09-10|
|@now-par-components/sn-par-draggable-list|30.1.2|2026-09-10|
|@now-par-components/sn-par-duration-format|30.1.2|2026-09-10|
|@now-par-components/sn-par-filter-per-metric|30.1.2|2026-09-10|
|@now-par-components/sn-par-group-by|30.1.2|2026-09-10|
|@now-par-components/sn-par-highlight-field|30.1.2|2026-09-10|
|@now-par-components/sn-par-metricbase|30.1.2|2026-09-10|
|@now-par-components/sn-par-metrics|30.1.2|2026-09-10|
|@now-par-components/sn-par-number-format|30.1.2|2026-09-10|
|@now-par-components/sn-par-pillar|30.1.2|2026-09-10|
|@now-par-components/sn-par-popover|30.1.2|2026-09-10|
|@now-par-components/sn-par-ranges|30.1.2|2026-09-10|
|@now-par-components/sn-par-refresh-frequency|30.1.2|2026-09-10|
|@now-par-components/sn-par-scorecard-aggregates|30.1.2|2026-09-10|
|@now-par-components/sn-par-scorecard-metrics|30.1.2|2026-09-10|
|@now-par-components/sn-par-toggle|30.1.2|2026-09-10|
|@now-par-components/sn-par-trend-by|30.1.2|2026-09-10|
|@now-par-components/sn-par-visualization-controls-section|30.1.2|2026-09-10|
|@now-par-components/sn-par-visualization-header|30.1.2|2026-09-10|
|@now-par-components/sn-par-widget-header|30.1.2|2026-09-10|
|@servicenow/now-score|30.1.2|2026-09-10|
|@servicenow/now-vis-bar|30.1.2|2026-09-10|
|@servicenow/now-vis-boxplot|30.1.2|2026-09-10|
|@servicenow/now-vis-dial|30.1.2|2026-09-10|
|@servicenow/now-vis-gauge|30.1.2|2026-09-10|
|@servicenow/now-vis-navigator|30.1.2|2026-09-10|
|@servicenow/now-vis-pie|30.1.2|2026-09-10|
|@servicenow/now-vis-sparkline|30.1.2|2026-09-10|
|@servicenow/now-vis-timeseries|30.1.2|2026-09-10|
|@servicenow/sn-ai-engagement-experience|3.8.0|2026-11-05|
|@servicenow/sn-builder-core|30.1.12|2026-11-05|
|@servicenow/sn-component-builder|30.1.12|2026-11-05|
|@servicenow/sn-controller-builder|30.1.12|2026-11-05|
|@servicenow/sn-enhanced-content-editor|33.1.6|2026-10-08|
|@servicenow/sn-preset-builder|30.1.12|2026-11-05|
|360 degree relationship visualization|22.3.0|2026-06-16|
|ACC Admin Workspace|1.1.0|2026-06-16|
|Access Analysis AI Agents|1.0.4|2026-09-10|
|Access Analyzer|6.2.6|2026-11-25|
|Access Management Automation|2.1.0|2023-12-07|
|Access Management Flow Wizards|1.0.1|2021-09-16|
|Accounts Payable Invoice Processing|13.2.7|2026-09-10|
|Accounts Payable Operations integration with Document Intelligence|13.2.5|2026-09-10|
|Accounts Payable Operations Integration with SAP|3.0.0|2026-06-16|
|Accounts Payables Operations integration with Ariba|0.2.0|2025-12-11|
|Accounts Payables Operations Integration with Coupa|1.5.0|2026-06-16|
|Accounts Payables Operations integration with Oracle|2.1.1|2026-06-16|
|ACL Assessment for Reports|3.1.2|2025-01-30|
|Action Status Automation|2.2.1|2026-08-07|
|Activity Timer|2.0.3|2026-06-16|
|Activity Timer Reporting|26.2.7|2026-05-05|
|Admin Center|6.2.1|2026-08-07|
|Admin Experience for Hardware Asset Management|1.0.0|2026-09-10|
|Admin Experience Framework|5.3.0|2026-03-12|
|Admin Workspace for Service Providers \(SPs\)|1.1.4|2025-07-31|
|Administration for Security Exposure Management|30.7.1|2026-10-08|
|Adobe Experience Platform Spoke|2.2.0|2025-01-02|
|Adobe Sign Spoke|2.10.1|2026-08-07|
|Adoption Blueprint for Technology Excellence|1.5.0|2024-08-01|
|Advanced AI Search Management Tools|8.0.5|2026-08-07|
|Advanced Appointment Booking|30.1.6|2026-09-10|
|Advanced Approval Management|2.7.0|2026-10-08|
|Advanced Promotion Engine|4.2.7|2026-08-07|
|Advanced Recommended actions for ITSM|8.1.1|2026-08-07|
|Advanced Response Automation for Smart assessments|23.0.2|2026-09-10|
|Advanced Work Assignment for CSM|1.0.4|2026-03-12|
|Advanced Work Assignment for Legal Service Delivery|1.2.1|2026-07-09|
|Advanced Work Assignment for Source-to-Pay Operations|3.1.1|2025-12-11|
|Advanced Work Assignment for Supplier Lifecycle Operations|10.0.0|2026-09-10|
|Advanced Work Assignment for Supplier Lifecycle Operations|10.0.0|2026-09-10|
|AES Application Object Templates|30.1.2|2026-10-08|
|AES Application Object Wizard Components|30.1.2|2026-10-08|
|AES Catalog Builder|29.2.6|2026-08-07|
|AES Catalog Builder Wizard|29.2.6|2026-08-07|
|AES Decision Table Builder Templates|4.0.0|2023-02-02|
|AES Decision Table Builder Wizard|4.0.0|2023-02-02|
|AES Flow Templates|29.2.6|2026-08-07|
|AES Flow Wizards|29.2.6|2026-08-07|
|AES Mobile Templates|29.2.6|2026-08-07|
|AES Mobile Wizards|29.2.6|2026-08-07|
|AES Notification Builder Component|29.2.6|2026-08-07|
|AES Portal UI Template|29.2.6|2026-08-07|
|AES Role Builder|29.2.6|2026-08-07|
|AES Role Builder Component|29.2.6|2026-08-07|
|AES Table Builder Wizard|29.2.6|2026-08-07|
|AES UI Template Wizards|29.2.6|2026-08-07|
|AES Workspace UI Template|29.2.6|2026-08-07|
|Agency Support Model|4.0.1|2026-09-10|
|Agency Support Model|4.0.1|2026-09-10|
|Agent Client Collector for Investigation|9.4.2|2026-09-10|
|Agent Client Collector for Visibility Content|2.0.4|2026-09-10|
|Agent Client Collector Framework|7.0.4|2026-09-10|
|Agent Client Collector Log Analytics|3.10.3|2026-06-16|
|Agent Client Collector Monitoring|3.18.2|2026-07-09|
|Agent Client Collector Spoke|1.2.0|2026-06-16|
|Agent Forecast|5.7.2|2026-06-16|
|Agent Messaging Component|3.0.17|2026-03-12|
|Agent Workspace for HR Case Management|4.6.4|2026-09-10|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Agentic Contact Center for Banking|2.1.0|2026-09-10|
|Agentic Contact Center for Banking|2.1.0|2026-09-10|
|Agentic Contact Center for Insurance|2.1.0|2026-09-10|
|Agentic Contact Center for Insurance|2.1.0|2026-09-10|
|Agentic Usage Overview Dashboard|1.3.0|2026-10-08|
|Agile Development v2|1.1.0|2023-02-02|
|Agile Integrations Common|1.5.0|2026-06-16|
|Aha! Spoke|1.9.1|2026-08-07|
|AI Admin Center|6.2.5|2026-11-05|
|AI Admin Hub|11.1.3|2026-11-05|
|AI Agent Advisor|1.5.1|2026-11-05|
|AI Agent Topology Mapping|2.1.0|2026-06-16|
|AI agents and skills for Quote Management|3.0.1|2026-07-09|
|AI Agents for ACC|1.0.3|2026-04-09|
|AI Agents for AIOps|1.16.1|2026-11-05|
|AI Agents for Core Business Suite|3.3.2|2026-08-07|
|AI Agents for CSM - Complaint Case|1.5.2|2026-11-05|
|AI Agents for CSM - Major Issue Management|1.0.0|2026-11-05|
|AI Agents for Customer Success Management|2.7.22|2026-10-08|
|AI Agents for Discovery|3.2.2|2026-09-10|
|AI Agents for Domain Separation|1.0.5|2026-04-09|
|AI Agents for Employee Experience|2.3.5|2026-11-19|
|AI Agents for Enterprise|1.1.1|2026-11-05|
|AI Agents for Health and Safety|1.4.3|2026-10-08|
|AI Agents for Health Log Analytics|2.7.2|2026-10-08|
|AI Agents for HR Service Delivery|7.4.3|2026-10-08|
|AI Agents for ITAM|5.2.1|2026-11-19|
|AI Agents for Meetings|1.0.11|2026-10-08|
|AI Agents for Retail Service Management|2.0.0|2026-09-10|
|AI Agents for Service Exchange Provider|1.1.12|2026-08-13|
|AI agents for SLO|2.4.0|2026-11-05|
|AI agents for Synthetic Monitoring|1.4.4|2026-07-09|
|AI Agents for Talent|6.1.0|2026-10-08|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|AI Agents for Universal Request|1.1.3|2026-09-10|
|AI Agents for Workplace Service Delivery|3.3.12|2026-10-08|
|AI Agents Platform Usecase|1.0.5|2025-03-12|
|AI Analytics|5.5.4|2026-11-19|
|AI Asset Management|6.3.4|2026-11-05|
|AI Authoring for Catalog Builder|8.0.3|2026-09-10|
|AI Case Management|23.1.1|2026-10-08|
|AI Control Tower|7.1.9|2026-11-05|
|AI Control Tower - Evaluations|4.2.3|2026-11-05|
|AI Control Tower Core|9.1.2|2026-11-05|
|AI Control Tower for Enterprise AI Foundation|1.9.7|2026-11-05|
|AI Control Tower for ServiceNow Otto|7.1.2|2026-11-05|
|AI Dashboard Insights|1.3.4|2026-08-07|
|AI Data Explorer|5.2.11|2026-10-15|
|AI Data Kit|9.1.6|2026-11-05|
|AI Desktop Actions|7.0.0|2026-10-08|
|AI Desktop Actions Core|7.0.0|2026-10-08|
|AI Discovery|2.11.2|2026-11-05|
|AI Enhanced Recommended Actions|1.0.5|2026-08-07|
|AI Experience Framework|1.4.5|2026-11-19|
|AI Experience Framework Builder|1.5.8|2026-11-19|
|AI Experience Framework Components|1.6.0|2026-11-05|
|AI Experience Framework Components for Setup Hub|1.6.0|2026-11-05|
|AI Experience Framework Skills|1.4.4|2026-09-10|
|AI features for Deal Registration|1.0.3|2026-10-08|
|AI for document designer|23.1.2|2026-10-08|
|AI Help Framework|2.0.7|2026-11-05|
|AI Insight Engine|4.2.1|2026-11-05|
|AI Metric Engine|2.3.1|2026-11-05|
|AI Native Experience for AI Control Tower - ServicenowAI|4.0.6|2026-11-05|
|AI Platform skills|3.2.2|2026-09-10|
|AI Policy Framework|2.0.12|2026-11-05|
|AI Readiness Evaluation|1.5.2|2026-09-10|
|AI Risk and Asset Management for ServiceNow AI|1.7.1|2026-11-05|
|AI Risk and Compliance Content|22.3.0|2026-06-16|
|AI Risk and Compliance Integration with Control Tower|23.2.1|2026-11-05|
|AI Risk and Compliance Management|23.2.1|2026-11-05|
|AI sales activity association|1.2.1|2026-09-10|
|AI Search Admin Console|9.2.4|2026-09-04|
|AI Search for Customer Portals|1.2.2|2026-08-07|
|AI Search RAG|7.0.3|2026-09-10|
|AI Search Spoke|2.0.3|2023-09-20|
|AI Security and Privacy|6.3.3|2026-11-05|
|AI Security Common|1.0.0|2026-06-16|
|AI Security Exposure Management|2.1.2|2026-08-07|
|AI Service Graph Connector for Amazon|2.3.4|2026-11-05|
|AI Service Graph Connector for Anthropic|2.0.7|2026-08-07|
|AI Service Graph Connector for Databricks|1.0.8|2026-08-13|
|AI Service Graph Connector for Google|1.5.2|2026-11-05|
|AI Service Graph Connector for HuggingFace|1.1.1|2026-06-16|
|AI Service Graph Connector for IBM|1.1.0|2026-07-09|
|AI Service Graph Connector for LangGraph|1.1.1|2026-06-16|
|AI Service Graph Connector for Microsoft|3.3.1|2026-11-05|
|AI Service Graph Connector for Moveworks|2.0.1|2026-07-09|
|AI Service Graph Connector for n8n|1.0.2|2026-04-09|
|AI Service Graph Connector for OCI|1.1.0|2026-07-09|
|AI Service Graph Connector for OpenAI|1.0.0|2026-07-09|
|AI Service Graph Connector for Prisma AIRS|1.0.1|2026-06-16|
|AI Service Graph Connector for Salesforce|1.1.0|2026-06-16|
|AI Service Graph Connector for Snowflake|2.0.5|2026-07-09|
|AI SGC Discovery|2.2.0|2026-11-05|
|AI Skill Kit|10.2.1|2026-11-05|
|AI slot-filling for catalog items|1.4.5|2026-08-07|
|AI Specialists for HR Service Delivery|1.1.1|2026-11-05|
|AI Specialists for Security Incident Response|1.0.10|2026-09-10|
|AI Trace Collector|3.2.2|2026-11-05|
|AI Troubleshooting|4.1.7|2026-11-05|
|AI Websearch|4.1.2|2026-10-08|
|AICT UI Application|5.0.10|2026-11-05|
|AIOps AI Specialist|3.0.0|2026-11-05|
|AIOps Dashboards|26.5.2|2026-08-07|
|AIOps Experience|27.2.24|2026-09-10|
|AIS ZTSD Gemma|1.0.7|2026-11-19|
|Alert Assist|3.16.3|2026-11-05|
|Alert Rules Management|18.16.4|2026-09-10|
|Alumni Center|4.3.1|2026-08-07|
|Amazon Alexa Spoke|1.3.0|2026-06-16|
|Amazon Bedrock Spoke|1.6.0|2026-10-08|
|Amazon CloudWatch Spoke|1.0.2|2022-12-01|
|Amazon Connect Spoke|1.2.0|2025-03-12|
|Amazon DynamoDB Spoke|1.0.1|2022-09-01|
|Amazon EBS Spoke|1.0.2|2023-09-20|
|Amazon EC2 Spoke|1.4.1|2026-04-09|
|Amazon Elastic Container Service Spoke|1.0.2|2023-09-07|
|Amazon RDS Spoke|1.0.5|2025-06-05|
|Amazon Route 53 Spoke|1.0.2|2022-12-01|
|Amazon S3 Spoke|1.3.0|2026-08-07|
|Amazon SNS Spoke|1.1.0|2023-09-07|
|Amazon SQS Spoke|1.0.1|2025-01-02|
|Amazon VPC Spoke|1.0.3|2023-09-07|
|Analytics Generation|4.1.25|2026-11-19|
|Analytics Library Recommendations|1.0.1|2026-03-12|
|Analytics Pack for Contract Management Pro|1.2.1|2026-04-09|
|Analytics toolkit|9.1.2|2026-11-23|
|Anomaly Detection Rule|3.1.0|2026-08-07|
|Ansible Spoke|2.4.0|2026-08-07|
|API Insights|2.3.9|2026-08-07|
|API Notification Management|4.4.0|2026-08-07|
|API Service Graph Connector for Apigee Edge|1.0.1|2026-08-07|
|API Service Graph Connector for Apigee X|2.4.1|2026-06-16|
|API Service Graph Connector for AWS API Gateway|2.3.1|2026-06-16|
|API Service Graph Connector for Azure API Management|2.3.1|2026-06-16|
|API Service Graph Connector for Boomi Cloud API Management|1.0.1|2026-04-09|
|API Service Graph Connector for Kong Gateway|2.2.1|2026-06-16|
|API Service Graph Connector for Kong Konnect|1.2.0|2026-02-05|
|API Service Graph Connector for Mulesoft|1.0.3|2026-08-07|
|APO - Foundation|2.0.0|2026-09-10|
|APO - Foundation|2.0.0|2026-09-10|
|APO - Prime|2.0.0|2026-09-10|
|APO - Prime|2.0.0|2026-09-10|
|App AutoUpgrade Client|1.0.2|2026-09-03|
|App Best Practices Shared|29.2.0|2026-06-16|
|App Collaboration Component|29.2.6|2026-08-07|
|App Engine - Prime|30.2.4|2026-10-08|
|App Engine Management Center|29.2.1|2026-06-16|
|App Engine Notifications|30.1.2|2026-10-08|
|App Engine Studio|29.2.6|2026-08-07|
|App Generation|28.3.12|2026-07-09|
|App Life Cycle AI Agents|29.5.2|2026-08-07|
|App Studio Commons|30.1.1|2026-10-08|
|App Summary|29.4.0|2026-07-09|
|app-ai-metric-ui|2.3.1|2026-11-05|
|app-ent-data-map-components|1.0.0|2026-09-10|
|Applicant Center|8.0.2|2026-07-09|
|Application Insights|2.0.3|2021-11-18|
|Application Intake|29.2.6|2026-08-07|
|Application Portfolio Management integration with Policy and Compliance|1.0.3|2023-05-04|
|Application Portfolio Management integration with Risk Management|1.0.2|2023-05-04|
|Application Service Extensions|1.2.0|2026-03-12|
|Application spoke selector|2.1.5|2026-09-10|
|Appointment Booking|30.0.3|2026-09-10|
|Appointment calendar component|28.2.0|2026-06-16|
|Approvals Hub integration with SAP Concur|1.6.0|2026-07-09|
|Approvals Hub integration with Workday|2.1.0|2026-06-16|
|Approvals Hub integration with Workday|2.1.0|2026-06-16|
|Approvals Hub integration with Workday|2.1.0|2026-06-16|
|Approvals Hub integration with Workday|2.1.0|2026-06-16|
|Approvals Hub integration with Workday|2.1.0|2026-06-16|
|Approvals Hub integration with Workday|2.1.0|2026-06-16|
|ArcSight ESM Event Ingestion for Security Operations|10.5.1|2026-06-16|
|ArcSight Logger Integration for Security Operations|10.4.1|2024-11-07|
|Aria Systems Spoke|2.1.2|2023-04-06|
|Asana Spoke|1.0.3|2024-08-01|
|Asset Audit Response|2.0.6|2026-09-10|
|Asset Audit Response AI Advanced|1.0.0|2026-04-09|
|Asset Audits|1.0.0|2026-03-12|
|Asset Management - Procurement Integration|1.0.1|2024-11-07|
|Asset Management Common|16.0.0|2026-09-10|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management Integration for Sourcing and Procurement Operations|3.0.0|2026-08-07|
|Asset Security Posture Management|5.5.2|2026-06-16|
|Asset Shipments|1.0.0|2026-03-12|
|Assignment Workbench|1.1.2|2026-06-16|
|Assist Order Management AI Agent|2.1.7|2026-11-05|
|ATF Test Generator and Cloud Runner|3.2.1|2026-08-27|
|ATF troubleshooting agent|1.0.6|2026-03-12|
|Atlassian Administration Spoke|1.0.1|2025-01-30|
|Atlassian Jira Integration for Agile Development|2.4.0|2026-06-16|
|Atlassian Jira Integrations Common|2.5.0|2026-06-16|
|Attribute Pack|6.2.0|2026-07-09|
|Attribute propagation|9.4.3|2026-09-10|
|Attribute propagation|9.4.3|2026-09-10|
|Audio player component|27.3.1|2026-03-12|
|Authentication for conversational channels|1.1.2|2026-08-07|
|Automation Anywhere Spoke|1.3.0|2026-06-16|
|Automation Center|15.1.1|2026-08-07|
|Automation Discovery|2.4.2|2024-01-04|
|Autonomous Engineer|30.1.0|2026-10-08|
|Autonomous workforce for Strategic Portfolio Management|1.0.1|2026-10-08|
|AWH for AI Control Tower|4.0.4|2026-11-05|
|AWS Certificate Manager Spoke|1.0.1|2022-09-21|
|AWS CloudFormation Spoke|1.1.4|2024-03-20|
|AWS Elastic Beanstalk Spoke|1.0.3|2024-06-06|
|AWS Elastic Load Balancing Spoke|1.0.1|2022-09-01|
|AWS IAM Spoke|1.2.0|2026-06-16|
|AWS Integration for Security Exposure Management|1.1.0|2026-06-16|
|AWS Lambda Spoke|1.1.3|2023-09-07|
|AWS OpsWorks Spoke|1.0.2|2023-09-20|
|AWS Translate Spoke|1.0.3|2024-07-11|
|Azure Active Directory User Mapping|1.13.0|2026-07-09|
|Basic Scoring for Smart Assessments|23.0.3|2026-09-10|
|BCM mobile app|9.1.3|2025-12-11|
|Beans.ai Spoke|29.0.7|2026-03-12|
|BigFix Inventory Spoke|1.6.0|2026-06-16|
|Billing Account Core|2.3.4|2026-08-07|
|Blue Prism Spoke|1.0.2|2022-09-21|
|BMC Remedy Spoke|1.5.0|2026-06-16|
|Bot Interconnect|1.7.2|2026-06-16|
|Box Spoke|3.7.1|2026-06-26|
|Breadcrumb navigation demo|27.0.0|2025-06-05|
|Broadcom Rally Integration with DevOps|7.1.1|2026-09-10|
|Browser Extension for Employee Center|1.2.0|2026-06-16|
|Bubble trend|1.0.0|2025-05-01|
|Build Agent \(Trial\)|2.7.2|2026-11-19|
|Build Agent Glide Tools|1.0.10|2026-03-12|
|Build Agent Premium|1.7.0|2026-10-08|
|Business Continuity Management Advanced|2.1.2|2026-10-08|
|Business Continuity Management Foundation|2.1.3|2026-10-08|
|Business Continuity Management Prime|1.0.3|2026-10-08|
|Business domain|23.0.2|2026-09-10|
|Business Location|5.7.3|2026-09-10|
|Business Object Core|2.2.0|2026-06-16|
|Business Portal|2.5.0|2026-08-07|
|Buying Groups|1.0.9|2026-06-16|
|Buying Groups|1.0.9|2026-06-16|
|Calendar component|27.0.1|2026-06-16|
|Calendly Spoke|1.3.1|2026-03-12|
|Capacity Management|6.2.0|2026-07-09|
|Carbon Black Integration for Security Operations|10.3.7|2024-11-07|
|Card data security|2.0.0|2026-09-24|
|Card data security container|2.0.0|2026-09-24|
|Care Team Mobile|1.3.0|2026-07-09|
|Care Team Operations AI agent collection|2.2.0|2026-10-08|
|Care Team Operations for Biomed|2.6.0|2026-06-16|
|Care Team Operations for Biomed|2.6.0|2026-06-16|
|Care Team Operations for EVS|1.7.0|2026-07-09|
|Care Team Operations for Facilities|1.6.0|2026-06-16|
|Care Team Operations for Facilities|1.6.0|2026-06-16|
|Care Team Operations for Healthcare IT|2.6.0|2026-06-16|
|Care Team Operations for Healthcare IT|2.6.0|2026-06-16|
|Care Team Portal|2.6.0|2026-09-10|
|Care Team Work Management|1.7.1|2026-07-09|
|Career Assessment|3.3.0|2026-06-16|
|Career Conversations|3.11.2|2026-08-07|
|Carousel component|28.0.3|2026-06-16|
|Case Digests|2.2.0|2026-08-07|
|Case lines and workflows|4.6.2|2026-10-08|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|Case Playbook for Complaints|9.2.3|2026-09-10|
|Case Playbook for Onboarding|8.3.0|2026-06-16|
|Case Playbook for Product Support|6.0.1|2025-07-31|
|Catalog Conversational Coverage|6.2.1|2026-09-10|
|CBS For WSD Common|3.0.0|2026-04-09|
|CCG Content Pack|1.4.0|2026-06-16|
|CCO Dashboard|2.0.9|2026-07-09|
|CDM File Uploader|1.0.1|2023-11-02|
|CDO Dashboard|2.0.5|2025-12-11|
|Central Vulnerability Database|1.2.5|2026-09-10|
|Certificate Inventory and Management|4.5.0|2026-09-10|
|CFO Dashboard|2.0.1|2025-12-11|
|Change Management for Field Service|1.2.7|2026-08-07|
|Change Management for Service Operations Workspace|9.4.2|2026-09-10|
|Change Password Custom Component|1.3.0|2025-12-11|
|Channel Management|7.2.0|2026-07-09|
|Chat integration with Security Incident Management|1.2.12|2026-08-07|
|Chat Recommendation|1.10.0|2026-10-08|
|Chat Summarization for Virtual Agent|1.12.10|2026-11-05|
|Chat Zoom Connector|1.0.6|2023-01-12|
|Check Point Integration for Security Operations|10.4.11|2026-06-16|
|Checklist component|26.0.4|2026-07-09|
|CHRO Dashboard|2.0.4|2025-12-11|
|CIO Dashboard|2.1.1|2025-12-11|
|Cisco AI Defense Integration for AI Security Exposure Management|2.0.1|2026-06-16|
|Cisco Webex Meetings Spoke|2.3.3|2024-08-01|
|Cisco Webex Teams Spoke|2.3.6|2025-12-11|
|CISO Dashboard|2.0.5|2025-12-11|
|Claim Common|5.1.0|2026-08-07|
|Claims for reporting|22.5.0|2026-08-07|
|CLI Metadata|1.1.2|2021-04-15|
|Client Software Distribution 2.0|1.7.4|2026-08-07|
|Cloud Access Interface|1.1.3|2026-06-23|
|Cloud Action Library|1.5.0|2026-06-16|
|Cloud Configuration Governance|1.7.0|2026-06-16|
|Cloud Cost Management|11.0.0|2026-09-10|
|Cloud Cost Management Advanced|1.1.1|2026-11-05|
|Cloud Cost Management AWS|11.0.0|2026-09-10|
|Cloud Cost Management Azure|11.0.0|2026-09-10|
|Cloud Cost Management Core|11.0.0|2026-09-10|
|Cloud Cost Management GCP|11.0.0|2026-09-10|
|Cloud Cost Management Infra Stack|11.0.0|2026-09-10|
|Cloud Deployment Automation|1.0.3|2024-12-05|
|Cloud Discovery Workspace|1.7.1|2025-05-01|
|Cloud Flow Wizards|1.2.1|2022-08-24|
|Cloud Insights Billing|6.0.1|2024-04-04|
|Cloud Insights Billing|6.0.1|2024-04-04|
|Cloud Integrations AWS|11.0.0|2026-09-10|
|Cloud Integrations Azure|11.0.0|2026-09-10|
|Cloud Integrations Core|11.0.0|2026-09-10|
|Cloud Integrations GCP|11.0.0|2026-09-10|
|Cloud License Estimator|2.0.0|2025-07-31|
|Cloud Security for Cloud Workspace|1.0.3|2026-04-09|
|Cloud Services Catalog|1.6.0|2026-06-16|
|Cloud Services Catalog Terraform Connector|1.10.0|2026-06-16|
|Cloud Spend Dashboard|1.0.3|2022-06-02|
|Cloud Spend Reports AWS|11.0.0|2026-09-10|
|Cloud Spend Reports Azure|11.0.0|2026-09-10|
|Cloud Spend Reports Core|11.0.0|2026-09-10|
|Cloud Spend Reports GCP|11.0.0|2026-09-10|
|Cloud Storage|6.1.0|2026-03-12|
|Cloud Workspace|2.4.0|2026-06-16|
|Cloudify Spoke|2.1.1|2023-04-06|
|CMDB and CSDM Data Foundations Dashboards|4.5.0|2026-09-10|
|CMDB Application for APIs and CLI|1.0.1|2021-07-22|
|CMDB CI Class Models|1.94.3|2026-09-10|
|CMDB Coverage|1.1.0|2026-07-09|
|CMDB MCP Server|2.1.0|2026-11-05|
|CMDB Page Templates|3.2.6|2026-06-16|
|CMDB success advisor|3.2.0|2026-10-08|
|CMDB Workspace|9.7.0|2026-10-08|
|Coaching|9.9.3|2026-10-08|
|Coaching With Learning|5.4.2|2026-03-12|
|Coaching with Learning Migration Utility|1.0.1|2021-09-16|
|Collaboration applications - common|1.1.2|2026-08-07|
|Collaboration Request|29.2.6|2026-08-07|
|Collaboration Services|3.14.0|2026-07-09|
|Collaboration Services for Service Operations Workspace|9.4.3|2026-09-10|
|Collaboration UI Component for Major Security Incident Management Workspace|1.2.1|2024-11-07|
|Collaborative Work Management|11.0.1|2026-09-10|
|Collaborative Work Management - Advanced|2.2.2|2026-10-08|
|Common AI Framework|2.1.1|2026-10-08|
|Common Guidances|16.0.2|2026-09-10|
|Common Page Templates|29.0.3|2026-06-16|
|Common Plugin for SecOps SIEM Integrations|11.2.1|2026-06-16|
|Common Service Delivery|15.0.0|2026-09-10|
|Common UIB Wrapper Components|1.5.4|2026-09-10|
|Common Vendor Core|5.0.2|2026-09-10|
|Compatibility Management|6.7.0|2026-09-10|
|Compatibility Management|6.7.0|2026-09-10|
|Compatibility Management|6.7.0|2026-09-10|
|Compatibility Management|6.7.0|2026-09-10|
|Configurable Workspace for Order Management|16.1.0|2026-09-10|
|Configurable Workspace for Order Management|16.1.0|2026-09-10|
|Configuration Compliance|30.6.8|2026-08-07|
|Configuration Data Management|5.0.2|2024-03-20|
|Configuration Hub|1.0.11|2026-08-07|
|Configure, Price an Quote for Technology Provider - Advanced|1.0.2|2026-04-09|
|Configure, Price an Quote for Technology Provider - Foundation|1.0.2|2026-04-09|
|Configure, Price an Quote for Telecommunications - Advanced|1.0.2|2026-04-09|
|Configure, Price an Quote for Telecommunications - Foundation|1.0.1|2026-04-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Advanced|1.0.1|2026-04-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Foundation|1.0.2|2026-04-09|
|Confluence Cloud Spoke|2.1.1|2026-06-16|
|Confluent Kafka REST Proxy Spoke|1.0.0|2021-03-11|
|Connect Hub|2.3.2|2026-07-09|
|Consumer Portal|1.0.4|2026-07-09|
|Consumer Service Portal|23.14.0|2026-06-16|
|Contact card component|26.0.0|2025-12-11|
|Contact Center Integration Core|1.5.3|2026-08-07|
|Contact Tracing|1.30.2|2026-06-16|
|Content Analytics|31.1.0|2026-07-09|
|Content Analytics|31.1.0|2026-07-09|
|Content Analytics|31.1.0|2026-07-09|
|Content Analytics|31.1.0|2026-07-09|
|Content Analytics|31.1.0|2026-07-09|
|Content Analytics|31.1.0|2026-07-09|
|Content Engagement for Employee Center Pro|1.5.3|2026-09-10|
|Content Experiences|33.1.1|2026-09-10|
|Content Governance|31.4.0|2026-06-16|
|Content library portal|4.2.2|2026-09-10|
|Content Pack for CMDB|2.1.1|2026-08-07|
|Content Publishing|37.4.3|2026-09-10|
|Content Understanding|7.3.2|2026-11-19|
|Context Menu Component for Configuration Data Management UI|1.2.1|2023-05-04|
|Context Rule Management|10.8.1|2026-09-10|
|Contract Management for Sales CRM|1.2.6|2026-08-07|
|Contract Management Pro|1.7.11|2026-08-07|
|Contract Management Pro - Prime|1.0.23|2026-10-08|
|Contract Management Pro for Legal Service Delivery|3.8.3|2026-08-07|
|Contract Management Pro MCP Server|1.0.4|2026-09-10|
|Contract Workspace|1.9.3|2026-07-09|
|Contractor Service Center|1.0.10|2026-06-16|
|Contracts and Entitlement Workflows|14.5.1|2026-08-07|
|Contracts Core|3.4.3|2026-11-05|
|Contracts Core components|1.5.1|2026-03-12|
|Conversation Evaluator|3.2.2|2026-10-08|
|Conversation Improvement themes|1.0.8|2026-05-05|
|Conversation Insights|3.2.0|2026-10-08|
|Conversational Analytics|9.3.1|2026-09-10|
|Conversational Analytics|9.3.1|2026-09-10|
|Conversational Analytics|9.3.1|2026-09-10|
|Conversational Analytics|9.3.1|2026-09-10|
|Conversational Analytics|9.3.1|2026-09-10|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Appointment Booking|1.6.0|2026-08-07|
|Conversational Appointment Booking Components|2.0.10|2026-02-05|
|Conversational Catalog Requests|8.1.2|2026-10-08|
|Conversational Help|2.0.3|2026-03-12|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Conversational Integration with Apple Messages for Business|1.3.2|2026-08-07|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Conversational Integration with Google Business Messages|1.1.1|2024-02-01|
|Conversational Integration with Google Chat|3.0.3|2026-07-09|
|Conversational Integration with LINE|2.0.8|2026-03-12|
|Conversational Integration with Microsoft Teams|10.6.4|2026-10-08|
|Conversational Integration with Microsoft Teams|10.6.4|2026-10-08|
|Conversational Integration with Slack|6.1.6|2026-11-05|
|Conversational Integration with Whatsapp|1.1.1|2026-08-07|
|Conversational Integration with WhatsApp \(powered by Twilio\)|2.0.12|2026-03-12|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Conversational IVR with Amazon Connect|1.6.4|2026-03-12|
|Conversational SMS Integration with AWS End User Messaging|1.1.1|2026-07-09|
|Conversational SMS Integration with Twilio|4.3.0|2026-10-08|
|Conversational SMS Integration with Twilio|4.3.0|2026-10-08|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Conversational Studio|14.0.4|2026-11-19|
|Conversational subflows and actions|30.0.4|2026-08-07|
|Core Business Suite|3.3.2|2026-08-07|
|Core Business Suite Advanced|3.3.2|2026-08-07|
|Core Business Suite Advanced for Finance|3.3.2|2026-08-07|
|Core Business Suite Advanced for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Advanced for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Advanced for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Advanced for Legal|3.3.2|2026-08-07|
|Core Business Suite Advanced for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Advanced for Workplace Services|3.3.5|2026-11-05|
|Core Business Suite Analytics|3.3.1|2026-08-07|
|Core Business Suite for Finance|3.3.2|2026-08-07|
|Core Business Suite for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite for Human Resources|3.3.2|2026-08-07|
|Core Business Suite for Legal|3.3.2|2026-08-07|
|Core Business Suite For Source To Pay|3.3.2|2026-08-07|
|Core Business Suite For Workplace Service Delivery|3.3.3|2026-08-07|
|Core Business Suite For Workplace Service Delivery|3.3.3|2026-08-07|
|Core Business Suite Foundation|3.3.2|2026-08-07|
|Core Business Suite Foundation for Finance|3.3.2|2026-08-07|
|Core Business Suite Foundation for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Foundation for Health and Safety|3.3.2|2026-08-07|
|Core Business Suite Foundation for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Foundation for Legal|3.3.2|2026-08-07|
|Core Business Suite Foundation for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Foundation for Workplace Services|3.3.3|2026-08-07|
|Core Business Suite Foundation for Workplace Services|3.3.3|2026-08-07|
|Core Business Suite Prime|3.3.2|2026-08-07|
|Core Business Suite Prime for Finance|3.3.2|2026-08-07|
|Core Business Suite Prime for Health and Safety|3.3.3|2026-09-10|
|Core Business Suite Prime for Human Resources|3.3.2|2026-08-07|
|Core Business Suite Prime for Legal|3.3.2|2026-08-07|
|Core Business Suite Prime for Source to Pay|3.3.2|2026-08-07|
|Core Business Suite Prime for Workplace Services|3.3.5|2026-11-05|
|Cornerstone Spoke|1.6.0|2026-07-09|
|Coupa Spoke|4.16.2|2026-08-07|
|COVID-19 Global Health Data Set|1.20.5|2026-06-16|
|CPQ - Advanced|1.0.1|2026-04-09|
|CPQ - Foundation|1.0.1|2026-04-09|
|CPQ Config Agent A2A|1.1.7|2026-09-10|
|CPQ Configurator|1.4.5|2026-09-10|
|CPQ for Manufacturing Advanced|4.0.0|2026-10-08|
|CPQ for Manufacturing Advanced|4.0.0|2026-10-08|
|CPQ for Manufacturing Foundation|4.0.0|2026-10-08|
|CPQ for Manufacturing Foundation|4.0.0|2026-10-08|
|CPQ Integration|4.0.3|2026-09-10|
|CPQ Transaction|1.0.0|2026-07-09|
|CPQ Transaction|1.0.0|2026-07-09|
|CPRO Dashboard|2.0.5|2025-12-11|
|Craft Spoke|1.1.0|2026-06-16|
|Craft.co Integration for Supplier Lifecycle Operations|9.0.0|2026-09-10|
|Craft.co Integration for Supplier Lifecycle Operations|9.0.0|2026-09-10|
|Creator Studio|29.3.5|2026-08-07|
|Creator Studio Configurations|29.3.0|2026-08-07|
|Credentials Core|1.2.0|2026-06-16|
|Credly Spoke|1.1.0|2026-06-16|
|Critical Event Management|1.2.5|2026-07-09|
|CRM Account Hierarchy|30.0.7|2026-09-24|
|CRM API Core|7.4.1|2026-09-10|
|CRM Core|1.10.1|2026-09-10|
|CRM Data Classification|1.2.0|2026-08-07|
|CRM Flow Wizards|1.0.1|2023-04-06|
|CRM Outlook Add-in|1.2.1|2026-09-10|
|CRM Territory Extensions|3.0.0|2026-03-12|
|CRM Touchpoint|1.6.1|2026-09-10|
|CRM Workspace|26.4.11|2026-12-08|
|CRM Workspace Foundation|26.4.18|2026-12-08|
|CRM Workspace Integrations|26.4.4|2026-09-24|
|CRM Workspace Integrations|26.4.4|2026-09-24|
|CRM Workspace Lookup and Verify|26.4.3|2026-09-24|
|CRM Workspace Lookup and Verify|26.4.3|2026-09-24|
|CRO Dashboard|2.0.10|2025-12-11|
|CrowdStrike Falcon Host for Security Operations|10.4.6|2026-06-16|
|CrowdStrike Falcon Insight Integration for Security Operations|1.5.6|2026-07-09|
|CrowdStrike Falcon Sandbox Integration for Security Operations|11.0.11|2026-06-16|
|CrowdStrike Spoke|1.1.0|2025-01-30|
|Cryptographic Asset Compliance|1.1.1|2026-10-08|
|CSC Content Pack|1.8.0|2026-06-16|
|CSM - Advanced|2.2.3|2026-11-05|
|CSM - Foundation|2.2.3|2026-11-05|
|CSM - Prime|2.2.3|2026-11-05|
|CSM Contributor User|2.5.3|2026-09-10|
|CSM Investigative Case Management|2.6.0|2026-08-07|
|CSM Manager Dashboard|1.0.1|2026-04-09|
|CSM MCP Server|1.4.6|2026-10-08|
|CTO Voice AI Agents|2.2.0|2026-10-08|
|Custom App Record Summarization|30.2.3|2026-10-08|
|Customer 360 Data Configuration|3.0.1|2026-08-07|
|Customer Central|30.5.3|2026-12-08|
|Customer Contracts and Entitlements|15.0.1|2026-09-10|
|Customer Data Models for B2B2C|2.2.0|2026-03-12|
|Customer Discovery Hub|1.2.11|2026-08-07|
|Customer Discovery Hub|1.2.11|2026-08-07|
|Customer Dispute Management|3.0.3|2026-08-07|
|Customer Engagement Sequences|2.2.0|2026-06-16|
|Customer Install Base Characteristics|2.5.4|2026-09-10|
|Customer Install Base Management|4.10.3|2026-09-10|
|Customer Life Cycle Management Self Service|2.1.1|2025-12-11|
|Customer Life Cycle Management Workflows|5.4.92|2026-08-07|
|Customer Project Management|2.2.0|2026-07-09|
|Customer Proxy Contacts|2.1.0|2026-08-07|
|Customer Request for Quote|1.5.1|2026-08-07|
|Customer Request for Quote|1.5.1|2026-08-07|
|Customer Request for Quote Data Model|1.7.1|2026-08-07|
|Customer Request for Quote Data Model|1.7.1|2026-08-07|
|Customer Service Case Action Status|2.1.1|2026-08-07|
|Customer Service Case Types|4.5.3|2026-09-10|
|Customer Service Document Template|2.2.0|2026-08-07|
|Customer Service Document Template|2.2.0|2026-08-07|
|Customer Service integration with Social Media Store|1.1.1|2026-08-07|
|Customer Service Management AI agent collection|9.0.2|2026-11-05|
|Customer Service NLU Model for Virtual Agent Conversations|1.0.5|2026-03-12|
|Customer Service Portal|25.3.3|2026-06-16|
|Customer Service Portal Base|1.3.3|2026-08-07|
|Customer Service Problem Management|8.0.2|2026-08-07|
|Customer Service RMA AI Agents|1.1.4|2026-09-10|
|Customer Service Virtual Agent Conversations|1.0.5|2026-04-09|
|Customer Service with Request Management|2.2.1|2026-09-10|
|Customer Service with Service Management|2.0.3|2026-07-09|
|Customer Service with Service Portfolio Management \(SPM\)|2.0.1|2025-01-30|
|Customer Success Advanced|3.2.12|2026-12-08|
|Customer Success Management|6.6.14|2026-12-08|
|Cyber Physical Systems Control Tower Advanced|1.0.2|2026-09-10|
|Cyber Physical Systems Control Tower Foundation|1.0.2|2026-09-10|
|Cyber Physical Systems Control Tower Prime|1.0.2|2026-09-10|
|Cyber Physical Systems Operations Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Prime|1.0.5|2026-09-10|
|Cyber Physical Systems Security Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Security Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Security Prime|1.0.7|2026-09-10|
|Cybersecurity Executive Dashboard|30.1.1|2026-03-12|
|Dashboard and visualization export|1.4.1|2026-09-10|
|Data Center Network Asset Management|6.2.2|2026-07-09|
|Data Collection for Oracle Global Licensing and Advisory Services|1.12.0|2026-06-16|
|Data Context Engine|3.3.6|2026-08-07|
|Data Context Engine|3.3.6|2026-08-07|
|Data Discovery|9.1.1|2026-12-22|
|Data Foundation Model|1.13.2|2026-09-10|
|Data Grid UI Component|26.0.15|2026-11-05|
|Data Loss Prevention Incident Response|2.4.0|2026-07-09|
|Data Mapper|2.1.0|2026-08-07|
|Data Model for Order Management|17.1.0|2026-09-10|
|Data Model for SBOM|4.2.7|2026-07-02|
|Data Model Navigator|1.1.3|2026-09-10|
|Data Privacy|9.1.2|2026-12-22|
|Data Product|1.2.4|2026-09-24|
|Data registry|23.0.1|2026-09-10|
|Data Relationships Framework|12.0.2|2026-09-10|
|Data visualizations|30.1.2|2026-09-10|
|Databricks Spoke|1.0.1|2026-03-12|
|DCNAM - Advanced|2.3.0|2026-09-10|
|DCNAM - Advanced|2.3.0|2026-09-10|
|DCNAM - Advanced|2.3.0|2026-09-10|
|Deal Registration|5.0.1|2026-08-07|
|Decision Builder|30.0.7|2026-09-10|
|Decision Table Builder|30.0.5|2026-09-10|
|Deployment Pipeline|30.1.2|2026-10-08|
|DevOps Change Health Scan Content Pack|6.3.0|2026-03-12|
|DevOps Change Velocity|7.1.1|2026-09-10|
|DevOps Config|5.2.0|2024-11-07|
|DevOps Config Exporter Content Pack|2.3.0|2023-08-03|
|DevOps Config Policy Content Pack|1.6.0|2023-11-02|
|DevOps Data Model|7.1.1|2026-09-10|
|DevOps Feature Flag Integrations|7.1.1|2026-09-10|
|DevOps Flow Wizards|1.1.1|2022-09-21|
|DevOps Insights|7.1.1|2026-09-10|
|DevOps Integration with Argo CD|7.1.1|2026-09-10|
|DevOps Integrations|7.1.1|2026-09-10|
|DevOps Vulnerability Integrations|7.1.1|2026-09-10|
|DevOps Workspace|7.1.1|2026-09-10|
|DEX Application and Device Health|5.2.3|2026-09-10|
|DEX Content Playbook|5.2.2|2026-09-10|
|DEX Desktop Assistant|5.1.1|2026-08-07|
|DEX Desktop Assistant|5.1.1|2026-08-07|
|DEX Desktop Assistant|5.1.1|2026-08-07|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX for Zoom|5.0.0|2026-07-09|
|DEX for Zoom|5.0.0|2026-07-09|
|DEX for Zoom|5.0.0|2026-07-09|
|DEX for Zoom|5.0.0|2026-07-09|
|DEX for Zoom|5.0.0|2026-07-09|
|DEX Self Service|5.1.1|2026-08-07|
|DEX Self Service|5.1.1|2026-08-07|
|Diagram Builder|30.1.0|2026-08-07|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Digital Experience Score|5.1.1|2026-08-07|
|Digital Experience Score|5.1.1|2026-08-07|
|Digital Experience Score|5.1.1|2026-08-07|
|Digital Integration Management|1.6.4|2026-08-07|
|Digital Operational Resilience Management|22.5.0|2026-08-07|
|Digital Portfolio Management|7.6.2|2026-07-09|
|Digital Product Release|2.5.0|2026-06-16|
|Digital Product Release Data Model|2.6.1|2026-09-10|
|Digital Product Release Policy Content Pack|2.2.0|2025-07-31|
|Digital Product Release Workspace|2.5.0|2026-06-16|
|Digital Resilience Incident Reporting|22.5.3|2026-08-07|
|Digital Resilience Third-party Information Register|22.3.1|2026-06-16|
|Digital Signature API|26.0.0|2024-08-01|
|Digital Signature API|26.0.0|2024-08-01|
|Digital Signature API|26.0.0|2024-08-01|
|Digital Signature API|26.0.0|2024-08-01|
|Digital Signature API|26.0.0|2024-08-01|
|Digital Signature API|26.0.0|2024-08-01|
|Digital signature component|27.3.1|2026-06-16|
|Discovery Admin Workspace|1.19.0|2026-08-07|
|Discovery and Service Mapping Patterns|1.35.2|2026-11-24|
|Dispute Content Pack for US Regulations|2.0.2|2026-09-24|
|Dispute Rules Content Pack for Mastercard|5.0.3|2026-09-24|
|Dispute Rules Content Pack for Nacha|2.0.2|2026-09-24|
|Dispute Rules Content Pack for Visa|7.0.2|2026-09-24|
|DLP Incident Response integration with ICAP|1.1.3|2026-06-16|
|DLP Incident Response integration with Microsoft|1.5.3|2026-07-09|
|DLP Incident Response integration with Netskope|1.2.2|2026-06-16|
|DLP Incident Response integration with Proofpoint|1.1.1|2026-06-16|
|DLP Incident Response integration with Symantec|1.3.2|2026-06-16|
|DocIntel Vision AI Agent|2.0.1|2026-06-16|
|Docker Spoke|2.4.3|2026-09-10|
|Document Approval App Template|29.2.6|2026-08-07|
|Document display component|27.5.2|2026-03-12|
|Document Flow Wizards|2.0.2|2022-09-21|
|Document Intelligence|8.0.9|2026-08-07|
|Document Intelligence Admin|4.1.0|2025-12-11|
|Document Intelligence for Accounts Payable Operations Content Pack|3.1.1|2026-06-16|
|Document Intelligence for Contract Management Content Pack|1.5.0|2026-07-09|
|Document Processor|2.2.1|2026-10-08|
|Document Processor|2.2.1|2026-10-08|
|Document Service Framework for Google Drive|3.2.0|2026-05-05|
|Document Service Framework for OneDrive|3.2.0|2026-05-05|
|Document Template Integration with AdobeSign|2.0.0|2026-06-16|
|Document Template integration with Digital Signatures using Smart Cards|2.0.1|2026-06-16|
|Document Template integration with DocuSign|1.7.1|2026-03-12|
|Document Templates|29.0.1|2026-07-09|
|DocuSign Activities for PAD|1.1.3|2023-01-12|
|Docusign eSignature Spoke|4.4.3|2026-07-09|
|Dropbox Business Spoke|1.1.0|2026-06-16|
|Dun and Bradstreet DirectPlus Spoke|1.1.0|2026-06-16|
|Dynamic Guidance|28.6.2|2026-10-08|
|Dynamic Related Records for Configurable Workspace|25.7.0|2026-06-16|
|Dynamic Scheduling Host|30.0.9|2026-09-10|
|EA MCP Server|2.0.2|2026-10-08|
|EAM Demo Data|1.2.1|2026-05-05|
|EAM for Stave Fleet Asset Management|1.0.0|2026-07-09|
|Early Warning for Security Exposure Management|1.1.4|2026-08-07|
|Elasticsearch Integration for Security Operations|10.3.4|2024-11-07|
|Email Interaction Core|1.2.0|2026-07-09|
|Email Interaction for CSM|2.1.0|2026-07-09|
|Emergency Alert App Template|29.2.6|2026-08-07|
|Emergency Exposure Management|1.27.2|2026-06-16|
|Emergency Outreach|1.34.2|2026-06-16|
|Emergency Response Operations|1.2.4|2026-06-16|
|Emergency Self Report|1.21.2|2026-06-16|
|Employee Center|44.4.4|2026-11-19|
|Employee Center for Microsoft Viva Connections|2.0.8|2025-07-31|
|Employee Center integration with Zoom|2.0.16|2025-12-11|
|Employee Center Pro|42.1.6|2026-09-10|
|Employee Center Pro Kiosk|2.3.4|2025-12-11|
|Employee Experience Foundation|30.0.4|2026-11-05|
|Employee experience taxonomy|28.3.1|2026-11-19|
|Employee Experience VA Components|1.0.0|2023-08-03|
|Employee Experience VA topics and topic blocks|1.1.2|2023-05-04|
|Employee Goals|1.5.1|2026-09-10|
|Employee Health Screening|1.28.2|2026-06-16|
|Employee Profile|14.3.3|2026-11-05|
|Employee Readiness Core|1.43.0|2026-06-16|
|Employee Slate \(built for Moveworks\)|1.3.3|2026-08-07|
|Employee Slate \(built for Now Assist\)|1.6.4|2026-11-19|
|Employee Slate Advanced|2.2.5|2026-08-07|
|Employee Travel Safety|1.22.1|2026-06-16|
|EMR Help|5.5.0|2026-06-16|
|EMR Help|5.5.0|2026-06-16|
|EMR Help|5.5.0|2026-06-16|
|EMR Provider Directory Sync|1.1.0|2026-07-09|
|Engagement dashboard for AI Control Tower|3.0.11|2025-12-12|
|Engagement Messenger|5.16.0|2026-08-07|
|Enhanced Features for IRM Enterprise|23.1.0|2026-10-08|
|Enhanced Features for IRM Professional|23.1.0|2026-10-08|
|Enterprise AI Productivity Value|3.0.11|2025-12-12|
|Enterprise Architecture - Advanced|1.0.1|2026-06-16|
|Enterprise Architecture - Prime|1.0.1|2026-06-16|
|Enterprise Architecture Cloud Assessment|1.0.1|2025-01-30|
|Enterprise Architecture for AICT|1.0.1|2026-10-08|
|Enterprise Architecture Workspace|10.1.3|2026-10-08|
|Enterprise Asset Management Advanced|2.0.0|2026-09-10|
|Enterprise Asset Management for DCNAM|2.0.0|2026-09-10|
|Enterprise Asset Management for DCNAM Advanced|2.0.0|2026-09-10|
|Enterprise Asset Management for Facilities|1.0.0|2024-08-01|
|Enterprise Asset Management for Healthcare|2.0.0|2026-09-10|
|Enterprise Asset Management for Healthcare Advanced|2.0.1|2026-09-10|
|Enterprise Asset Management for Providers|1.0.1|2026-03-12|
|Enterprise Data Transform|1.0.3|2026-11-05|
|Enterprise Modeling and Visualization|6.2.8|2026-08-07|
|Enterprise Modeling Common|3.8.1|2026-07-09|
|Enterprise Portfolio|1.4.0|2026-07-09|
|Enterprise Service Management Integrations Framework|3.10.0|2026-07-09|
|Entitlements Verification|6.2.1|2026-09-10|
|Equifax Spoke|2.0.5|2026-09-10|
|ERP Content Pack for Enterprise Data Foundation|4.0.1|2026-05-05|
|ERP Content Pack for Hire to Retire|1.0.1|2026-05-05|
|ERP Content Pack for Quote to Cash|3.1.0|2026-05-05|
|ERP Content Pack for Source to Settle|2.1.0|2026-05-05|
|ERP Customization Mining|7.0.5|2025-05-01|
|ERP Integration Framework|21.0.1|2026-09-10|
|ERP Rapid Deployment Packs|33.0.0|2026-08-07|
|Ethoca Spoke|4.0.3|2026-09-10|
|Event Inquiry|2.0.3|2026-09-24|
|Event Management Connectors|2.21.4|2026-09-10|
|Event Management Core|23.18.4|2026-09-10|
|Event Registration App Template|29.2.6|2026-08-07|
|Exception Management for Unified Security Exposure Management|30.8.1|2026-10-08|
|Expanded Model and Asset Classes|2.17.1|2026-09-10|
|Expense Pre-Approval Template|29.2.6|2026-08-07|
|Experimentation Framework Core|1.1.20|2026-10-08|
|Export entities|3.6.0|2026-10-08|
|Export entities|3.6.0|2026-10-08|
|Export to PowerPoint|2.4.0|2026-06-16|
|Export to PowerPoint for Enterprise Architecture|1.1.0|2026-06-16|
|Export to PowerPoint for Strategic Portfolio Management|1.5.0|2026-06-16|
|External Agent Management Util Pack|1.2.0|2025-07-31|
|External Content Connectors|9.0.6|2026-09-10|
|External content connectors - ServiceNow Otto agent|1.2.0|2026-08-07|
|External Content Connectors Admin|9.0.6|2026-09-10|
|External Content Connectors Adobe Acrobat Sign|9.0.6|2026-09-10|
|External Content Connectors Adobe AEM|9.0.6|2026-09-10|
|External Content Connectors Aha Roadmaps|9.0.6|2026-09-10|
|External Content Connectors Amazon S3|9.0.6|2026-09-10|
|External Content Connectors Application Suite|9.0.6|2026-09-10|
|External Content Connectors Asana|9.0.6|2026-09-10|
|External Content Connectors Box|9.0.6|2026-09-10|
|External Content Connectors Confluence Cloud|9.0.6|2026-09-10|
|External Content Connectors Cornerstone|9.0.6|2026-09-10|
|External Content Connectors Custom Connector|8.2.3|2026-08-07|
|External Content Connectors Docusign|9.0.6|2026-09-10|
|External Content Connectors Dropbox|9.0.6|2026-09-10|
|External Content Connectors FluidTopics|9.0.6|2026-09-10|
|External Content Connectors GitHub Enterprise Cloud|9.0.6|2026-09-10|
|External Content Connectors Gitlab|9.0.6|2026-09-10|
|External Content Connectors Google Drive|9.0.6|2026-09-10|
|External Content Connectors Hubspot|9.0.6|2026-09-10|
|External Content Connectors Jira Cloud|9.0.6|2026-09-10|
|External Content Connectors Lucid|9.0.6|2026-09-10|
|External Content Connectors ManageEngine|8.2.3|2026-08-07|
|External Content Connectors Microsoft OneDrive|9.0.6|2026-09-10|
|External Content Connectors Microsoft Teams|9.0.6|2026-09-10|
|External Content Connectors Miro|9.0.6|2026-09-10|
|External Content Connectors Monday.com|9.0.6|2026-09-10|
|External Content Connectors Notion|9.0.6|2026-09-10|
|External Content Connectors SAP Document Management System|9.0.6|2026-09-10|
|External Content Connectors SAP SuccessFactors|9.0.6|2026-09-10|
|External Content Connectors ServiceNow Instance|9.0.6|2026-09-10|
|External Content Connectors Sharepoint Online|9.0.6|2026-09-10|
|External Content Connectors Slack|9.0.6|2026-09-10|
|External Content Connectors Smartsheet|9.0.6|2026-09-10|
|External Content Connectors SN Docs|9.0.6|2026-09-10|
|External Content Connectors Trello|9.0.6|2026-09-10|
|External Content Connectors Viva Engage|9.0.6|2026-09-10|
|External Content Connectors Web Crawler|8.2.3|2026-08-07|
|External Content Connectors Wordpress|9.0.6|2026-09-10|
|External Content Connectors Workday|9.0.6|2026-09-10|
|External Content Connectors Workvivo|9.0.6|2026-09-10|
|External Content Connectors Zendesk|9.0.6|2026-09-10|
|External Content Connectors Zoom|9.0.6|2026-09-10|
|External Credential Storage and Management Application|1.3.1|2025-12-11|
|External Legal Service Center|1.2.0|2025-12-11|
|External Trigger Builder|1.1.0|2026-03-12|
|F5 BIG-IP Spoke|1.3.0|2025-09-10|
|Fallout management|8.0.0|2026-09-10|
|Fallout management|8.0.0|2026-09-10|
|Fallout management|8.0.0|2026-09-10|
|Field Service - Questionnaire|1.0.5|2026-09-10|
|Field Service Advanced Capacity and Reservations Management|30.2.5|2026-06-16|
|Field Service Capacity and Reservations Management|30.1.6|2026-06-16|
|Field Service Contractor for mobile|4.9.3|2026-09-10|
|Field Service Contractor Management|30.1.4|2026-09-10|
|Field Service Crew Operations|30.3.5|2026-09-10|
|Field Service Demo Work Configuration for Break fix|31.0.1|2026-09-10|
|Field Service for Audit|1.1.3|2026-09-10|
|Field Service Management Access Hours Management|30.0.5|2026-09-24|
|Field Service Management AI agent collection|4.2.1|2026-11-05|
|Field Service Management for Telecommunications|4.1.0|2026-06-16|
|Field Service Management for Telecommunications|4.1.0|2026-06-16|
|Field Service Management Scheduling Automations|30.0.1|2026-09-10|
|Field Service Management Virtual Conferencing Integration|30.1.11|2026-09-24|
|Field Service Manager Mobile|1.1.0|2026-04-09|
|Field Service Manager Workforce|1.1.0|2026-04-09|
|Field Service Marketplace|30.1.4|2026-09-10|
|Field Service Mobile|29.2.3|2026-08-07|
|Field Service Mobile Sidebar|3.0.4|2026-09-10|
|Field Service Multi-Day Task Scheduling|30.0.5|2026-09-24|
|Field Service NLU Model for Virtual Agent Conversations|1.3.0|2025-07-31|
|Field Service Quality Management|29.1.1|2026-03-12|
|Field Service Resource Scheduling|30.1.5|2026-09-10|
|Field Service Task Bundling|30.0.9|2026-09-10|
|Field Service Task Dependency|30.1.3|2026-09-10|
|Field Service Territory Planning|30.3.1|2026-08-07|
|Field Service Virtual Agent Conversations|1.7.0|2025-07-31|
|Field Service with Service Locations support|30.3.2|2026-08-07|
|Field Service Work Configurations|31.0.2|2026-09-10|
|File Explorer Component for Security Operations|1.2.13|2025-08-22|
|File Explorer for Security Incident Response|1.3.2|2026-08-07|
|Finance and Procurement - Foundation|2.0.0|2026-09-10|
|Finance and Procurement - Foundation|2.0.0|2026-09-10|
|Finance and Procurement - Prime|2.0.0|2026-09-10|
|Finance and Procurement - Prime|2.0.0|2026-09-10|
|Finance Case Management|1.6.10|2026-09-10|
|Finance Common Architecture|15.0.0|2026-09-10|
|Finance Operations Workspace|1.6.8|2026-09-10|
|Financial Services Business Deposit Operations|4.0.2|2026-09-24|
|Financial Services Business Lifecycle|4.0.5|2026-09-24|
|Financial Services Business Loan Operations|4.0.2|2026-09-24|
|Financial Services Card Operations|15.0.3|2026-09-24|
|Financial Services Client Lifecycle|4.0.3|2026-09-24|
|Financial Services Complaint Management|3.0.3|2026-09-24|
|Financial Services Credit Operations|4.0.3|2026-09-24|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Know Your Customer|4.0.4|2026-09-24|
|Financial Services Operations AI agent collection|5.1.1|2026-09-10|
|Financial Services Operations AI agent collection|5.1.1|2026-09-10|
|Financial Services Operations Core|13.2.1|2026-10-08|
|Financial Services Operations Integration with FRISS|2.0.4|2026-09-24|
|Financial Services Operations Integration with Guidewire|2.0.2|2026-09-24|
|Financial Services Operations Integration with Jack Henry jXchange|2.0.2|2026-09-24|
|Financial Services Operations Integration with Mastercard|3.0.2|2026-09-24|
|Financial Services Operations Integration with Socure|2.0.2|2026-09-24|
|Financial Services Operations Integration with Verifi|2.0.2|2026-09-24|
|Financial Services Operations Integration with Visa|5.0.2|2026-09-24|
|Financial Services Payment Operations|3.0.4|2026-09-24|
|Financial Services Personal Deposit Operations|4.0.3|2026-09-24|
|Financial Services Personal Loan Operations|4.0.3|2026-09-24|
|Financial Services Remote Tables|2.0.3|2026-09-24|
|Financial Services Treasury Operations|4.0.5|2026-09-24|
|Financials Core|6.2.15|2026-10-08|
|Firewall Audits and Reporting|1.13.0|2026-08-07|
|First Advantage Spoke|1.9.0|2026-06-16|
|Fix Intel for Security Exposure Management|1.0.5|2026-08-07|
|Flow Designer GenAI|30.1.4|2026-09-10|
|Flow Diagramming|30.1.0|2026-10-08|
|Flow Execution Analysis|29.2.8|2026-06-16|
|Flow Generation|30.0.10|2026-09-10|
|Flow Summarization|30.0.5|2026-09-10|
|Flow Template Builder|1.0.9|2023-05-04|
|Flow Templates for Access Management|1.0.4|2023-04-06|
|Flow Templates for Cloud Services|1.2.3|2023-01-12|
|Flow Templates for CRM|1.0.3|2023-04-06|
|Flow Templates for DevOps|1.1.3|2023-04-06|
|Flow Templates for Document Management|1.1.10|2023-04-06|
|Flow Templates for HR Management|1.4.4|2023-04-06|
|Flow Templates for IntegrationHub Enterprise|1.0.2|2023-04-06|
|Flow Templates for Notifications|1.2.4|2024-06-06|
|Flow Templates for Service Desk|1.0.3|2023-04-06|
|Flow troubleshooting agent|1.0.12|2026-09-10|
|Forecast planning analysis|22.3.0|2026-06-16|
|Form data collector|3.1.1|2026-09-10|
|Form data collector|3.1.1|2026-09-10|
|Form data collector|3.1.1|2026-09-10|
|Formula Builder|29.2.1|2026-06-16|
|Formula Builder|29.2.1|2026-06-16|
|Formula Builder|29.2.1|2026-06-16|
|Formula builder connected|23.0.2|2026-09-10|
|Fortify Application Vulnerability Integration|31.0.1|2026-06-16|
|Foundation Data Sync|2.3.29|2026-08-07|
|Foundation Data Sync for Consumers|2.3.29|2026-08-07|
|Foundation Data Sync for Providers|2.3.29|2026-08-07|
|FSM - Advanced|2.2.1|2026-11-05|
|FSM - Foundation|2.2.1|2026-11-05|
|FSM Configurable Dispatcher Workspace|30.1.1|2026-08-07|
|FSM Configurable Workspace|30.1.0|2026-08-07|
|FSM Scheduling AI Agent Collection|2.0.4|2026-09-10|
|FSM: Work Order Management|2.1.8|2026-12-22|
|FSO - Advanced|2.1.0|2026-09-10|
|FSO - Advanced|2.1.0|2026-09-10|
|FSO - Advanced|2.1.0|2026-09-10|
|FSO - Foundation|2.1.0|2026-09-10|
|FSO - Foundation|2.1.0|2026-09-10|
|FSO - Foundation|2.1.0|2026-09-10|
|FSO - Prime|2.1.0|2026-09-10|
|FSO - Prime|2.1.0|2026-09-10|
|FSO - Prime|2.1.0|2026-09-10|
|FSO Process Mining Content Pack|2.0.2|2026-09-24|
|Gantt UI Builder Component|26.1.4|2026-09-10|
|GC Dashboard|2.0.5|2025-12-11|
|Generative AI Controller|15.3.0|2026-11-19|
|Geo Map component|1.2.0|2025-07-31|
|Gifts and Entertainment Compliance|1.4.0|2026-06-16|
|Github Application Vulnerability Integration|30.2.4|2026-08-07|
|GitHub Spoke|3.6.4|2026-08-07|
|GitLab Spoke|2.5.0|2026-06-16|
|Gmail Spoke|1.3.3|2025-12-11|
|Goal Framework|4.17.0|2026-11-05|
|Goal Framework for SPM|2.13.1|2026-11-19|
|Google Calendar Spoke|2.7.0|2026-06-16|
|Google Chat Spoke|1.2.0|2025-09-10|
|Google Cloud Datastore Spoke|1.0.3|2023-09-07|
|Google Cloud DNS Spoke|1.0.2|2022-09-01|
|Google Cloud Functions Spoke|1.0.3|2025-06-05|
|Google Cloud Load Balancer Spoke|1.0.2|2023-09-07|
|Google Cloud Pub Sub Spoke|1.0.4|2024-09-10|
|Google Cloud SQL Spoke|1.0.2|2023-09-07|
|Google Cloud Storage Spoke|1.1.1|2025-12-11|
|Google Cloud Translator Service Spoke|3.2.8|2026-06-16|
|Google Cloud Virtual Network Spoke|1.0.5|2023-09-07|
|Google Cloud VPC Access Spoke|1.0.1|2022-09-01|
|Google Compute Engine Spoke|1.0.5|2024-09-10|
|Google Directory Spoke|1.6.0|2026-06-16|
|Google Docs Spoke|1.3.0|2025-09-10|
|Google Drive Spoke|2.3.0|2025-09-10|
|Google Gemini Spoke|1.6.3|2026-11-05|
|Google Identity And Access Spoke|1.1.1|2022-09-01|
|Google Meet Spoke|1.2.1|2025-11-06|
|Google Persistent Disk Spoke|1.0.2|2022-09-01|
|Google Sheets Spoke|1.0.7|2023-09-20|
|Google Tasks Spoke|1.4.0|2025-09-10|
|GoTo Spoke|2.0.1|2021-08-19|
|GOV.UK Developer Toolkit|1.3.2|2026-08-07|
|GovNotify Spoke|1.3.0|2026-06-16|
|Grants Management Playbook|1.41.0|2026-07-09|
|GRC Case Management Core|23.0.2|2026-09-10|
|GRC Change Management Core|23.0.3|2026-09-10|
|GRC Common GenAI|23.1.3|2026-10-08|
|GRC Compliance Case Management Advanced|18.1.1|2024-06-06|
|GRC Compliance Case Management Full Access|18.1.1|2024-06-06|
|GRC Employee User|19.0.1|2024-08-01|
|GRC Feature roles|23.0.3|2026-09-10|
|GRC integration with Thomson Reuters Regulatory Intelligence|22.3.0|2026-06-16|
|GRC Personal Data Rights|22.5.1|2026-08-07|
|GRC Privacy Case Management Integration with RadarFirst|22.3.0|2026-06-16|
|GRC Shared GenAI|23.1.1|2026-10-08|
|GRC: Advanced Audit|23.0.2|2026-09-10|
|GRC: Advanced Core|23.0.3|2026-09-10|
|GRC: Advanced Dashboards|22.3.0|2026-06-16|
|GRC: Advanced Risk|23.1.2|2026-10-08|
|GRC: Advanced Risk Assessment|23.0.3|2026-09-10|
|GRC: Approver Configurator|23.0.5|2026-09-10|
|GRC: Audit Management|23.0.2|2026-09-10|
|GRC: Audit Management Workspace|23.0.1|2026-09-10|
|GRC: Business Continuity Management - Core|12.1.1|2026-10-08|
|GRC: Business Continuity Management User - Lite|11.0.0|2026-06-16|
|GRC: Business Continuity Planning|12.1.2|2026-10-08|
|GRC: Business Impact Analysis|12.1.3|2026-10-08|
|GRC: Business User - Lite|18.0.0|2024-02-01|
|GRC: Common Dashboard Elements|22.3.0|2026-06-16|
|GRC: Common Workspace Elements|23.1.4|2026-10-08|
|GRC: Compliance Assessment|23.0.2|2026-09-10|
|GRC: Compliance Case Management|23.0.2|2026-09-10|
|GRC: Compliance Management Workspace|23.0.5|2026-09-10|
|GRC: Compliance UCF|23.0.3|2026-09-10|
|GRC: Composite Entity|22.3.4|2026-06-16|
|GRC: Continuous Authorization and Monitoring|23.0.3|2026-09-10|
|GRC: Continuous Authorization and Monitoring Advanced|21.1.1|2025-12-11|
|GRC: Continuous Authorization and Monitoring Workspace|23.0.1|2026-09-10|
|GRC: Crisis Management|12.1.2|2026-10-08|
|GRC: Crisis Management integration with Everbridge Notifications|12.1.2|2026-10-08|
|GRC: Crisis Map|12.1.1|2026-10-08|
|GRC: Cyber Risk Institute \(CRI\) Profile Accelerator|22.3.1|2026-06-16|
|GRC: Cybersecurity Controls Accelerator|22.0.6|2026-03-12|
|GRC: Entity Based Access|23.0.2|2026-09-10|
|GRC: Financial Services Controls Accelerator|22.0.1|2026-03-12|
|GRC: integrations with third-party content|18.1.0|2024-06-06|
|GRC: Management Reporting|22.3.3|2026-06-16|
|GRC: Metrics|23.1.2|2026-10-08|
|GRC: Mobile|18.0.0|2024-02-01|
|GRC: Model Risk Management|23.0.5|2026-09-10|
|GRC: NIST CSF Use Case Accelerator|22.3.1|2026-06-16|
|GRC: Operational Resilience|23.0.9|2026-09-10|
|GRC: Performance Analytics Premium Integration|19.1.0|2024-11-07|
|GRC: Policy and Compliance integrator|22.3.1|2026-06-16|
|GRC: Policy and Compliance Management|23.0.2|2026-09-10|
|GRC: Predictive Intelligence|22.3.1|2026-06-16|
|GRC: Privacy Case Management|23.0.2|2026-09-10|
|GRC: Privacy Lite User|19.0.0|2024-08-01|
|GRC: Privacy Management|23.0.1|2026-09-10|
|GRC: Profiles|23.1.2|2026-10-08|
|GRC: Regulatory Change Management|23.0.3|2026-09-10|
|GRC: Regulatory Change Management integration with RSS Feeds|22.3.0|2026-06-16|
|GRC: Risk Heatmap|22.3.2|2026-06-16|
|GRC: Risk Management|23.0.3|2026-09-10|
|GRC: Risk Management Workspace|23.1.0|2026-10-08|
|GRC: Risk Shared Common Components|23.0.5|2026-09-10|
|GRC: SIG Questionnaire Integration|22.5.0|2026-08-07|
|GRC: SOX Content Pack|22.3.0|2026-06-16|
|GRC: taxonomy management|23.0.2|2026-09-10|
|GRC: Technology Controls Monitoring Accelerator|22.3.0|2026-06-16|
|GRC: Vendor Portal|23.0.5|2026-09-10|
|GRC: Vendor Risk Management Workspace|23.0.5|2026-09-10|
|GRC: Virtual Agent|19.1.0|2024-11-07|
|GRC: Workbench|21.1.0|2025-12-11|
|Group-Action Framework|8.1.0|2026-10-08|
|Guest Walk-up Experience for Customer Service|2.2.3|2026-08-07|
|Guidance|45.0.2|2026-09-10|
|Guidance|45.0.2|2026-09-10|
|Guided Decisions|42.0.0|2026-06-16|
|Guided Decisions|42.0.0|2026-06-16|
|Guided Decisions Experience|43.0.0|2026-06-16|
|Guided Decisions Experience|43.0.0|2026-06-16|
|Guided Self-Service in Employee Center|3.3.0|2026-06-16|
|Guided Setup|7.0.1|2026-09-10|
|Hardware Asset Management|16.0.1|2026-09-10|
|Hardware Asset Management - Advanced|1.1.1|2026-11-19|
|Hardware Asset Management - Prime|1.1.1|2026-11-19|
|Hardware Asset Management for DaaS|12.1.1|2026-03-12|
|Hardware Asset Management for TNI|13.0.0|2025-11-06|
|Hardware Asset Management for Zero Touch Mobility|12.5.0|2026-02-05|
|HCLS - Advanced|3.2.0|2026-09-10|
|HCLS - Advanced|3.2.0|2026-09-10|
|HCLS - Advanced|3.2.0|2026-09-10|
|HCLS - Foundation|3.1.0|2026-09-10|
|HCLS - Foundation|3.1.0|2026-09-10|
|HCLS - Foundation|3.1.0|2026-09-10|
|HCLS - Prime|3.1.0|2026-09-10|
|HCLS - Prime|3.1.0|2026-09-10|
|HCLS - Prime|3.1.0|2026-09-10|
|Header App Shell|23.0.0|2023-06-01|
|Health and Safety - Advanced|1.0.9|2026-10-08|
|Health and Safety - Foundation|1.0.9|2026-10-08|
|Health and Safety - Prime|1.0.9|2026-10-08|
|Health and Safety Case Management|6.4.1|2026-09-10|
|Health and Safety Case Management|6.4.1|2026-09-10|
|Health and Safety Components|12.2.2|2026-10-08|
|Health and Safety Contractor Management|5.3.2|2026-09-10|
|Health and Safety Contractor Management|5.3.2|2026-09-10|
|Health and Safety Core|13.5.0|2026-10-08|
|Health and Safety Environmental Management|2.2.0|2026-06-16|
|Health and Safety Incident Management|13.3.3|2026-10-08|
|Health and Safety Incident Management OSHA Content Pack|11.4.1|2026-08-07|
|Health and Safety Incident Management PA Content Pack|10.1.2|2026-09-10|
|Health and Safety Incident Management PA Content Pack|10.1.2|2026-09-10|
|Health and Safety Risk Management|9.4.1|2026-09-10|
|Health and Safety Testing|1.27.2|2026-06-16|
|Health dashboard for AI Control Tower|3.0.11|2025-12-12|
|Health Log Analytics|40.0.13|2026-06-16|
|Healthcare and Life Sciences Service Management Core|11.6.2|2026-07-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Healthcare Operations Core|2.9.0|2026-09-10|
|Healthcare Operations Orchestration|1.2.0|2026-06-16|
|Healthcare Operations Orchestration|1.2.0|2026-06-16|
|Healthcare Professional Data Model|1.4.0|2026-07-09|
|Hiring Connector|8.0.1|2026-07-09|
|Hiring Core|5.4.1|2026-07-09|
|Hiring tab|8.0.1|2026-07-09|
|HL7 FHIR Spoke|2.0.0|2026-07-09|
|HL7 v2.x Integration|1.0.1|2026-07-09|
|Homepage deprecation help tool|2.0.3|2026-07-09|
|HR Flow Wizards|1.1.0|2022-05-05|
|HR Multi Instance Integration Base|2.0.2|2026-06-16|
|HR Multi Instance Integration for Consumer|2.0.1|2026-06-16|
|HR Multi Instance Integration for Provider|2.0.1|2026-06-16|
|HR Service Delivery Advanced Integration with Oracle HCM|1.4.0|2026-06-16|
|HR Service Delivery for Healthcare|1.1.0|2026-07-09|
|HR Service Delivery for Microsoft 365|3.9.3|2026-06-16|
|HR Service Delivery for mobile|21.3.0|2026-06-16|
|HR Service Delivery Implementation Agents|2.1.1|2026-11-05|
|HR Service Delivery Integration with Cornerstone OnDemand|1.4.1|2026-08-07|
|HR Service Delivery Integration with Magnit|2.2.1|2026-07-09|
|HR Service Delivery integration with Oracle HCM|1.0.12|2026-07-09|
|HR Service Delivery Integration with Ultimate Kronos Group|2.1.2|2026-07-09|
|HR Service Delivery NLU Model for Virtual Agent Conversations|22.2.0|2023-11-02|
|HR Service Delivery Portal UI Components|1.0.5|2024-05-09|
|HR Service Delivery Virtual Agent Conversations|24.2.11|2026-01-20|
|HR Success Dashboard indicators|1.0.15|2025-05-01|
|HR taxonomy|1.2.1|2022-12-01|
|HR Voice AI Agents|2.4.1|2026-10-08|
|HRSD - Advanced|2.3.1|2026-10-08|
|HRSD - Foundation|2.3.1|2026-10-08|
|HRSD - Prime|2.3.1|2026-10-08|
|HRSD integration with SuccessFactors|1.5.1|2025-10-16|
|HRSD Licensing|1.1.9|2026-09-10|
|HRSD Process Mining Content Pack|6.0.5|2026-08-07|
|Human Resources: Service Portal|44.4.4|2026-11-19|
|IBM License Compliance for Software Asset Management|7.0.3|2026-09-10|
|IBM QRadar Integration for Security Operations|10.3.7|2024-11-07|
|IBM QRadar Offense Ingestion for Security Operations|10.7.4|2026-06-16|
|IBM watsonx Spoke|1.0.4|2025-01-30|
|ICW - Foundation|1.0.3|2026-05-05|
|ICW Core|2.0.0|2026-06-16|
|ICW Mobile|2.0.0|2026-06-16|
|Idea Manager Dashboard|2.2.1|2026-05-05|
|iManage Spoke|1.1.6|2026-01-20|
|Impact|12.0.7|2026-10-08|
|Impact Common|12.0.3|2026-10-08|
|Impact Common|12.0.3|2026-10-08|
|Impact Content|12.0.3|2026-10-08|
|Impact Content|12.0.3|2026-10-08|
|Impact Health Content|7.0.3|2026-10-08|
|Impact Value Management - App Engine|3.0.1|2026-10-08|
|Impact Value Management - App Engine|3.0.1|2026-10-08|
|Impact Value Management - Customer Service Management|3.0.4|2026-10-08|
|Impact Value Management - Enterprise Architecture|3.0.1|2026-10-08|
|Impact Value Management - Enterprise Architecture|3.0.1|2026-10-08|
|Impact Value Management - Governance, Risk, and Compliance|4.0.1|2026-10-08|
|Impact Value Management - Governance, Risk, and Compliance|4.0.1|2026-10-08|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - HR Service Delivery|5.0.1|2026-10-08|
|Impact Value Management - IT Asset Management|2.0.2|2026-10-08|
|Impact Value Management - IT Operations Management|4.0.3|2026-10-08|
|Impact Value Management - IT Service Management|6.0.2|2026-10-08|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - Security Operations|4.0.4|2026-10-08|
|Impact Value Management - Security Operations|4.0.4|2026-10-08|
|Impact Value Management - Strategic Portfolio Management|4.0.3|2026-10-08|
|Impact Value Management - Strategic Portfolio Management|4.0.3|2026-10-08|
|Inbound API Integration Usage|1.1.14|2026-08-07|
|Incident Communications Management for Service Operations Workspace|9.4.2|2026-09-10|
|Incident Management for Field Service|1.2.2|2026-08-07|
|Incident Management for Service Operations Workspace|9.4.2|2026-09-10|
|Indoor Mapping|1.16.8|2026-06-16|
|Indoor Mapping Component|1.6.1|2026-06-16|
|Indoor Mapping for Assets|1.0.2|2025-10-16|
|Indoor Mapping Service|1.0.8|2025-12-11|
|Industrial Core|5.0.0|2026-11-05|
|Industrial Core|5.0.0|2026-11-05|
|Industrial Guided Task|2.0.0|2026-06-16|
|Industrial Process Manager|5.0.0|2026-11-05|
|Industrial Process Manager|5.0.0|2026-11-05|
|Industrial Standard|2.0.0|2026-06-16|
|Industrial Workspace Common|5.0.0|2026-11-05|
|Industrial Workspace Common|5.0.0|2026-11-05|
|Industry Core|1.0.9|2022-12-01|
|Infoblox Spoke|2.1.0|2026-06-16|
|Information Request Playbook|2.12.1|2026-07-09|
|Insights Clustering Utils|3.5.1|2026-11-05|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Insurance Claims Core|4.1.5|2026-09-10|
|Insurance Claims Core|4.1.5|2026-09-10|
|Insurance Claims Core|4.1.5|2026-09-10|
|Insurance Claims Core|4.1.5|2026-09-10|
|Integrated Risk Management Advanced|23.1.1|2026-10-08|
|Integrated Risk Management Enterprise|23.0.2|2026-09-10|
|Integrated Risk Management Foundation|23.1.1|2026-10-08|
|Integrated Risk Management Prime|23.1.1|2026-10-08|
|Integrated Risk Management Professional|23.0.2|2026-09-10|
|Integrated Risk Management Standard|23.0.2|2026-09-10|
|Integration Commons for CMDB|2.26.0|2026-09-10|
|Integration Hub Usage Dashboards|3.1.0|2026-06-16|
|IntegrationHub Enterprise Flow Wizards|1.0.0|2021-08-19|
|IntegrationHub ETL|3.6.0|2026-09-10|
|Integrations for Central Vulnerability Database|1.2.0|2026-06-16|
|Integrations for Manufacturing Commercial Operations|3.1.0|2026-08-07|
|Intelligent Approvals|3.2.2|2026-11-05|
|Intelligent Servicing for Fraud|3.0.4|2026-09-24|
|Intent Discovery|3.3.8|2026-05-05|
|Interaction Management for Service Operations Workspace|9.4.2|2026-09-10|
|Interceptor UI for Service Operations Workspace|9.4.2|2026-09-10|
|Interview management|4.0.2|2026-07-09|
|Inventory Number Management|6.2.0|2026-07-09|
|Inventory Tracker App Template|29.2.6|2026-08-07|
|Investigation Framework|9.4.2|2026-09-10|
|Investigative Case Management Foundation|2.6.0|2026-08-07|
|Investment Funding|1.1.3|2026-09-10|
|Invicti Application Vulnerability Integration|30.2.4|2026-07-09|
|Invoice Case Management|13.2.4|2026-09-10|
|Invoice Case Playbook|1.4.3|2026-08-07|
|Invoice Case Playbook|1.4.3|2026-08-07|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Invoice Self-Service|1.5.0|2026-09-10|
|Invoice Self-Service|1.5.0|2026-09-10|
|Invoice Self-Service|1.5.0|2026-09-10|
|Invoice Self-Service|1.5.0|2026-09-10|
|Invoice Self-Service|1.5.0|2026-09-10|
|IRM Compliance GenAI|23.1.0|2026-10-08|
|IRM Risk GenAI|23.1.1|2026-10-08|
|ISA Equipment Model|5.0.0|2026-11-05|
|ISA Equipment Model|5.0.0|2026-11-05|
|Issue Auto Resolution for HR|4.1.0|2026-06-16|
|IT Discovery for OT Networks|3.0.0|2026-11-05|
|IT Discovery for OT Networks|3.0.0|2026-11-05|
|IT Service Management|3.4.0|2026-10-08|
|IT Service Management Advanced|3.4.0|2026-10-08|
|IT Service Management AI agent collection|12.1.1|2026-11-19|
|IT Service Management AI voice agent collection|1.4.0|2026-06-16|
|IT Service Management for Microsoft 365|2.12.3|2026-06-16|
|ITAM common hub|1.1.0|2025-12-11|
|ITOM - Advanced|1.1.7|2026-10-08|
|ITOM - Prime|1.2.6|2026-11-05|
|ITOM AI Agents For Service Mapping|1.4.3|2026-10-08|
|ITOM AIOPS Config Center|27.4.3|2026-09-10|
|ITOM Cloud Services Core|4.3.0|2026-08-07|
|ITOM Configuration Console|28.4.3|2026-09-10|
|ITOM Content Service|1.8.0|2026-06-16|
|ITOM Guided Setup - New|27.5.1|2026-08-07|
|ITOM Infra Services Workspace|2.0.3|2026-07-09|
|ITOM Line chart|27.3.0|2026-09-10|
|ITOM Mobile Agent|1.0.0|2025-05-01|
|ITOM Telemetry Ingest|1.2.0|2026-06-16|
|ITOM URL Discovery|1.4.3|2026-08-07|
|ITSM - Advanced|2.4.4|2026-11-19|
|ITSM - Foundation|2.4.4|2026-11-19|
|ITSM - Prime|2.4.4|2026-11-19|
|ITSM Admin Experience|3.4.0|2026-10-08|
|ITSM Admin Experience Components|3.4.0|2026-10-08|
|ITSM Advanced Admin Experience|3.4.0|2026-10-08|
|ITSM Analytics|4.1.5|2026-09-10|
|ITSM Autonomous Workforce|1.3.3|2026-11-19|
|ITSM Change Admin Experience|1.3.1|2026-10-08|
|ITSM Common Catalog Content|3.1.0|2026-07-09|
|ITSM Employee Experience|3.4.0|2026-10-08|
|ITSM Employee Slate for Moveworks|1.1.3|2026-08-07|
|ITSM Enterprise UI Components|3.7.0|2026-07-09|
|ITSM Fulfiller Experience|3.4.0|2026-10-08|
|ITSM L1 AI Specialist|1.3.4|2026-11-19|
|ITSM MCP Server|3.3.4|2026-11-05|
|ITSM Mobile Agent|10.3.0|2026-07-09|
|ITSM NLU Model for Virtual Agent Conversations|8.2.0|2025-05-01|
|ITSM Process Mining Content Pack|2.0.0|2026-03-12|
|ITSM Success Dashboard indicators|9.1.2|2026-06-16|
|ITSM Virtual Agent Conversations|9.3.6|2026-10-08|
|Jack Henry jXchange Spoke|3.0.2|2026-09-10|
|Jamf Spoke|2.0.0|2026-06-16|
|Jenkins Spoke|2.3.1|2026-06-16|
|Jenkins v2 Spoke|1.4.1|2026-08-07|
|Jira Service Management Spoke|2.0.1|2026-07-09|
|Jira Spoke|6.1.3|2026-06-16|
|Journey Accelerator|6.10.0|2026-06-16|
|Journey designer|7.6.5|2026-08-07|
|Kanban board component|26.0.1|2026-02-05|
|Kanban Components|1.2.0|2026-03-12|
|Keyboard Shortcuts AI Skills|1.0.4|2026-08-07|
|KnowBe4 Integration for SecOps|30.1.0|2025-12-11|
|Knowledge API|29.0.1|2026-03-12|
|Knowledge Capabilities in UI Builder|33.1.4|2026-10-08|
|Knowledge Center|32.8.4|2026-11-05|
|Knowledge Graph|8.4.3|2026-11-19|
|Knowledge Graph Affinity Signals|1.0.1|2026-09-10|
|KPI Framework|7.0.0|2026-09-10|
|Kubernetes Spoke|1.4.0|2026-06-16|
|Kubernetes Visibility Agent|3.15.0|2026-06-16|
|Lead Management Application|6.3.0|2026-08-07|
|Lead Management Data Model|6.3.0|2026-08-07|
|Lead-to-Cash Process Management|2.3.0|2026-06-16|
|Leader Hub|1.5.0|2026-03-12|
|LEAP|4.4.0|2026-10-08|
|Learning|5.7.0|2026-06-16|
|Learning Core|9.10.2|2026-08-07|
|Legal and Contracts Common Utilities|1.2.4|2026-10-08|
|Legal Conflict of Interest|4.11.0|2026-06-16|
|Legal Content Review|1.3.0|2025-12-11|
|Legal Counsel Center|2.5.1|2026-09-10|
|Legal Digital Forensics|3.12.1|2026-06-16|
|Legal Hold Notification|1.2.4|2026-07-09|
|Legal Investigations|3.11.8|2026-08-07|
|Legal Matter Management|10.2.0|2026-08-07|
|Legal Mobile|5.6.1|2026-06-16|
|Legal Practice Apps Core|1.0.2|2023-02-02|
|Legal Request Management|10.3.4|2026-09-10|
|Legal Service Delivery - Prime|1.0.18|2026-10-08|
|Legal Simple Compliance|1.2.5|2026-06-16|
|Legal Simple Contracts|5.12.0|2026-06-16|
|Legal Simple Intellectual Property|1.7.0|2026-06-16|
|Legal Simple Privacy|1.2.5|2025-12-11|
|Legal Stock Preclearance|4.10.1|2026-06-16|
|Legal Tracker Spoke|1.0.4|2025-01-30|
|Legal Virtual Agent Conversations|1.3.2|2023-05-04|
|Lenovo Spoke|1.0.0|2024-02-01|
|License and Permit Playbook|3.12.6|2026-07-09|
|Licensing Engine|6.6.1|2026-11-05|
|List AI Experience|3.1.6|2026-10-08|
|Live CI View|19.1.2|2023-05-04|
|Localization Workspace|3.1.2|2026-06-16|
|Log Export Service|3.5.0|2026-06-16|
|Looker Spoke|1.0.2|2025-01-30|
|Lucidchart Diagramming Spoke|1.1.1|2024-01-04|
|Lucidchart Integration|2.4.1|2025-01-30|
|Magnit Spoke|1.2.1|2023-09-07|
|Major Incident Management for Service Operations Workspace|9.4.2|2026-09-10|
|Major Issue Management|4.2.1|2026-09-10|
|Major Security Incident Management|3.6.4|2026-08-07|
|Manage Invoice Operations|1.3.0|2026-09-10|
|Manage Order Operations|2.2.0|2026-09-10|
|Manage Skills Configurable Page|1.1.13|2025-12-11|
|Manager Hub|4.10.5|2026-09-10|
|Manufacturing Commercial Operations Advanced|4.0.0|2026-10-08|
|Manufacturing Commercial Operations AI agents collection|5.1.0|2026-10-08|
|Manufacturing Commercial Operations Foundation|4.0.0|2026-10-08|
|Manufacturing Commercial Operations Prime|4.0.0|2026-10-08|
|Manufacturing Core|5.1.0|2026-08-07|
|Manufacturing Dealer Management|5.1.0|2026-08-07|
|Manufacturing Labor Common|4.1.0|2026-08-07|
|Manufacturing Quality Management|4.1.5|2026-08-07|
|Manufacturing Recall Claim Management|4.1.0|2026-08-07|
|Manufacturing Recall Claim Management Advanced|4.1.0|2026-08-07|
|Manufacturing Repair Claim Management|4.1.0|2026-08-07|
|Manufacturing Repair Claim Management Advanced|4.1.0|2026-08-07|
|Manufacturing Sales Promotion Claim Management|5.1.0|2026-08-07|
|Manufacturing Sales Promotion Management|5.1.0|2026-08-07|
|Manufacturing Sales Promotion Management Advanced|4.1.0|2026-08-07|
|Map Integrations for Field Service|29.0.8|2026-03-12|
|Marketplace Core|30.1.0|2026-06-16|
|Matrix report|22.3.2|2026-06-16|
|McAfee ePO Integration for Security Operations|10.6.1|2026-06-16|
|McAfee ESM Integration for Security Operations|10.3.6|2024-11-07|
|MCP for Strategic Portfolio Management|1.5.0|2026-10-08|
|Meeting CAB|9.4.2|2026-09-10|
|Meeting Extensions for Microsoft Teams|1.9.0|2026-07-09|
|Meeting Watcher - UI Builder Data Resource|9.4.2|2026-09-10|
|Mentoring|2.4.6|2026-09-10|
|Metadata Search|1.2.1|2026-09-10|
|Metric data table|22.5.0|2026-08-07|
|Metric Intelligence|2.8.5|2026-08-07|
|Metric Rules|1.1.4|2024-06-06|
|Metrics and CI Actions Framework|9.4.2|2026-09-10|
|Metrikus Spoke|1.0.7|2026-06-16|
|Microsoft 365 for ServiceNow Reporting|23.0.2|2026-09-10|
|Microsoft Active Directory v2 Spoke|2.5.3|2026-05-05|
|Microsoft Azure AI Speech Spoke|1.0.1|2025-06-05|
|Microsoft Azure AI Spoke|1.0.3|2025-01-30|
|Microsoft Azure Application Insights Spoke|2.0.0|2024-11-07|
|Microsoft Azure Artifacts Spoke|1.1.0|2024-11-07|
|Microsoft Azure Automation Spoke|2.0.0|2024-11-07|
|Microsoft Azure Blob Storage Spoke|2.0.0|2024-11-07|
|Microsoft Azure Cosmos DB Spoke|2.0.0|2024-11-07|
|Microsoft Azure DevOps Boards Spoke|3.1.0|2025-09-10|
|Microsoft Azure DevOps Integration for Agile Development|1.8.0|2026-06-16|
|Microsoft Azure DevOps Integrations Common|1.9.2|2026-07-09|
|Microsoft Azure DevOps Pipelines Spoke|1.0.0|2023-08-03|
|Microsoft Azure Managed Storage Spoke|2.0.1|2024-11-07|
|Microsoft Azure Notification Hub Spoke|2.0.0|2024-11-07|
|Microsoft Azure OEM Translator Service Spoke|4.0.2|2025-07-10|
|Microsoft Azure OpenAI Generative AI Spoke|3.13.0|2026-10-08|
|Microsoft Azure RBAC Spoke|1.0.2|2025-09-10|
|Microsoft Azure Resource Management Spoke|2.1.0|2026-06-16|
|Microsoft Azure Sentinel Incident Ingestion Integration For Security Operations|11.2.3|2026-05-05|
|Microsoft Azure SQL Database Spoke|2.0.0|2024-11-07|
|Microsoft Azure Traffic Manager Spoke|2.0.0|2024-11-07|
|Microsoft Azure Virtual Machine Spoke|2.0.0|2024-11-07|
|Microsoft Azure Virtual Network Spoke|2.0.0|2024-11-07|
|Microsoft Defender for Cloud Integration for Security Operations|30.1.0|2025-12-11|
|Microsoft Defender for Office365 Integration for SecOps|30.1.0|2025-12-11|
|Microsoft Defender Incident ingestion integration for Security Operations|4.0.1|2026-05-05|
|Microsoft Defender Integration for Security Exposure Management|31.4.2|2026-08-07|
|Microsoft Dynamics 365 for Finance and Operations Spoke|2.5.0|2026-06-16|
|Microsoft Dynamics 365 Spoke|1.1.0|2025-07-31|
|Microsoft Dynamics CRM Spoke|1.10.1|2026-08-07|
|Microsoft Endpoint Configuration Manager for Investigation|9.4.2|2026-09-10|
|Microsoft Endpoint Configuration Manager Spoke|1.10.2|2026-06-16|
|Microsoft Entra Entitlement Management Spoke|1.0.0|2026-03-12|
|Microsoft Entra ID Integration for Password Reset|3.0.4|2026-06-16|
|Microsoft Entra ID Spoke|4.7.5|2026-06-16|
|Microsoft Exchange Online for Security Operations|10.7.4|2026-06-16|
|Microsoft Exchange Online Spoke|4.0.3|2026-08-07|
|Microsoft Exchange Server Spoke|2.6.0|2026-06-16|
|Microsoft Graph Security API Alert Ingestion Integration For Security Operations|10.5.5|2026-07-09|
|Microsoft Integrations - Core|5.10.1|2026-06-16|
|Microsoft Intune Spoke|2.0.1|2026-08-07|
|Microsoft Office add-in|22.3.0|2026-06-16|
|Microsoft OneDrive Spoke|2.9.1|2026-08-07|
|Microsoft Outlook Add-In for Legal Service Delivery|1.5.0|2025-12-11|
|Microsoft Security Response Center Spoke|1.3.0|2025-09-10|
|Microsoft SharePoint File Explorer Connector for Security Incident Response integration|1.3.3|2026-08-07|
|Microsoft SharePoint Online Spoke|2.11.3|2026-08-07|
|Microsoft Teams Chat Connector for Security Incident Management|1.2.30|2025-10-16|
|Microsoft Teams Communications Spoke|1.5.1|2026-03-12|
|Microsoft Teams Graph Spoke|4.5.2|2026-08-07|
|Microsoft Word Add-in for ServiceNow Contracts|1.8.0|2026-06-16|
|MID Admin Workspace|2.0.3|2026-08-07|
|MID Guardian|1.0.4|2025-12-11|
|MID Server Infrastructure|2.0.3|2026-08-07|
|MIF Customer Instance|4.1.3|2026-08-07|
|Migration Utility for Service Operations Workspace|2.3.1|2025-05-01|
|Milestones|2.9.2|2026-11-19|
|Miro Spoke|3.4.0|2026-06-16|
|MISP integration for Security Operations|1.4.6|2026-06-16|
|Mitigation Controls Monitoring|4.2.2|2026-06-16|
|Mobile App Builder|28.14.3|2026-08-07|
|Mobile App Builder API|28.14.0|2026-08-07|
|Mobile Builder AI|27.6.0|2026-07-09|
|Mobile Card Builder|27.13.1|2026-06-16|
|Mobile Custom Localization|1.8.1|2026-08-07|
|Mobile Publishing|24.1.0|2026-08-07|
|Mobile SDK|2.4.0|2026-07-09|
|Mobile Time Sheets|2.3.0|2025-12-11|
|Model Context Protocol Client|2.4.5|2026-10-08|
|Model Context Protocol Server|1.9.5|2026-11-05|
|monday.com Spoke|1.2.1|2026-08-07|
|MS Teams Activities for PAD|1.0.3|2023-01-12|
|MSIM VTB Task Card|1.0.3|2026-04-09|
|Multi-case creation framework|3.1.1|2026-07-09|
|Natural Language Understanding Models for Sourcing and Procurement Operations|2.0.5|2023-05-04|
|Navex EthicsPoint Spoke|1.0.3|2025-12-11|
|Network Inventory Advanced|6.2.1|2026-07-09|
|Network Inventory Core|6.2.2|2026-07-09|
|Network Inventory Workspace|6.2.1|2026-07-09|
|News Integration for Supplier Lifecycle Operations|10.0.0|2026-09-10|
|News Integration for Supplier Lifecycle Operations|10.0.0|2026-09-10|
|Next Experience All Menu Editing|30.0.16|2026-09-10|
|Next Experience Readiness Checker|24.0.0|2024-02-01|
|Node map Experience Component|27.3.2|2026-08-07|
|Notification Flow Wizards|2.0.1|2022-09-21|
|Notifications Email Agents|3.0.2|2026-09-10|
|Notifications for Employee Center|2.2.2|2026-09-10|
|Notify Connector for Microsoft Teams|2.11.0|2026-07-09|
|Notify UI Components for Configurable Workspaces|9.4.2|2026-09-10|
|Notify Webex Connector|1.5.0|2026-07-09|
|Notify Zoom Connector|1.10.0|2026-07-09|
|Now Assist for Platform for Requestor|3.1.0|2026-05-05|
|Now Assist for Playbook|28.0.1|2025-12-11|
|Now Assist for Prompt Assistance|6.1.5|2026-10-08|
|Now Assist for Service Graph Connectors|1.1.0|2025-01-30|
|Now Learning Integration|1.0.3|2024-02-01|
|Now Mobile|30.2.2|2026-06-16|
|Now Mobile|30.2.2|2026-06-16|
|Now Mobile|30.2.2|2026-06-16|
|Now Mobile|30.2.2|2026-06-16|
|now-visualization-extensions|30.1.2|2026-09-10|
|Obligation Management|1.8.3|2026-08-07|
|observ-ai-agents-app|6.4.2|2026-11-05|
|Observability Commons for CMDB|1.1.0|2023-11-02|
|Okta Spoke|4.8.0|2026-06-16|
|Omni-Experience Standard Feature Set|9.2.0|2026-11-05|
|Omnichannel Callback|2.1.1|2026-11-05|
|Omnichannel Callback for Customer Service Management|1.7.0|2026-07-09|
|On Call Scheduling for Service Operations Workspace|9.4.3|2026-09-10|
|On-Call UI Components for Configurable Workspaces|9.4.2|2026-09-10|
|One-time Password Generator|1.4.2|2026-08-07|
|OneLogin Spoke|1.0.2|2023-09-07|
|OpenAI Generative AI Spoke|3.4.0|2025-07-31|
|Operational Sustainability Integration with Concur|22.3.1|2026-06-16|
|Operational Sustainability Integration with DEX|22.3.0|2026-06-16|
|Operational Sustainability Integration with Socialsuite|22.3.1|2026-06-16|
|Operational Sustainability Integration with Urjanet|22.3.1|2026-06-16|
|Operational Sustainability Integration with Watershed|22.0.1|2026-03-12|
|Operational Sustainability Integration with Workday|22.3.0|2026-06-16|
|Operational Sustainability Management|23.1.0|2026-10-08|
|Operational Sustainability Management Advanced|23.0.1|2026-09-10|
|Operational Sustainability Management Prime|23.0.3|2026-09-10|
|Operational Sustainability Risk Management|22.3.0|2026-06-16|
|Operational Technology Change Management|5.0.0|2026-11-05|
|Operational Technology Change Management|5.0.0|2026-11-05|
|Operational Technology Hardware Vulnerability Assessment|4.2.1|2026-11-05|
|Operational Technology Hardware Vulnerability Assessment|4.2.1|2026-11-05|
|Operational Technology Health|5.0.0|2026-11-05|
|Operational Technology Health|5.0.0|2026-11-05|
|Operational Technology Incident Management|5.0.0|2026-11-05|
|Operational Technology Incident Management|5.0.0|2026-11-05|
|Operational Technology Manager|5.0.0|2026-11-05|
|Operational Technology Manager|5.0.0|2026-11-05|
|Operational Technology Security Incident Response|1.0.0|2026-06-16|
|Operational Technology Setup|1.0.0|2026-09-10|
|Operational Technology Vulnerability Response|31.0.2|2026-11-05|
|Operational Technology Vulnerability Response|31.0.2|2026-11-05|
|Opportunity Management Application|14.1.12|2026-10-08|
|Opportunity Management Data Model|14.2.12|2026-10-08|
|Opportunity Management for Business Locations|2.4.1|2026-08-07|
|Opportunity Management for Channel Partners|4.0.1|2026-08-07|
|Opportunity Management ML|1.0.8|2026-07-09|
|Opportunity Marketplace|2.7.4|2026-09-10|
|Oracle Autonomous DB Spoke|1.0.6|2022-12-01|
|Oracle Block Storage Spoke|1.0.4|2022-12-01|
|Oracle Boot Volume Spoke|1.0.6|2022-12-01|
|Oracle Cloud IAM Spoke|1.1.4|2026-06-16|
|Oracle Compute Engine Spoke|1.0.4|2022-12-01|
|Oracle EBS Spoke|1.14.0|2026-06-16|
|Oracle Financial Cloud Spoke|1.6.0|2026-06-16|
|Oracle HCM Cloud Spoke|4.5.0|2026-06-16|
|Oracle Netsuite Spoke|1.2.0|2026-06-16|
|Oracle Object Storage Management Spoke|1.0.3|2022-09-21|
|Oracle Peoplesoft Financial Spoke|1.2.1|2026-06-16|
|Oracle Virtual Cloud Network Spoke|1.0.4|2022-12-01|
|Order Case Playbook|2.0.0|2026-08-07|
|Order Case Playbook|2.0.0|2026-08-07|
|Order Case Self Service|2.2.0|2026-09-10|
|Order Case Self Service|2.2.0|2026-09-10|
|Order Case Self Service|2.2.0|2026-09-10|
|Order Case Self Service|2.2.0|2026-09-10|
|Order Case Self Service|2.2.0|2026-09-10|
|Order Management|5.0.0|2023-02-02|
|Order Management|18.3.3|2026-09-10|
|Order Management for Business Locations|2.5.1|2026-08-07|
|Order Management for Channel Partners|5.0.1|2026-08-07|
|Order Management for Telecom, Media and Tech|14.5.0|2026-08-07|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Order Operations Case Management|3.1.3|2026-09-10|
|Order Operations Case Management|3.1.3|2026-09-10|
|Order Operations Case Management|3.1.3|2026-09-10|
|Order Operations Case Management|3.1.3|2026-09-10|
|Order Operations Case Management|3.1.3|2026-09-10|
|Order Qualification Management|5.2.1|2026-09-10|
|Order Qualification Management|5.2.1|2026-09-10|
|Order Qualification Management|5.2.1|2026-09-10|
|Order to cash common architecture|1.6.6|2026-09-10|
|OT Asset Management|2.2.1|2026-09-10|
|OT Asset Management Advanced|2.0.1|2026-09-10|
|OT Enhanced Access Control|1.0.3|2026-06-16|
|OT Manager Foundation|3.3.3|2026-06-16|
|OTSM Advanced|1.0.1|2026-04-09|
|OTSM Foundation|1.0.1|2026-04-09|
|OTSM Prime|1.0.1|2026-04-09|
|Outlook Actionable Messages|4.7.0|2026-06-16|
|Outsourced Customer Service|2.6.0|2026-09-24|
|PA AI Tools|1.0.4|2026-09-10|
|PagerDuty Spoke|1.6.0|2026-06-16|
|Palo Alto Networks NGFW for Security Operations|10.5.3|2026-06-16|
|Parallel Review and Feedback|23.0.6|2026-09-10|
|Participant Suggestions|2.0.1|2024-08-01|
|Partner Relationship Management|9.0.1|2026-08-07|
|Password Reset for Service Operations Workspace|9.4.2|2026-09-10|
|Password Reset for Virtual Agent|5.0.6|2025-07-31|
|Password Reset integration for Microsoft Active Directory|4.0.0|2025-07-31|
|Password Reset integration with Google Directory|1.0.3|2023-06-01|
|Password Reset integration with Okta|1.1.2|2023-04-06|
|Password Reset UI components for Configurable Workspaces|9.4.2|2026-09-10|
|Patch Management Data Model|1.0.4|2025-05-01|
|Pattern Designer Enhancements|3.10.0|2026-06-16|
|Payment Card|2.1.0|2026-09-10|
|Payment Card|2.1.0|2026-09-10|
|Payment Card|2.1.0|2026-09-10|
|Payment Card|2.1.0|2026-09-10|
|Payment framework for conversational channels|1.1.2|2026-08-07|
|Performance Analytics - Content Engagement Analytics|31.0.0|2026-06-16|
|Performance Analytics - Content Engagement Analytics|31.0.0|2026-06-16|
|Performance Analytics - Content Engagement Analytics|31.0.0|2026-06-16|
|Performance Analytics - Content Engagement Analytics|31.0.0|2026-06-16|
|Performance Analytics - Content Engagement Analytics|31.0.0|2026-06-16|
|Performance Analytics - Content Engagement Analytics|31.0.0|2026-06-16|
|Performance Analytics - Content Pack - Guided Tours|1.4.2|2026-09-10|
|Performance Analytics - Portal Analytics|30.1.0|2026-07-09|
|Performance Analytics - Portal Analytics|30.1.0|2026-07-09|
|Performance Analytics - Portal Analytics|30.1.0|2026-07-09|
|Performance Analytics - Portal Analytics|30.1.0|2026-07-09|
|Performance Analytics - Portal Analytics|30.1.0|2026-07-09|
|Performance Analytics Content Pack - Vendor Management Workspace|2.0.1|2024-11-07|
|Performance Analytics Content Pack for Agile 2.0|1.4.6|2025-12-11|
|Performance Analytics Content Pack for Cloud Resources|1.6.0|2026-08-07|
|Performance Analytics Content Pack for Essential SAFe|1.4.2|2023-09-20|
|Performance Analytics Content Pack for FSO|2.0.2|2026-09-24|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics Content Pack for Legal Service Delivery|2.7.0|2025-12-11|
|Performance Analytics Content Pack for Public Sector Digital Services|2.0.3|2024-09-10|
|Performance Analytics for Configuration Compliance|30.1.0|2025-12-11|
|Performance Analytics for Security Incident Response|10.5.2|2025-05-01|
|Performance Analytics for Sourcing and Procurement Operations|4.0.1|2026-08-07|
|Performance Analytics for Vulnerability Response|30.2.1|2026-06-16|
|Performance Analyzer Page|3.2.1|2026-08-07|
|Performance Appraisal App Template|29.2.6|2026-08-07|
|Physical Assets|2.3.0|2026-03-12|
|Pipeline|30.1.2|2026-10-08|
|Planned Maintenance Management|2.14.0|2026-06-16|
|Planned Task Common|1.1.0|2025-12-11|
|Platform AI Agents and Skills|14.2.5|2026-11-05|
|Platform Analytics|9.1.3|2026-11-23|
|Playbook Experience|30.1.5|2026-09-10|
|Playbook Experience Components|30.1.3|2026-09-10|
|Playbooks for Customer Service Management|6.7.1|2026-09-10|
|Playbooks for Field Service Management|2.0.5|2025-07-31|
|Playbooks for Sourcing and Procurement Operations|8.5.5|2026-03-12|
|Plivo Spoke|1.3.0|2026-06-16|
|Pluralsight Spoke|1.3.0|2026-08-07|
|Policy as Code Engine|3.3.1|2026-09-10|
|policy-as-code-engine-ui|3.3.0|2026-06-16|
|POM - Foundation|1.1.2|2026-06-16|
|POM - Prime|1.3.1|2026-09-10|
|Portal navigation demo|27.0.0|2025-06-05|
|Portal Next Experience Theme|24.4.0|2026-08-07|
|Portfolio Planning|8.20.0|2026-11-05|
|Portfolio Planning Core|5.14.0|2026-11-05|
|Portfolio Planning integrations for Shared Infrastructure|3.12.5|2026-11-19|
|Portfolio Planning with PPM, Agile 2.0, and SAFe|4.7.4|2026-10-08|
|Post Assessment Actions for Smart Assessments|23.0.3|2026-09-10|
|PPM Collaboration|2.1.0|2024-11-07|
|Predictive Intelligence for Legal Service Delivery|1.3.0|2026-06-16|
|Predictive Intelligence for User Reported Phishing|10.5.0|2026-06-16|
|Predictive Intelligence Store App|1.0.3|2025-12-11|
|Preferred tables|29.2.1|2026-06-16|
|Preferred tables|29.2.1|2026-06-16|
|Preferred tables|29.2.1|2026-06-16|
|Price Management|18.0.4|2026-09-10|
|Primary Data Integration with Coupa|4.0.0|2026-06-16|
|Primary Data Integration with Oracle|3.0.0|2026-06-16|
|Primary Data Integration with Oracle Financial Cloud|1.2.0|2026-06-16|
|Primary Data Integration with SAP|5.0.0|2026-06-16|
|Primary Data Integration with SAP Ariba|1.5.1|2026-06-16|
|Prisma AIRS Integration for AI Security Exposure Management|1.0.3|2026-06-16|
|Privacy Employee User|19.0.1|2024-08-01|
|Privacy Management Advanced|23.2.1|2026-11-19|
|Privacy Management Content|22.3.1|2026-06-16|
|Privacy Management Prime|23.1.0|2026-10-08|
|Private cloud orchestration|1.2.1|2026-08-07|
|Proactive Customer Service Operations|25.1.1|2026-08-07|
|Proactive Customer Service Operations with Event Management|25.1.0|2026-07-09|
|Proactive Engagement|5.2.0|2026-09-10|
|Proactive Engagement|5.2.0|2026-09-10|
|Proactive Prompts|3.5.1|2026-06-16|
|Proactive Service Experience Workflows|8.6.8|2026-08-07|
|Proactive Service Experience Workflows|8.6.8|2026-08-07|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Proactive Triggers|3.0.10|2025-12-11|
|Problem Management for Service Operations Workspace|9.4.2|2026-09-10|
|Problem Management Migration Utility|2.4.0|2026-07-09|
|Process Automation Content|28.1.6|2026-05-05|
|Process Automation Designer|30.1.7|2026-09-10|
|Process Automation Experience Demo|28.0.1|2026-04-09|
|Process Mining|30.7.7|2026-11-19|
|Process Mining Content Pack for CSM|23.3.0|2026-04-09|
|Process Mining Content Pack for FSM|1.5.0|2026-03-12|
|Process Mining Content Pack for SPM|1.0.2|2026-03-12|
|Process Mining for Source-to-Pay Operations|1.0.1|2024-08-01|
|Process Mining for Telecommunications|5.1.0|2026-06-16|
|Process Mining for Telecommunications|5.1.0|2026-06-16|
|Process Mining Workspace Components|30.5.5|2026-11-19|
|Procurement Case Management|20.0.0|2026-09-10|
|Procurement File Transfer Framework|3.0.5|2026-08-07|
|Procurement for Field Service|3.0.0|2026-03-12|
|Product and pricing rules|10.3.0|2026-06-16|
|Product Capability Core|2.2.7|2026-08-07|
|Product Capability Core|2.2.7|2026-08-07|
|Product Catalog Advanced|10.5.0|2026-09-10|
|Product Catalog Advanced|10.5.0|2026-09-10|
|Product Catalog Management Core|20.2.0|2026-10-08|
|Product Catalog Management Portal|2.5.0|2026-08-07|
|Product Conditions Core|4.6.9|2026-09-10|
|Product Configurator|1.1.0|2026-03-12|
|Product Configurator|1.1.0|2026-03-12|
|Product Configurator|1.1.0|2026-03-12|
|Product Configurator|1.1.0|2026-03-12|
|Product Configurator|1.1.0|2026-03-12|
|Product Configurator|1.1.0|2026-03-12|
|Product Inventory Advanced|14.3.3|2026-09-10|
|Product Inventory Advanced|14.3.3|2026-09-10|
|Product Offering Recommendations|1.3.0|2026-06-16|
|Product Offering Recommendations|1.3.0|2026-06-16|
|Product Offering Recommendations|1.3.0|2026-06-16|
|Product Support for Technology|4.3.12|2026-08-07|
|Product Support for Technology|4.3.12|2026-08-07|
|Profanity filter for agent chat|3.0.17|2026-09-10|
|Profanity filter for agent chat|3.0.17|2026-09-10|
|Profanity filter for agent chat|3.0.17|2026-09-10|
|Professional Data Model|1.2.0|2026-07-09|
|Project Costing for Sourcing and Procurement Operations|4.0.3|2026-08-07|
|Project Workspace|7.7.4|2026-11-05|
|prompt-management|3.0.2|2026-10-08|
|Proxy Actions for Field Service Management|1.0.4|2026-09-10|
|PSDS - Advanced|1.0.1|2026-04-09|
|PSDS - Foundation|1.0.1|2026-04-09|
|PSDS - Prime|1.0.1|2026-04-09|
|PSDS Investigative Case Management|2.7.0|2026-08-07|
|Public Sector Digital Services AI Agent Collection|2.1.1|2026-10-08|
|Public Sector Digital Services Core|15.0.6|2026-09-10|
|Purchase Order Management|3.0.4|2026-09-10|
|Qualtrics Spoke|1.4.0|2026-06-16|
|Qualys Integration for Security Operations|30.6.3|2026-08-07|
|Query Generation|7.0.2|2026-12-03|
|Query Orchestrator|2.2.0|2026-10-08|
|Quick filter component|27.2.3|2026-06-16|
|Quick links component for Service Operations Workspace|9.4.2|2026-09-10|
|Quote AI agent|3.0.8|2026-09-10|
|Quote Management Application|11.0.0|2026-06-16|
|Quote Management Application|11.0.0|2026-06-16|
|Quote Management Data Model|12.0.4|2026-11-05|
|Quote Management for Business Locations|2.4.1|2026-08-07|
|Quote Management for Channel Partners|5.0.2|2026-08-07|
|RAG for code generation|1.1.14|2026-09-10|
|Rally Spoke|1.0.3|2023-05-04|
|Rapid7 Integration for Security Operations|30.3.6|2026-08-07|
|Recommendation template|23.0.2|2026-09-10|
|Recommended Actions|44.0.4|2026-09-10|
|Recommended Actions - Advanced|14.0.0|2026-06-16|
|Recommended Actions - Advanced|14.0.0|2026-06-16|
|Recommended Actions - Advanced|14.0.0|2026-06-16|
|Recommended Actions - Advanced|14.0.0|2026-06-16|
|Recommended Actions - Advanced|14.0.0|2026-06-16|
|Recommended Actions for HRSD|1.0.3|2026-07-09|
|Recommended Actions for ITSM|3.4.1|2026-08-07|
|Recommended Actions for OTSM|3.1.0|2026-03-12|
|Recommended Actions for Security Operations|2.3.7|2026-10-08|
|Recommended Actions for Service|31.0.2|2026-04-09|
|Recommended Actions for Telecommunications|2.0.1|2026-08-07|
|Record - vertical|23.1.2|2026-10-08|
|Record lookup connected component|28.0.2|2026-06-16|
|Record Page for Service Operations Workspace|9.4.2|2026-09-10|
|Recruiter Workspace|8.0.1|2026-07-09|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Regulatory Agency Library|23.0.2|2026-09-10|
|Related party|1.0.6|2023-02-02|
|Related party|1.0.6|2023-02-02|
|Release Timeline Component|1.5.0|2026-03-12|
|ReleaseOps|2.5.1|2026-11-05|
|Remedial Actions Framework|9.4.0|2026-09-10|
|Remediation Core|4.1.5|2026-08-07|
|Remediation for Security Exposure Management|31.0.12|2026-09-10|
|Remediation Playbooks|1.1.0|2022-11-03|
|Remote Hands Request Management|6.2.0|2026-07-09|
|Reporting UI Component for Workspace|2.5.0|2026-07-09|
|Request Management for Service Operations Workspace|9.4.2|2026-09-10|
|Requester Experience Templates|1.0.0|2024-11-07|
|Requirement Intake Diagram|1.0.1|2024-12-05|
|Resizable panes component|29.0.2|2026-06-16|
|Resolution Shaper|29.2.4|2026-09-24|
|Resource Management Workspace|5.11.3|2026-11-05|
|Retail Core|8.1.0|2026-10-08|
|Retail MCP Server|2.0.0|2026-10-08|
|Retry Handler Framework|1.0.2|2022-09-21|
|Reverse Tunnel|1.0.1|2026-07-09|
|Rich Text Editor Component for Security Operations|2.7.11| |
|Risk Assessments for Supplier Lifecycle Operations|8.0.1|2026-09-10|
|Risk Assessments for Supplier Lifecycle Operations|8.0.1|2026-09-10|
|Risk Assessments Integration for Sourcing and Procurement Operations|1.9.0|2026-03-12|
|Risk Scoring for Security Exposure Management|30.1.9|2026-09-10|
|RMA Case Management|2.3.4|2026-09-10|
|Roadmap UI Builder Component|22.14.3|2026-10-08|
|Roadmunk Spoke|1.7.1|2026-06-16|
|RPA Hub|18.1.2|2026-08-07|
|RPA Plugin Bundle|18.0.4|2026-08-07|
|RSM - Advanced|2.0.0|2026-09-10|
|RSM - Foundation|2.0.0|2026-09-10|
|RSM - Prime|2.0.0|2026-09-10|
|Saba Spoke|1.2.2|2026-06-16|
|Safe Workplace Dashboard|1.41.2|2026-06-16|
|Safe Workplace for mobile|2.10.5|2026-06-16|
|Sales Agreement Data Model|8.3.0|2026-08-07|
|Sales Agreement Management|8.2.0|2026-08-07|
|Sales and Order Management for Technology Provider - Advanced|1.0.10|2026-10-08|
|Sales and Order Management for Technology Provider - Prime|1.0.9|2026-10-08|
|Sales and Order Management for Telecommunications - Advanced|3.0.4|2026-10-08|
|Sales and Order Management for Telecommunications - Advanced|3.0.4|2026-10-08|
|Sales and Order Management for Telecommunications - Prime|3.0.2|2026-10-08|
|Sales and Order Management for Telecommunications - Prime|3.0.2|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Advanced|1.0.10|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Prime|1.0.12|2026-10-08|
|Sales and Order Management Mobile Common|29.1.2|2026-03-12|
|Sales Cart|2.7.1|2026-08-07|
|Sales Cart|2.7.1|2026-08-07|
|Sales Common|8.1.2|2026-09-10|
|Sales Common for Channel Partners|5.0.2|2026-08-07|
|Sales Development AI Agents|1.0.12|2026-09-10|
|Sales Forecasting|4.3.0|2026-08-07|
|Sales Quota Application|1.2.2|2026-08-07|
|Sales Quota Data Model|1.2.2|2026-08-07|
|Sales Territory Management|2.5.0|2026-08-07|
|Salesforce Marketing Cloud Spoke|1.6.2|2026-08-07|
|Salesforce Spoke|2.5.1|2026-08-07|
|SAP Ariba Spoke|1.15.0|2026-06-16|
|SAP Commerce Cloud Spoke|1.1.0|2023-09-20|
|SAP Concur Spoke|2.3.3|2026-08-07|
|SAP ECC IDoc Spoke|1.5.1|2026-04-09|
|SAP ECC RFC Spoke|2.11.0|2026-08-07|
|SAP Fieldglass Spoke|1.3.1|2026-08-07|
|SAP S4 HANA Cloud Spoke|1.3.0|2024-12-05|
|SAP S4 HANA IDoc Spoke|1.2.1|2026-04-09|
|SAP S4 HANA OData Spoke|1.12.0|2026-06-16|
|SAP S4 HANA RFC Spoke|2.7.0|2026-06-16|
|SBOM Core|6.3.8|2026-08-07|
|SBOM Response|6.5.6|2026-08-07|
|Scan Engine|7.0.3|2026-10-08|
|Scan Engine|7.0.3|2026-10-08|
|SCCM Usage Metering Spoke|1.0.2|2023-09-07|
|Scenario Planning for PPM|2.6.0|2026-06-16|
|Schedule Optimization|29.1.6|2026-07-09|
|Scope 3 emissions management|22.3.0|2026-06-16|
|Screen Summarization|1.2.6|2026-08-07|
|Scrum Common|1.4.5|2025-01-30|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Secops Health Analytics|30.2.0|2026-04-09|
|Secureworks CTP Spoke|1.0.3|2022-09-21|
|Secureworks Ticket Ingestion Integration for Security Operations|11.1.4|2026-06-16|
|Security Case Management common PAD artefacts|1.1.12|2026-01-20|
|Security Case Management common workspace components|2.1.3|2026-09-10|
|Security Center|3.5.3|2026-09-10|
|Security Exposure Management Workspace|30.8.2|2026-10-08|
|Security Incident Response|14.4.0|2026-09-10|
|Security Incident Response - Advanced|1.0.10|2026-09-10|
|Security Incident Response - Foundation|1.0.10|2026-09-10|
|Security Incident Response - Prime|1.0.10|2026-09-10|
|Security Incident Response integration with AWS SecurityHub|1.1.2|2026-06-16|
|Security Incident Response Integration with CrowdStrike Next-Gen SIEM|2.4.2|2026-06-16|
|Security Incident Response integration with FireEye HX|1.1.2|2026-08-07|
|Security Incident Response integration with Microsoft Defender for Endpoint|1.3.5|2026-06-16|
|Security Incident Response Integration with Palo Alto Networks XSIAM|3.2.0|2026-08-07|
|Security Incident Response integration with Proofpoint|1.1.5|2026-08-07|
|Security Incident Response Integration with Zscaler|11.2.5|2026-07-09|
|Security Incident Response Mobile|10.4.2|2026-06-16|
|Security Incident Response Process Mining Content Pack|1.0.4|2026-05-05|
|Security Incident Response Workspace|1.12.1| |
|Security Incident UI Card Component|1.0.5|2026-09-10|
|Security Integration Framework|13.13.0|2026-07-09|
|Security Operations 'Have I been pwned?' Integration|10.5.2|2026-06-16|
|Security Operations CrowdStrike Intelligence Integration|10.8.2|2026-06-16|
|Security Operations Hybrid Analysis Integration|10.7.4|2026-07-09|
|Security Operations LogRhythm Integration|11.2.3|2026-06-16|
|Security Operations Metadefender Integration|10.5.1|2026-06-16|
|Security Operations Palo Alto Networks - AutoFocus|10.4.0|2025-01-30|
|Security Operations Palo Alto Networks - WildFire|10.4.0|2025-01-30|
|Security Operations PhishTank Integration|10.5.3|2026-06-16|
|Security Operations Reverse WHOIS Integration|10.5.1|2026-06-16|
|Security Operations RiskIQ Integration|10.4.2|2026-06-16|
|Security Operations Setup Assistant|10.4.41|2026-06-16|
|Security Operations Shodan Integration|10.4.2|2026-06-16|
|Security Operations Spoke|10.6.7|2025-06-05|
|Security Operations VirusTotal Integration|10.4.1|2025-12-11|
|Security Posture Control API Connectors|2.2.1|2026-08-07|
|Security Posture Control Core|7.2.1|2026-08-07|
|Security Simulation and Training Integration for SecOps|2.1.3|2024-05-09|
|Security Support Common|30.7.1|2026-10-08|
|Security Support Orchestration|12.13.4|2025-01-30|
|Segment Management|4.0.0|2026-08-07|
|Self Service for Quote Management|2.0.1|2026-08-07|
|Service Applicant Information|4.1.1|2026-08-07|
|Service Applicant Program Management|2.1.0|2026-07-09|
|Service Applicant Program Management|2.1.0|2026-07-09|
|Service Bridge for Public Sector Digital Services \(PSDS\)|1.0.2|2025-05-01|
|Service Builder|202607.0.0|2026-07-09|
|Service Builder Components|2.2.0|2025-12-11|
|Service Catalog AI Core|1.1.3|2026-10-08|
|Service Catalog for mobile|29.1.2|2026-06-16|
|Service Catalog for mobile|29.1.2|2026-06-16|
|Service Catalog for mobile|29.1.2|2026-06-16|
|Service Catalog for mobile|29.1.2|2026-06-16|
|Service Catalog for mobile|29.1.2|2026-06-16|
|Service Catalog for mobile|29.1.2|2026-06-16|
|Service Contractor Base|2.4.0|2026-09-24|
|Service Exchange - Advanced|1.1.13|2026-08-13|
|Service Exchange - Foundation|1.1.13|2026-08-13|
|Service Exchange - Prime|1.1.13|2026-08-13|
|Service Exchange Base|2.3.29|2026-08-07|
|Service Exchange for Consumers|2.3.29|2026-08-07|
|Service Exchange for Providers|2.3.29|2026-08-07|
|Service Exchange Health|2.3.29|2026-08-07|
|Service Exchange Order Management for Providers|2.3.29|2026-08-07|
|Service Exchange Remote Process Sync Transport|2.3.29|2026-08-07|
|Service Graph Connector Dependencies|1.0.0|2021-01-21|
|Service Graph Connector for Active Directory|2.1.0|2026-06-16|
|Service Graph Connector for Akamai API Security|1.1.0|2026-04-09|
|Service Graph Connector for AWS|2.14.0|2026-06-16|
|Service Graph Connector for ExtraHop|2.0.3|2020-09-16|
|Service Graph Connector for Fortinet Telco SDWAN|3.0.7|2026-08-07|
|Service Graph Connector for GCP|1.13.0|2026-06-16|
|Service Graph Connector for Google Chromebooks|1.2.0|2026-07-09|
|Service Graph Connector for Infoblox|1.6.0|2026-07-09|
|Service Graph Connector for Jamf|2.15.0|2026-07-09|
|Service Graph Connector for Meraki Telco SDWAN|3.0.5|2026-08-07|
|Service Graph Connector for Microsoft Azure|1.17.0|2026-06-16|
|Service Graph Connector for Microsoft Defender Endpoint|1.3.0|2026-07-09|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Excel|5.0.0|2026-11-05|
|Service Graph Connector for Microsoft Excel|5.0.0|2026-11-05|
|Service Graph Connector for Microsoft Intune|2.9.0|2026-07-09|
|Service Graph Connector for Microsoft SCCM|3.9.0|2026-07-09|
|Service Graph Connector for Netskope|2.2.1|2026-06-16|
|Service Graph Connector for NOKIA Altiplano|3.0.8|2026-08-07|
|Service Graph Connector for NOKIA NSP|1.2.1|2025-12-11|
|Service Graph Connector for NOKIA NSP|1.2.1|2025-12-11|
|Service Graph Connector for NOKIA NSP|1.2.1|2025-12-11|
|Service Graph Connector for Observability - AppDynamics|1.7.0|2026-07-09|
|Service Graph Connector for Observability - Datadog|1.5.0|2026-07-09|
|Service Graph Connector for Observability - Dynatrace|1.15.0|2026-06-16|
|Service Graph Connector for Observability - Dynatrace SaaS|1.1.4|2026-08-12|
|Service Graph Connector for Observability - New Relic|1.5.0|2026-07-09|
|Service Graph Connector for OpenTelemetry|1.4.1|2024-05-09|
|Service Graph Connector for Qualys|2.1.0|2026-06-16|
|Service Graph Connector for Rapid7|2.3.0|2026-06-16|
|Service Graph Connector for SentinelOne|2.1.0|2026-06-16|
|Service Graph Connector for ServiceNow OT Discovery|1.0.4|2026-03-12|
|Service Graph Connector for SolarWinds|2.6.1|2026-07-09|
|Service Graph Connector for Splunk|4.2.0|2026-06-16|
|Service Graph Connector for Tanium|1.9.0|2026-07-09|
|Service Graph Connector for Trellix|1.1.0|2026-07-09|
|Service Graph Connector for VeloCloud Telco SDWAN|3.0.6|2026-08-07|
|Service Graph Connector for VMware Workspace ONE UEM|1.9.1|2026-07-09|
|Service Graph Connector Licensing|1.0.0|2022-05-05|
|Service Graph Connector Support Tools|1.0.0|2024-02-01|
|Service Graph Experience|1.0.3|2026-11-19|
|Service Graph Workspace - Content|1.0.0|2026-03-12|
|Service Level Management Experience for Workspace|9.4.2|2026-09-10|
|Service Level Objective Management for Service Operations Workspace|2.1.0|2026-08-07|
|Service Mapping Plus|1.23.2|2026-08-07|
|Service Observability|1.15.6|2026-08-07|
|Service Observability UI|1.15.6|2026-08-07|
|Service Operations Workspace Admin Center|9.4.2|2026-09-10|
|Service Operations Workspace Alert Automation|25.18.3|2026-09-10|
|Service Operations Workspace Alert Automation API|25.18.2|2026-09-10|
|Service Operations Workspace Alert Automation UI|25.18.1|2026-09-10|
|Service Operations Workspace Alert Mngmt|27.4.7|2026-09-10|
|Service Operations Workspace Core|9.4.2|2026-09-10|
|Service Operations Workspace Express List|27.5.6|2026-09-10|
|Service Operations Workspace Express List App|27.3.3|2026-09-10|
|Service Operations Workspace Integrations launchpad|27.3.5|2026-09-10|
|Service Operations Workspace Integrations launchpad UI|27.3.2|2026-09-10|
|Service Operations Workspace ITOM Apps|27.2.24|2026-09-10|
|Service Operations Workspace ITSM Admin Center|9.4.2|2026-09-10|
|Service Operations Workspace ITSM Advanced Applications|9.4.2|2026-09-10|
|Service Operations Workspace ITSM Applications|9.4.2|2026-09-10|
|Service Operations Workspace ITSM Common|9.4.2|2026-09-10|
|Service Operations Workspace Link View|27.1.1|2026-06-16|
|Service Operations Workspace Log Analytics|26.7.2|2026-08-07|
|Service Operations Workspace Metric Explorer|27.1.1|2026-06-16|
|Service Operations Workspace Metric Explorer APIs|23.4.0|2025-07-31|
|Service Operations Workspace Service Dashboard|27.4.5|2026-09-10|
|Service Operations Workspace Service Map Monitoring|26.5.0|2025-07-31|
|Service Operations Workspace Service Reliability Management \(SRM\) Common|7.1.2|2026-09-10|
|Service Operations Workspace Supervisor Dashboard|1.3.7|2026-09-10|
|Service Operations Workspace UI Components|27.4.5|2026-09-10|
|Service Organization|2.10.1|2026-09-10|
|Service Reliability Management|7.1.1|2026-08-07|
|Service Request Criteria|3.2.1|2026-09-10|
|Service Request Management App Template|29.2.6|2026-08-07|
|Service Request Playbook|3.12.0|2026-06-16|
|Service Test Management|8.0.2|2026-08-07|
|ServiceNow Add-Ins for Microsoft Office|7.5.1|2026-07-09|
|ServiceNow AI Lens|8.2.1|2026-11-05|
|ServiceNow AI Lens Core|8.2.1|2026-11-05|
|ServiceNow Application Repository|2.0.2|2026-07-09|
|ServiceNow Arc|1.1.2|2026-11-05|
|ServiceNow Benchmarks|5.1.2|2026-06-16|
|ServiceNow Data Catalog|2.0.5|2026-09-24|
|ServiceNow Data Catalog Graph Explorer|2.0.3|2026-09-24|
|ServiceNow Document Designer with Word|23.0.3|2026-09-10|
|ServiceNow EmployeeWorks Web App Base|2.5.4|2026-11-19|
|ServiceNow Enterprise Asset Management|11.0.0|2026-09-10|
|ServiceNow IDE|5.1.1|2026-10-08|
|ServiceNow IDE Instance Scan extension|1.0.4|2026-03-12|
|ServiceNow ITOM/OT SU Licensing|3.14.0|2026-08-07|
|ServiceNow Kafka Consumer|1.0.1|2023-04-06|
|ServiceNow MCP Registry|1.1.0|2026-08-07|
|ServiceNow Otto Agents for requestor|3.7.9|2026-10-08|
|ServiceNow Otto AI Agents|9.2.3|2026-12-03|
|ServiceNow Otto AI web agent|34.0.3|2026-10-08|
|ServiceNow Otto Chat Integration \(built on Moveworks\)|1.1.0|2026-08-07|
|ServiceNow Otto context menu|3.11.3|2026-11-05|
|ServiceNow Otto Conversational Data Collection|10.2.41|2026-11-05|
|ServiceNow Otto for Accounts Payable Operations \(APO\)|9.0.0|2026-09-10|
|ServiceNow Otto for Advanced Approval Management|1.3.0|2026-10-08|
|ServiceNow Otto for AI Control Tower|26.0.2|2026-11-05|
|ServiceNow Otto for AI Search|18.1.2|2026-10-08|
|ServiceNow Otto for AIRC|23.1.1|2026-10-08|
|ServiceNow Otto for App Engine|30.2.1|2026-10-08|
|ServiceNow Otto for Automation Center|1.3.0|2026-08-07|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|ServiceNow Otto for Cloud Cost Management|1.1.1|2026-11-05|
|ServiceNow Otto for Code|28.5.32|2026-09-10|
|ServiceNow Otto for Collaborative Work Management \(CWM\)|7.1.0|2026-10-08|
|ServiceNow Otto for Configuration Management Database \(CMDB\)|4.5.1|2026-10-08|
|ServiceNow Otto for Contract Analysis|1.1.0|2026-10-08|
|ServiceNow Otto for Contract Management Pro|2.6.1|2026-10-08|
|ServiceNow Otto for Conversational Spokes|1.1.2|2026-08-07|
|ServiceNow Otto for Core Business Suite|3.3.2|2026-08-07|
|ServiceNow Otto for CPQ|1.1.8|2026-09-10|
|ServiceNow Otto for Creator|30.1.2|2026-10-08|
|ServiceNow Otto for CSM Complaint Case|2.3.3|2026-11-05|
|ServiceNow Otto for CSM Major Issue Management|1.3.1|2026-11-05|
|ServiceNow Otto for Customer Service Management \(CSM\)|17.0.2|2026-12-03|
|ServiceNow Otto for Digital End-user Experience \(DEX\)|5.3.0|2026-11-05|
|ServiceNow Otto for Document Voice|2.0.13|2026-11-05|
|ServiceNow Otto for Employee Center Pro|1.2.4|2026-08-07|
|ServiceNow Otto for Employee Experience|4.4.4|2026-11-19|
|ServiceNow Otto for Enterprise Architecture \(EA\)|7.6.1|2026-10-08|
|ServiceNow Otto for Enterprise Asset Management|2.0.1|2026-09-10|
|ServiceNow Otto for Error Framework|1.2.0|2026-09-10|
|ServiceNow Otto for Field Service Management|11.2.1|2026-11-05|
|ServiceNow Otto for Finance and Procurement|8.0.0|2026-09-10|
|ServiceNow Otto for Financial Services Operations \(FSO\)|5.2.0|2026-10-08|
|ServiceNow Otto for Financial Services Operations \(FSO\)|5.2.0|2026-10-08|
|ServiceNow Otto for Hardware Asset Management|5.2.1|2026-11-19|
|ServiceNow Otto for Health and Safety|1.6.2|2026-10-08|
|ServiceNow Otto for HR Service Delivery \(HRSD\)|13.6.4|2026-10-08|
|ServiceNow Otto for HRSD - Galileo Inside|2.3.7|2026-09-10|
|ServiceNow Otto for ICW|1.1.0|2026-08-07|
|ServiceNow Otto for Impact|7.0.6|2026-10-08|
|ServiceNow Otto for Integrated Risk Management|23.1.1|2026-10-08|
|ServiceNow Otto for Integration Hub|2.3.2|2026-08-07|
|ServiceNow Otto for IT Operations Management \(ITOM\)|2.10.0|2026-11-05|
|ServiceNow Otto for IT Service Management \(ITSM\)|18.1.1|2026-11-19|
|ServiceNow Otto for Knowledge Management|32.8.5|2026-11-05|
|ServiceNow Otto for Legal Service Delivery|1.9.7|2026-09-10|
|ServiceNow Otto for Lux Builder|1.0.14|2026-11-05|
|ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)|5.1.0|2026-10-08|
|ServiceNow Otto for Operational Sustainability|23.1.2|2026-10-08|
|ServiceNow Otto for Opportunity Management|1.2.4|2026-10-08|
|ServiceNow Otto for Order Management|2.4.1|2026-10-08|
|ServiceNow Otto for OT Service Management|3.1.6|2026-11-05|
|ServiceNow Otto for Platform|13.3.0|2026-11-19|
|ServiceNow Otto for Platform Advanced|3.3.0|2026-11-19|
|ServiceNow Otto for Platform Foundation|3.3.0|2026-11-19|
|ServiceNow Otto for Platform Prime|3.3.0|2026-11-19|
|ServiceNow Otto for Privacy Management|23.1.1|2026-10-08|
|ServiceNow Otto for Process Mining|4.1.5|2026-09-10|
|ServiceNow Otto for Public Sector Digital Services \(PSDS\)|2.6.1|2026-10-08|
|ServiceNow Otto for Purchase Order Management \(POM\)|1.4.1|2026-09-10|
|ServiceNow Otto for Retail Service Management|2.0.0|2026-09-10|
|ServiceNow Otto for RPA Hub|5.1.1|2026-08-07|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|ServiceNow Otto for Sales Automation|1.2.2|2026-10-08|
|ServiceNow Otto for Security Incident Response \(SIR\)|6.6.1|2026-10-08|
|ServiceNow Otto for Security Incident Response Integration Toolkit|1.2.5|2026-08-07|
|ServiceNow Otto for Service Exchange|1.1.12|2026-08-13|
|ServiceNow Otto for Service Quality|2.3.2|2026-10-08|
|ServiceNow Otto for Setup|6.2.2|2026-11-19|
|ServiceNow Otto for Setup Core|5.2.2|2026-11-19|
|ServiceNow Otto for Smart Assessment Engine|23.1.1|2026-10-08|
|ServiceNow Otto for Software Asset Management \(SAM\)|13.0.0|2026-11-05|
|ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)|11.0.2|2026-11-05|
|ServiceNow Otto for Spoke Generation|2.0.1|2026-08-07|
|ServiceNow Otto for Strategic Portfolio Management|9.13.0|2026-11-05|
|ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)|9.0.1|2026-09-10|
|ServiceNow Otto for Talent|1.9.3|2026-10-08|
|ServiceNow Otto for Talent|1.9.3|2026-10-08|
|ServiceNow Otto for Telecommunications Service Management|2.5.2|2026-11-05|
|ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)|6.0.17|2026-10-08|
|ServiceNow Otto for Third-Party Risk Management|23.1.1|2026-10-08|
|ServiceNow Otto for Threat Intelligence Security Center|2.6.1|2026-09-10|
|ServiceNow Otto for Unified Security Exposure Management|6.0.0|2026-10-08|
|ServiceNow Otto for Vault|3.1.2|2026-10-08|
|ServiceNow Otto for Virtual Agent|25.0.5|2026-11-19|
|ServiceNow Otto for Virtual Agent Configurations|20.0.2|2026-11-19|
|ServiceNow Otto for Voice Agents|6.3.3|2026-12-10|
|ServiceNow Otto for WDF|2.3.4|2026-08-07|
|ServiceNow Otto for Workplace Service Delivery \(WSD\)|1.1.20|2026-08-07|
|ServiceNow Otto for Wrap Up|1.0.4|2026-08-07|
|ServiceNow Otto for Zero Copy Connector|2.0.6|2026-08-07|
|ServiceNow Otto in Document Management|4.0.11|2026-09-18|
|ServiceNow Otto Search Enabler|1.2.8|2026-08-07|
|ServiceNow Remote Instance Spoke|2.3.2|2026-09-10|
|ServiceNow Studio|30.1.3|2026-10-08|
|ServiceNow Studio for App Engine|29.2.7|2026-08-07|
|ServiceNow Voice|5.0.4|2026-08-07|
|ServiceNow Voice for HR Service Delivery \(HRSD\)|1.0.5|2025-12-11|
|ServiceNow Voice for ITSM|4.1.1|2025-12-11|
|ServiceNow Voice UI components|3.8.4|2026-08-07|
|Setup Hub|4.2.2|2026-11-19|
|Setup Hub Common|6.2.2|2026-11-19|
|Setup Hub Config|6.2.2|2026-11-19|
|Setup Hub Content|6.2.2|2026-11-19|
|SGC Central|2.7.9|2026-10-08|
|Shared Library for Talent Development|2.5.0|2026-06-16|
|Shift Handover Application|2.1.0|2026-09-10|
|Shift Planning|7.1.1|2026-07-09|
|Shift Planning for Configurable Workspace|3.9.0|2026-07-09|
|Shift Scheduling for Field Service|7.1.2|2026-06-16|
|Shodan Exploit Integration for Security Operations|10.7.0|2022-11-03|
|Shopping Hub|12.0.2|2026-09-10|
|Shopping Hub Mobile|8.0.4|2026-08-07|
|Site Mapping for Field Service Management|2.2.1|2026-09-10|
|Site Reliability Metrics|2.1.7|2023-11-02|
|Site Reliability Metrics UX|2.1.7|2023-11-02|
|Site Reliability Operations|14.2.3|2024-05-09|
|Sitemap Generator|1.3.0|2025-12-11|
|Skill Review Management|1.6.1|2025-12-11|
|Skill Review Management|1.6.1|2025-12-11|
|Skill Review Management|1.6.1|2025-12-11|
|Skill Review Management|1.6.1|2025-12-11|
|Skill Review Management|1.6.1|2025-12-11|
|Skill Review Management|1.6.1|2025-12-11|
|Skill Rule|1.0.4|2026-09-24|
|Skills foundation|10.1.0|2026-06-16|
|Skills Industry Data|2.2.0|2026-06-16|
|Skills Workspace|6.1.1|2026-06-16|
|Slack Activities for PAD|1.0.3|2023-01-12|
|Slack Chat Connector for Security Incident Management|1.0.2|2026-06-16|
|Slack Spoke|1.9.3|2026-08-07|
|SLO - Foundation|2.0.2|2026-09-10|
|SLO - Foundation|2.0.2|2026-09-10|
|SLO - Prime|2.0.0|2026-09-10|
|SLO - Prime|2.0.0|2026-09-10|
|Smart Assessment Collaboration|22.3.0|2026-06-16|
|Smart Assessment Collaboration|22.3.0|2026-06-16|
|Smart Assessment Collaboration|22.3.0|2026-06-16|
|Smart Assessment Core|23.0.2|2026-09-10|
|Smart Assessment for Field Service Questionnaire|3.3.5|2026-09-10|
|Smart Assessment for Mobile|3.2.3|2026-09-10|
|Smart Assessment Migration tools|23.0.3|2026-09-10|
|SmartRecruiters Spoke|1.0.0|2021-11-18|
|Smartsheet Spoke|2.7.0|2026-06-16|
|sn-4q-bubble|23.2.3|2026-06-16|
|sn-actionable-insights|1.2.1|2026-08-07|
|sn-apm-diagram-builder|3.7.0|2026-06-16|
|sn-app-analytics-center|9.1.4|2026-11-23|
|sn-app-analytics-workflow-kpi|9.1.2|2026-11-23|
|sn-app-analytics-workflow-source|9.1.2|2026-11-23|
|sn-app-kpi-details|9.1.2|2026-11-23|
|sn-app-par-components-chart-drilldown-configuration|9.1.2|2026-11-23|
|sn-app-par-components-component-builder|9.1.2|2026-11-23|
|sn-app-par-components-config-panel|9.1.2|2026-11-23|
|sn-app-par-components-config-panel-section-message|9.1.2|2026-11-23|
|sn-app-par-components-create-dashboard-modal|9.1.2|2026-11-23|
|sn-app-par-components-create-indicator-modal|9.1.2|2026-11-23|
|sn-app-par-components-dashboard-categories|9.1.2|2026-11-23|
|sn-app-par-components-data-visualization-wrapper|9.1.2|2026-11-23|
|sn-app-par-components-divider|9.1.2|2026-11-23|
|sn-app-par-components-dynamic-renderer|9.1.2|2026-11-23|
|sn-app-par-components-export-email-composer|9.1.2|2026-11-23|
|sn-app-par-components-export-modal|9.1.2|2026-11-23|
|sn-app-par-components-info-content|9.1.2|2026-11-23|
|sn-app-par-components-info-panel|9.1.2|2026-11-23|
|sn-app-par-components-insights-panel|9.1.2|2026-11-23|
|sn-app-par-components-library-recommendation-widgets|9.1.2|2026-11-23|
|sn-app-par-components-saved-data-visualization|9.1.2|2026-11-23|
|sn-app-par-components-scheduled-export|9.1.2|2026-11-23|
|sn-app-par-components-share-dialog|9.1.2|2026-11-23|
|sn-app-par-components-share-info|9.1.2|2026-11-23|
|sn-app-par-nacm-component|9.1.2|2026-11-23|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|sn-chart-renderer|30.1.2|2026-09-10|
|sn-circuit-map|6.2.0|2026-07-09|
|sn-cmdb-nlq-search|2.3.3|2024-11-07|
|sn-component-account-hierarchy|29.1.6|2026-09-24|
|sn-component-guidance-experience|42.0.2|2026-09-10|
|sn-component-guidance-experience|42.0.2|2026-09-10|
|sn-component-workspace-ribbon|30.0.7|2026-09-24|
|sn-component-workspace-shn|29.1.6|2026-09-24|
|sn-csm-custom-activity-tile|4.5.6|2026-09-10|
|sn-csm-custom-activity-tile|4.5.6|2026-09-10|
|sn-cwm-agile|2.2.1|2026-09-10|
|sn-dashboard|9.1.2|2026-11-23|
|sn-dashboards-view|30.1.2|2026-11-23|
|sn-docintel-iframe|1.0.4|2024-02-01|
|sn-docs|7.9.1|2026-09-10|
|sn-experiment-ui|1.1.20|2026-10-08|
|sn-formula-kit|1.2.2|2026-09-10|
|sn-fsm-components|30.1.1|2026-08-07|
|sn-guided-action-experience|42.0.0|2026-06-16|
|sn-guided-action-experience|42.0.0|2026-06-16|
|sn-guided-action-experience|42.0.0|2026-06-16|
|sn-guided-action-experience|42.0.0|2026-06-16|
|sn-guided-action-experience|42.0.0|2026-06-16|
|sn-guided-action-playbook-card|35.0.0|2026-06-16|
|sn-guided-action-playbook-card|35.0.0|2026-06-16|
|sn-hla-admin-experience|1.0.17|2026-08-07|
|sn-hr-casecard|1.3.2|2025-12-11|
|sn-ia-summary-card|1.1.0|2026-08-07|
|sn-itom-ui-internal|27.6.6|2026-09-10|
|sn-multipivot|30.1.2|2026-09-10|
|sn-next-best-action-list|41.0.4|2026-09-10|
|sn-next-best-action-list|41.0.4|2026-09-10|
|sn-next-best-action-list|41.0.4|2026-09-10|
|sn-nlq-analytics|30.1.2|2026-11-23|
|sn-nlq-query-input|30.2.3|2026-11-23|
|sn-par-analytics-list|30.1.2|2026-09-10|
|sn-par-forecast-config|30.1.2|2026-09-10|
|sn-par-multipivot-extension|30.1.2|2026-09-10|
|sn-quick-filter-popover|24.3.1|2026-05-05|
|sn-rack|6.2.0|2026-07-09|
|sn-reusable-impact-framework|22.3.2|2026-06-16|
|sn-reusable-impact-framework|22.3.2|2026-06-16|
|sn-reusable-impact-framework|22.3.2|2026-06-16|
|sn-scorecard-list|30.1.2|2026-09-10|
|sn-smart-assessment-connected|23.0.4|2026-09-10|
|sn-smart-assessment-designer|23.0.5|2026-09-10|
|sn-task-planner|22.16.1|2026-10-08|
|sn-timer|2.1.0|2026-05-05|
|sn-topology-map|6.2.0|2026-07-09|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-uxf-formula-parser|29.1.0|2026-03-12|
|sn-viz-designer|9.1.2|2026-11-23|
|sn-wdf-tokenization|3.1.9|2026-10-08|
|Snowflake Spoke|1.0.3|2025-09-10|
|Social Benefits Playbook|2.16.1|2026-08-07|
|Software Asset Management|5.1.3|2026-11-05|
|Software Asset Management AI Advanced|2.8.0|2026-11-05|
|Software Asset Management AI Prime|2.8.0|2026-11-05|
|Software Asset Management for CPE support|1.0.0|2022-08-04|
|Software Asset Management integration with Salesforce CRM|2.0.6|2026-06-16|
|Software Asset Management integration with Salesforce Marketing Cloud|1.2.10|2026-06-16|
|Software Asset Management integration with SAP S4Hana Cloud|1.0.2|2025-03-12|
|Software Asset Management integration with SuccessFactors|1.0.1|2024-07-11|
|Software Asset Management integration with Tableau|1.0.1|2024-08-01|
|Software Asset Management integration with Workday|1.0.20|2026-08-07|
|SOM - Advanced|1.0.1|2026-04-09|
|SOM - Prime|1.0.1|2026-04-09|
|SOM for Manufacturing Advanced|4.0.0|2026-10-08|
|SOM for Manufacturing Advanced|4.0.0|2026-10-08|
|SOM for Manufacturing Prime|4.0.0|2026-10-08|
|SOM for Manufacturing Prime|4.0.0|2026-10-08|
|Source-to-Pay Common Architecture|25.0.0|2026-09-10|
|Source-to-Pay Integration Framework|18.0.3|2026-09-10|
|Source-to-Pay Operations with Contract Management Pro|2.0.1|2025-05-01|
|Source-to-Pay Workspace|21.0.0|2026-09-10|
|Sourcing and Procurement Operations Integration with Ariba|1.0.1|2026-06-16|
|Sourcing and Procurement Operations Integration with Coupa|1.1.0|2026-06-16|
|Sourcing and Procurement operations integration with Oracle|1.1.0|2025-12-11|
|Sourcing and Procurement operations integration with Oracle Financial Cloud|1.0.0|2026-06-16|
|Sourcing and Procurement Operations Integration with SAP|3.0.0|2026-06-16|
|Sourcing and Purchasing Automation|11.7.0|2026-09-10|
|Sourcing Pipeline Management|5.0.4|2026-08-07|
|SOW Funnel Highchart Component|28.3.1|2026-03-12|
|Special Handling Instruction|27.0.1|2026-09-24|
|Spend and Savings Management|5.1.0|2026-09-10|
|Splunk Enterprise Event Ingestion for Security Operations|11.6.4|2026-06-16|
|Splunk ES Integration for Security Operations|12.5.1|2026-06-16|
|Splunk Search Integration for Security Operations|10.5.0|2025-07-31|
|SPM Benchmarking|1.0.0|2022-11-03|
|SPM Common UI Component|4.1.1|2026-09-10|
|SPM Enterprise-Wide Deployment|1.1.1|2026-11-19|
|SPM Planning Attributes Core|1.19.2|2026-11-05|
|SPM Retail|2.0.1|2026-07-09|
|SPM Team Member|1.0.0|2026-04-09|
|SPO - Foundation|2.0.2|2026-11-05|
|SPO - Prime|2.0.2|2026-11-05|
|Spoke Generator|5.0.0|2026-08-07|
|SPW Jira Integrations|1.2.0|2026-07-09|
|Standard ticket page summarization|1.3.3|2026-08-07|
|Status Report UI Component for MSIM Workspace|1.0.6|2026-06-16|
|Strategic Planning|4.20.0|2026-11-05|
|Strategic Portfolio Management - Advanced|1.3.2|2026-11-05|
|Strategic Portfolio Management - Prime|1.2.3|2026-11-05|
|Strategic Portfolio Management for Telecom Project Templates|2.2.1|2026-08-07|
|Strategic Spend Tracking for PPM|1.3.0|2026-06-16|
|Stream Connect Designer|6.0.7|2026-09-10|
|Subscription Management v2|6.6.1|2026-11-05|
|Success Dashboard Common|5.1.2|2026-06-16|
|Success Dashboard Core|9.1.2|2026-06-16|
|SuccessFactors Learning Spoke|1.1.1|2026-09-10|
|SuccessFactors Spoke|4.11.1|2026-08-07|
|Summarization for Order Management|2.2.4|2026-09-10|
|SumTotal Spoke|1.1.0|2023-03-02|
|Supplier Case Management|12.0.0|2026-09-10|
|Supplier Collaboration Portal|12.0.0|2026-09-10|
|Supplier Common Architecture|12.0.0|2026-09-10|
|Supplier Lifecycle Operations Integration with Coupa|2.2.0|2026-06-16|
|Supplier Lifecycle Operations Integration with Oracle|1.2.1|2025-12-11|
|Supplier Lifecycle Operations Integration with Oracle Financial Cloud|1.0.1|2026-03-12|
|Supplier Lifecycle Operations Integration with SAP|3.0.10|2025-12-11|
|Supplier Lifecycle Operations Integration with SAP Ariba|2.0.0|2026-06-16|
|Supplier Operations|8.0.0|2026-09-10|
|Supplier Operations|8.0.0|2026-09-10|
|Supplier Payment Optimization|7.0.0|2026-09-10|
|Supplier Payment Optimization|7.0.0|2026-09-10|
|Supplier Relationship and Performance Management|11.0.0|2026-09-10|
|Supplier Relationship and Performance Management|11.0.0|2026-09-10|
|SurveyMonkey Spoke|2.0.6|2024-08-01|
|Surveys for mobile|1.0.3|2026-03-12|
|Sustainable IT|22.3.0|2026-06-16|
|Synthetic Monitoring|1.8.0|2026-08-07|
|System Events and Jobs Dashboard|3.1.5|2026-03-12|
|Tableau Spoke|1.0.2|2024-08-01|
|Tag Based Alert Clustering Engine|18.24.16|2026-09-10|
|Tag Governance|1.10.0|2026-06-16|
|Talent Development Core|5.7.1|2026-09-10|
|Talent feedback|1.4.1|2026-08-07|
|Talent profile|7.0.1|2026-07-09|
|Targeted Communications|30.4.1|2026-09-10|
|Task activity timeline|25.4.0|2025-12-11|
|Task activity timeline|25.4.0|2025-12-11|
|Task activity timeline|25.4.0|2025-12-11|
|Task activity timeline|25.4.0|2025-12-11|
|Task Communications Management UI Components for Configurable Workspaces|9.4.3|2026-09-10|
|Task Grouping|30.0.12|2026-09-10|
|Task Intelligence Admin Console|5.4.0|2026-07-09|
|Task Intelligence for Customer Service|25.4.0|2025-12-11|
|Task Intelligence for ITSM|8.2.1|2025-12-11|
|Task Mining Core|4.1.8|2026-08-07|
|Task Mining Workspace Components|4.1.4|2026-08-07|
|Task Organizer UI Component for Major Security Incident Management Workspace|1.2.2|2026-04-09|
|Task Plan Template AI Agents|2.0.1|2026-09-10|
|Task Plan Templates|5.0.0|2026-09-10|
|Task Quality Review Management|29.1.1|2026-03-12|
|Task SLA cards|26.0.0|2026-03-12|
|Task SLA cards|26.0.0|2026-03-12|
|Tasks for mobile|27.2.0|2026-06-16|
|Tasks for mobile|27.2.0|2026-06-16|
|Tasks for mobile|27.2.0|2026-06-16|
|Tasks for mobile|27.2.0|2026-06-16|
|Tasks for mobile|27.2.0|2026-06-16|
|Tasks for mobile|27.2.0|2026-06-16|
|Tax Engine Integration with Vertex|1.1.3|2026-08-07|
|Team Contacts App Template|29.2.6|2026-08-07|
|Team Management for Field Service|7.1.0|2026-06-16|
|Team Performance|202607.1.0|2026-07-09|
|Technician driven sales with Field Service|29.1.2|2026-03-12|
|Technology Advanced|1.0.14|2026-10-08|
|Technology Core|4.2.5|2026-08-07|
|Technology Core|4.2.5|2026-08-07|
|Technology Foundation|1.0.17|2026-10-08|
|Technology Portfolio Management|1.12.1|2026-09-10|
|Technology Prime|1.0.14|2026-10-08|
|Telecom Core|6.6.8|2026-12-08|
|Telecom Discovery Patterns|3.0.9|2026-08-07|
|Telecom Service Operations Core|3.0.8|2026-08-07|
|Telecommunication Open APIs|7.4.0|2026-08-07|
|Telecommunications Advanced|2.5.2|2026-11-05|
|Telecommunications Alarm Management Open API|8.4.0|2026-08-07|
|Telecommunications Customer 360|3.0.4|2026-08-07|
|Telecommunications Foundation|2.5.2|2026-11-05|
|Telecommunications Prime|2.5.2|2026-11-05|
|Telecommunications, Media and Technology - Advanced|1.0.13|2026-10-08|
|Telecommunications, Media and Technology - Foundation|1.0.15|2026-10-08|
|Telecommunications, Media and Technology - Prime|1.0.15|2026-10-08|
|telemetry-data-connector|2.1.0|2026-08-07|
|Territory Planning|30.1.3|2026-07-09|
|Theme Builder|7.1.3|2026-08-13|
|Theme Builder AI|1.1.0|2026-05-05|
|Third-party Risk Due Diligence|23.0.5|2026-09-10|
|Third-party Risk Management|23.0.7|2026-09-10|
|Third-party Risk Management Advanced|23.1.0|2026-10-08|
|Third-party Risk Management Prime|23.1.0|2026-11-05|
|Third-party Risk Management Professional Plus|23.1.0|2026-10-08|
|Threat and alert data feeds for Crisis Management|12.1.1|2026-10-08|
|Threat Intelligence|13.4.6|2026-08-07|
|Threat Intelligence Security Center - Advanced|3.3.1|2026-09-10|
|Threat Intelligence Security Center for Security Operations|4.8.1|2026-09-10|
|Threat Intelligence Security Center integration with CrowdStrike Falcon EDR|3.0.1|2025-04-03|
|Threat Intelligence Security Center integration with CrowdStrike Intelligence|3.0.4|2025-03-12|
|Threat Intelligence Security Center integration with Elasticsearch|3.0.4|2025-05-01|
|Threat Intelligence Security Center integration with Have I Been Pwned|2.1.0|2026-06-16|
|Threat Intelligence Security Center integration with Microsoft Defender for Endpoint|1.0.4|2025-06-05|
|Threat Intelligence Security Center Integration with Palo Alto Networks NGFW|2.0.1|2025-03-12|
|Threat Intelligence Security Center integration with Shodan|1.1.0|2026-06-16|
|Threat Intelligence Security Center integration with Splunk Search|3.0.5|2025-03-12|
|Threat Intelligence Security Center integration with VirusTotal|3.0.3|2025-03-12|
|Threat Intelligence Security Center integration with WHOIS|5.1.0|2026-06-16|
|Threat Intelligence Support Common|13.8.0|2026-09-10|
|Threat Intelligence Support Common UI Components|1.1.5|2026-03-12|
|Tier 2 Data Offload Terms and Conditions|1.0.0|2024-06-06|
|Time Off Request App Template|29.2.6|2026-08-07|
|Timeline component|29.0.1|2026-06-16|
|TNI - Advanced|2.3.0|2026-09-10|
|TNI - Advanced|2.3.0|2026-09-10|
|TNI - Advanced|2.3.0|2026-09-10|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|Total Cost of Ownership|1.1.0|2026-06-16|
|Touchpoint Meeting|3.2.5|2026-08-07|
|Touchpoint Meeting|3.2.5|2026-08-07|
|Transporter|2.3.29|2026-08-07|
|Trello Spoke|1.5.1|2026-08-07|
|Triggers|30.0.5|2026-09-10|
|TSOM - Advanced|3.0.5|2026-10-08|
|TSOM - Advanced|3.0.5|2026-10-08|
|TSOM - Prime|3.0.5|2026-10-08|
|TSOM - Prime|3.0.5|2026-10-08|
|TSOM Event Management Connectors|3.0.6|2026-08-07|
|TSOM Event Management Core|3.0.5|2026-08-07|
|Twilio Spoke|1.2.0|2023-02-02|
|UCF Spoke|1.1.0|2023-05-04|
|Udemy Spoke|1.0.2|2022-12-01|
|UI Builder|30.1.12|2026-11-05|
|UI Components for Customer Portals|5.1.0|2026-09-10|
|UI Components of Collaboration for Configurable Workspaces|9.4.2|2026-09-10|
|UI Generation|30.0.6|2026-10-08|
|UI shared library|1.6.3|2026-08-07|
|UiPath Spoke|2.6.0|2026-06-16|
|UKG Spoke|3.6.1|2026-07-09|
|Unified Content Management|23.0.5|2026-09-10|
|Unified Developer Core|30.1.2|2026-10-08|
|Unified Security Exposure Management|31.3.1|2026-09-10|
|Unified Security Exposure Management \(USEM\) - Advanced|2.3.0|2026-10-08|
|Unified Security Exposure Management \(USEM\) - Foundation|2.3.0|2026-10-08|
|Unified Security Exposure Management \(USEM\) - Prime|2.3.0|2026-10-08|
|Universal MCP Client|1.1.3|2026-10-08|
|Universal Request for Source-to-Pay Operations|1.2.2|2026-06-16|
|Universal Request integration with Microsoft Teams|1.0.2|2022-12-01|
|Universal Task|2.8.0|2026-06-16|
|Usage Insight Data Export|1.0.1|2026-07-09|
|Usage Insights Application|6.4.2|2026-09-10|
|Usage Insights Commons|6.4.2|2026-09-10|
|Usage Insights Commons Connected|6.4.2|2026-09-10|
|Usage Insights Funnel|6.3.14|2026-09-24|
|Usage Insights Funnel Core|6.4.2|2026-09-10|
|Usage Insights in Data Visualizations|6.4.2|2026-09-10|
|Usage Insights Pages|6.4.2|2026-09-10|
|Usage Insights Query Builder|6.4.2|2026-09-10|
|Usage Insights Query Builder Core|6.4.2|2026-09-10|
|Usage Insights Request Manager|6.4.2|2026-09-10|
|User Experience Analytics API|3.1.2|2024-02-01|
|User Experience Redirection|1.0.2|2026-11-05|
|User Sense|1.1.13|2025-12-11|
|User Surveys|1.5.4|2025-12-11|
|User Surveys|1.5.4|2025-12-11|
|User Surveys|1.5.4|2025-12-11|
|User Surveys|1.5.4|2025-12-11|
|User Surveys|1.5.4|2025-12-11|
|User Surveys|1.5.4|2025-12-11|
|Utility Actions Spoke|1.4.1|2026-08-07|
|UX Commons|29.0.1|2026-06-16|
|Vaccination Status|1.25.1|2026-06-16|
|Value dashboard for AI Control Tower|8.0.1|2026-11-05|
|Value Engine|8.0.1|2026-11-05|
|Value stream artifacts|2.3.0|2026-06-16|
|Vault Console|3.1.2|2026-12-22|
|Vault Suite|1.1.1|2026-08-07|
|Vendor Management Mobile|1.3.0|2023-08-03|
|Vendor Manager Workspace|3.5.0|2024-11-07|
|Vendor Risk Management integration with EcoVadis|22.3.0|2026-06-16|
|Virtual Agent Adapter Common|6.2.8|2026-10-08|
|Virtual Agent Adapter Common|6.2.8|2026-10-08|
|Virtual Agent API|4.4.4|2026-11-05|
|Virtual Agent for PPM|1.0.1|2023-05-04|
|Virtual Agent for Source-to-Pay Operations|3.11.0|2025-07-31|
|Virtual Agent Topic Recommendations|4.5.9|2026-09-10|
|Virtual Agent Topic Recommendations|4.5.9|2026-09-10|
|Virtual Agent Topic Recommendations|4.5.9|2026-09-10|
|Virtual Machine Management for Virtual Agent|3.0.11|2023-08-03|
|Visibility Content|6.35.1|2026-11-24|
|Voice input for Now Assist|1.5.0|2026-07-09|
|Vonage Spoke|2.1.0|2026-06-16|
|Vulnerability Assignment Recommendations|1.0.0|2020-11-19|
|Vulnerability Crisis Management|1.0.1|2024-08-01|
|Vulnerability Exposure Assessment|30.9.1|2026-09-10|
|Vulnerability Response|30.9.2|2026-10-08|
|Vulnerability Response and Configuration Compliance for Containers|30.7.0|2026-08-07|
|Vulnerability Response Common|30.6.4|2026-10-08|
|Vulnerability Response Common Workspace|30.9.2|2026-10-08|
|Vulnerability Response Integration Framework|1.6.4|2026-09-10|
|Vulnerability Response Integration with Agile Management|1.2.3|2026-06-16|
|Vulnerability Response Integration with Atlassian Jira|1.1.4|2026-08-07|
|Vulnerability Response Integration with Black Duck|30.2.1|2026-06-16|
|Vulnerability Response Integration with CISA|30.2.7|2026-10-08|
|Vulnerability Response Integration with Claroty CTD|2.0.4|2025-07-31|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Vulnerability Response Integration with NVD|30.4.2|2026-08-07|
|Vulnerability Response Integration with Palo Alto Networks Prisma Cloud Compute|30.3.1|2026-06-16|
|Vulnerability Response Integration with Palo Alto Prisma Cloud|30.2.0|2026-06-16|
|Vulnerability Response Integration with Tenable|30.4.4|2026-08-07|
|Vulnerability Response Integration with Veracode|30.1.3|2026-06-16|
|Vulnerability Response Integration with Wiz|32.7.0|2026-08-07|
|Vulnerability Response Licensing and Usage|2.12.0|2026-09-10|
|Vulnerability Response Mobile|11.1.1|2023-05-04|
|Vulnerability Response Patch Orchestration|30.2.1|2026-04-09|
|Vulnerability Response Patch Orchestration with HCL Bigfix|1.3.0|2025-05-01|
|Vulnerability Response Patch Orchestration with Microsoft SCCM|2.3.9|2026-08-07|
|Vulnerability Solution Management|10.4.3|2022-12-01|
|Walk-up Experience for Service Operations Workspace|9.4.2|2026-09-10|
|Walk-Up for CSM|2.2.1|2026-08-07|
|WDF external systems|1.0.1|2026-07-09|
|WDF Unified Hub|1.1.0|2026-07-09|
|Web Components for Customers|6.0.2|2026-06-16|
|Web Components for Guest Embeddables|1.0.1|2026-05-05|
|Web Components Foundation|1.5.0|2026-08-07|
|Web embeddables core|6.3.0|2026-08-07|
|WebRTC Voice|1.0.7|2026-09-10|
|Webviews for mobile|36.2.8|2026-08-07|
|Whats New Framework Core|1.4.1|2026-09-10|
|WHOIS Integration for Security Operations|10.4.1|2026-06-16|
|Word Document Templates|1.10.4|2026-08-07|
|Work Item Integrations Common|1.15.0|2026-06-16|
|Work Progress Status for Agile Teams|1.0.4|2025-06-05|
|Work Progress Status for SAFe|1.0.5|2026-09-24|
|Work Scheduler for Workforce Optimization|3.3.2|2026-03-12|
|Work Scheduler for Workforce Optimization|3.3.2|2026-03-12|
|Work Scheduler for Workforce Optimization|3.3.2|2026-03-12|
|Workday Financials Spoke|2.2.0|2026-06-16|
|Workday HR Spoke|3.0.2|2026-08-07|
|Workday Learning Spoke|1.1.4|2024-04-04|
|Workflow Studio|30.0.7|2026-09-10|
|Workforce Optimization Common|1.11.0|2026-09-10|
|Workforce Optimization Configurable Workspace Core|1.14.0|2026-09-10|
|Workforce Optimization Configurable Workspace UI Components|4.6.5|2026-06-16|
|Workforce Optimization for CSM Configurable Workspace|5.0.2|2026-07-09|
|Workforce Optimization for Field Service|7.1.0|2026-06-16|
|Workforce Optimization for HR|1.1.2|2025-07-31|
|Workforce Optimization for ITSM Configurable Workspace|2.9.0|2026-05-05|
|Workforce Optimization for ITSM Configurable Workspace|2.9.0|2026-05-05|
|Workforce Optimization for ITSM Configurable Workspace|2.9.0|2026-05-05|
|Workforce Optimization integration with Microsoft Outlook|1.4.2|2026-07-09|
|Workfront Spoke|1.4.0|2026-06-16|
|Workplace Agent for mobile|1.4.5|2026-03-12|
|Workplace Calendar Synchronization|3.4.18|2026-12-08|
|Workplace Case Management|1.28.16|2026-09-10|
|Workplace Central|1.16.21|2026-09-10|
|Workplace Concierge|1.7.11|2026-07-09|
|Workplace Connectors|2.3.8|2026-08-07|
|Workplace Core|2.29.9|2026-10-08|
|Workplace from Facebook Spoke|4.2.1|2025-11-06|
|Workplace Indoor Map Component|1.1.1|2024-08-01|
|Workplace Indoor Mapping|1.18.9|2026-09-10|
|Workplace Lease Administration|1.8.9|2026-09-10|
|Workplace Maintenance Management|1.11.5|2026-07-09|
|Workplace Move Management|1.14.13|2026-09-10|
|Workplace PPE Inventory Management|1.18.2|2026-06-16|
|Workplace Reservation Management|3.6.6|2026-09-10|
|Workplace Reservations for Microsoft Outlook Add-in|1.12.2|2025-07-31|
|Workplace Service Delivery Enterprise|1.7.8|2026-07-09|
|Workplace Service Delivery for Mobile|1.17.5|2026-06-16|
|Workplace Service Delivery integration with Microsoft Places|1.2.8|2026-03-12|
|Workplace Service Delivery Professional|1.4.9|2026-07-09|
|Workplace Service Delivery Suite|2.17.12|2026-07-09|
|Workplace Services Kiosk|1.5.6|2026-07-09|
|Workplace Space Management|1.20.21|2026-09-10|
|Workplace Space Mapping|1.20.10|2026-09-10|
|Workplace Stack Plan|1.5.12|2026-06-16|
|Workplace Visitor Management|1.19.23|2026-11-05|
|Workspace App Shell|29.2.0|2026-06-16|
|Workspace Builder for App Engine|28.2.0|2025-12-11|
|Workspace Inspector|20.1.1|2025-05-01|
|Workspace navigation and experience demo|27.1.2|2026-06-16|
|Wrike Spoke|1.3.0|2025-09-10|
|WSD - Advanced|1.0.2|2026-06-16|
|WSD - Foundation|1.0.2|2026-06-16|
|WSD - Prime|1.0.2|2026-06-16|
|X Spoke|2.4.0|2026-06-16|
|YouTube Spoke|1.0.5|2025-07-10|
|Zendesk Spoke|1.9.0|2026-06-16|
|Zero Copy Connector for ERP|10.6.0|2026-09-10|
|Zero Copy Connector Hub|3.2.2|2026-08-07|
|Zero Copy Connectors|3.1.0|2026-04-09|
|Zero Copy Connectors Primary|2.3.0|2026-08-07|
|Zero Touch Service Desk|3.4.8|2026-11-19|
|Zoom extension for Omnichannel Callback|1.3.7|2026-03-12|
|Zoom Spoke|4.8.1|2026-08-07|

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/available-versions.md)

