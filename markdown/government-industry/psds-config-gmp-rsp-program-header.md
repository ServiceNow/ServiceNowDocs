---
title: Configure a custom program record header in the Reviewer Service Portal
description: As an admin, you can configure the custom widget that renders the Program header displayed to the merit reviewer persona in the Reviewer Service Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-rsp-program-header.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure the Reviewer Service Portal, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a custom program record header in the Reviewer Service Portal

As an admin, you can configure the custom widget that renders the Program header displayed to the merit reviewer persona in the Reviewer Service Portal.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Extension Points** &gt; **Scripted Extension Points**.

2.  Select `sn_gsm.StandardTicketExtension`.

3.  Select **Create implementation** from the Related Links list.

4.  On the form, fill in the fields.

    Ensure that **handle** is marked **true** for the when you want the implementation to be shown. Set the fields that you want to return by using the process\(\) command.

5.  Select **Update**.


