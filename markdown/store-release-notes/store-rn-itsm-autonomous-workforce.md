---
title: ITSM Autonomous Workforce release notes
description: Version history for the ServiceNow ITSM Autonomous Workforce application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-itsm-autonomous-workforce.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 8
breadcrumb: [ServiceNow Store - IT Service Management version history release notes, ServiceNow Store version history release notes]
---

# ITSM Autonomous Workforce release notes

Version history for the ServiceNow® ITSM Autonomous Workforce application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 1.4.0 - December 2026**
    -   New:
        -   Requesters get a link to a pre-filled catalog request draft and confirm its details before the AI Specialist submits it.
        -   Service Desk Agents find every catalog request the AI Specialist submits linked to its incident.
        -   Service Desk Managers can open the catalog Q&amp;A records behind the Catalog tab counts and Requests submitted chart on the dashboard.
        -   AI Admins can add custom choice and reference fields to predicted incident fields, and insert the customer's last name in response templates.
        -   AI Admins can turn on cleaning of email and chat noise from incident text used as context.
        -   AI Admins get a health diagnostics page in the new IT Service Desk AI Specialist menu.
    -   Changed:
        -   AI Admins configure the AI Specialist on a redesigned Profile and Settings experience, and turn its agents on through the worker, as they ship inactive.
        -   AI Admins can no longer edit the out-of-box worker template, feature properties, or search profile, and see renamed catalog templates and L1 ITSD AIS in place of ZTSD.
        -   Service Desk Agents receive the proposed solution as a work note when it cites a source the requester cannot open.
        -   Requesters see a note in their language that the response was AI-generated on dynamic response mode comments, and Service Desk Agents see it on notes.
        -   Requesters get more catalog variables filled in correctly, and see them in dynamic response mode comments.
    -   Fixed:
        -   Incident numbers with eight or more digits or a custom prefix stopped the AI Specialist.
        -   Comments from non-callers resumed work, and follow-up comments ignored the escalate on follow-up setting.
        -   Handed-off incidents could stay In Progress or assigned to the AI Specialist, so Advanced Work Assignment did not offer them to agents.
        -   Escalations lacked a work note of follow-up questions when requests for more information were off.
        -   Any child catalog request resolved the incident, ignoring the state mapping, as did the Autoresolve Incidents job.
        -   A positive reply on a canceled or closed incident closed it as resolved by the AI Specialist.
        -   Comments and work notes in other languages were partly in English, and Japanese requesters were greeted by first name.
        -   The AI Specialist could cite outdated articles or sources outside its search profile.
        -   References were missing from, or ran together in, requester comments, and line breaks between steps disappeared.
        -   Close notes and reassignment comments could include links or text not meant for the requester.
        -   The Catalog Agent could act on items the requester could not access, or record the AI Specialist as the requester.
        -   A new caller comment could duplicate a catalog request, submission could fail, cart cleanup deleted legitimate items, and catalog links ignored the reference portal.
        -   The Draft AI specialist response action appeared on incidents with no draft.
        -   Work notes showed masked tokens for email addresses, URLs, and IP addresses.
        -   Agents could not open the handover draft when work notes were off, managers and admins could not open the AI worker configuration, and the AI Specialist user left the global domain on save.
        -   Links in work notes and routing recommendations opened in the same tab.
        -   The dashboard counted some resolved incidents as reopened, on-hold and canceled ones in Mean time to resolution, and undrafted records as drafted requests.
        -   Dashboard article links opened Platform Analytics Workspace, text was cut off in narrow windows, some headings stayed in English, and indicator descriptions were unclear.
-   **Version 1.3.3 - November 2026**
    -   Changed: AI Admins can clear the assignment groups on the base L1 AI Specialist profile, because assignment groups are no longer a required section of the profile.
    -   Fixed:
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
-   **Version 1.3.0 - November 2026**
    -   New:
        -   Service Desk Managers get a Rate trend chart on the AI Specialist Performance dashboard plotting the durable auto-resolve and coverage rates over time, with each day's incidents a click away.
        -   Service Desk Managers get a four-step funnel on the Overview tab, from incidents assigned to eligible groups to incidents durably resolved, with drill-down and cards explaining each rate.
        -   Service Desk Managers get a chart of what the service desk did with cross-group reassignment recommendations: adopted, overridden, or awaiting a decision.
        -   AI Admins can set the portal that knowledge and catalog links open for requesters, while Service Desk Agents keep platform links in work notes.
        -   Requesters see the catalog item variables the AI Specialist submitted in the Solution Proposed comment.
    -   Changed:
        -   Requesters are asked fewer catalog questions, because the AI Specialist fills variables from the incident and the caller's details and shows what it already captured.
        -   Requesters receive catalog follow-up questions composed from instruction-mode templates, with the fixed template as a fallback.
        -   Service Desk Agents see a knowledge article in Attached Knowledge only once the incident it resolved is closed.
        -   Service Desk Managers can apply the Assignment Group and AI Specialist filters together on the All incident outcomes chart.
        -   Service Desk Managers on non-English instances see the Catalog tab, funnel, cross-group outcomes, and catalog indicators in their own language, in up to 24 locales.
    -   Fixed:
        -   Access control gaps let users or prompt-injected tool calls read records beyond their permissions through the Catalog Agent and the AI Specialist's tools, and let generative AI steps run without checking the triggering user's access.
        -   Cited knowledge articles were dropped from requester comments by a faulty access check, and were missing from work notes after a low-confidence fallback or reassignment.
        -   Saving activity notes failed when research included an uncited result from a table the AI Specialist cannot read.
        -   Knowledge and catalog links in Helpful References opened the platform view instead of the portal.
        -   Resolution notes were cut off at the Helpful References section when none of its links remained.
        -   A knowledge feedback task was created for incidents resolved with a catalog item.
        -   Incidents stayed In Progress when the Solution proposed state was mapped to Resolved or Closed.
        -   A requester comment arriving just after work started could start a duplicate run on the same incident.
        -   The closing note after a requester confirmed the fix was always written in English.
        -   Canadian French was treated as French.
        -   Notes could post with template slots unfilled. The AI Specialist now retries and hands off to a person after three failures.
        -   The AI Specialist could ignore the operating system of the computer linked to the incident.
        -   Reloading a dashboard drilldown page failed, and unused article links opened a not found page.
        -   After an upgrade to version 1.2.2, the dashboard could be missing earlier improvements and show identical first two routing journey metrics.
        -   Attachment summarization did not work out of the box, because its service URL property shipped empty.
        -   A deprecated AI agent could run instead of the AI Specialist agent after an upgrade.
    -   Removed:
        -   The Routing journey count cards are gone from the Detailed view, replaced by the Overview funnel.
        -   The unused Research depth setting is gone.
        -   The Pre resolution condition setting is gone, and incidents are no longer checked against it.
-   **Version 1.2.1 - October 2026**
    -   The L1 IT Service Desk AI specialist will autonomously resolve high-volume, routine issues by triaging the incident, identifying the issue, researching the resolution, and resolving it end-to-end. It runs inside ServiceNow workflows you already operate, follows the policies and guardrails you set, and reassigns the moment something falls outside what it's cleared to handle.
    -   Getting Started:
        -   Implement with a ServiceNow expert. Please reach out to your account representative to plan your implementation with a ServiceNow professional implementation expert. This will ensure proper configuration of triage, knowledge sources, confidence thresholds, and governance to make autonomous resolution safe and effective in your environment.
        -   Identify the right candidates first. Before deployment, use the to determine which clusters are primed for autonomous resolution. It assesses your environment and pinpoints where the AI Specialist will perform well based on your KB and catalog coverage, so you start with high-confidence use cases and expand from there.

**Parent Topic:**[ServiceNow Store - IT Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-itsm.md)

