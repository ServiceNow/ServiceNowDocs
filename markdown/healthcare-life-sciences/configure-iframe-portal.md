---
title: Configure iFrame embedding for Care Team Portal
description: For the Care Team Portal to successfully launch in Hyperspace via Hyperdrive, the portal must be configured to work within an iFrame.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/configure-iframe-portal.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Embed Care Team Portal in Epic, Configure, Care Team Portal, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure iFrame embedding for Care Team Portal

For the Care Team Portal to successfully launch in Hyperspace via Hyperdrive, the portal must be configured to work within an iFrame.

## Before you begin

Role required: admin

## Procedure

1.  Set your scope to **Global**.

2.  In the navigation filter, enter `sys_response_header.list` and press Enter.

3.  Select the **Global** response header.

4.  Add the domain name for your Epic hyperspace instance to the list of values.

    For example, \*.yourdomain.com

    Enter the domain of the web address that clinicians use to open Epic Hyperspace or Hyperdrive. To allow every subdomain of that domain, start it with a wildcard, as in \*.yourdomain.com. Separate multiple domains with a space.

5.  Ensure that **Active** is set to true.

6.  Select **Submit**.


## Result

\[Omitted image "configureiframe.png"\] Alt text: Proper domain indication on iFrame configuration for Epic.

