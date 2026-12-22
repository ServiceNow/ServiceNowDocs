---
title: Configure iFrame support for EMR Help in ServiceNow
description: Configure EMR Help to launch within a frame in Epic Hyperspace and Hyperdrive.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/emr-help/configure-iframe-support.html
release: brazil
product: EMR Help
classification: emr-help
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, EMR Help, Healthcare and Life Sciences Service Management, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure iFrame support for EMR Help in ServiceNow

Configure EMR Help to launch within a frame in Epic Hyperspace and Hyperdrive.

## Before you begin

Role required: admin

For any ServiceNow page or portal to be launched within an iframe, an HTTP Response Header must be configured with the correct content security policy. This content security policy dictates which third party websites can load a ServiceNow page or portal inside an iframe.

## Procedure

1.  Set your scope to **Global**.

2.  In the navigation filter, enter `sys_response_header.list` and press Enter.

3.  Open the EMR Help response header record.

    EMR Help installs this record with the description **EMR Help HTTP Response Header for Epic Hyperspace/Hyperdrive support**.

4.  Add the domain name for your Epic hyperspace instance to the list of values.

    In the **Value** field, replace the placeholder text with the domain that loads EMR Help in Epic Hyperspace or Hyperdrive. Keep `frame-ancestors 'self'` at the start of the value. For example, `frame-ancestors 'self' *.yourdomain.com`. To allow every subdomain, start the domain with a wildcard \(\*.\). Separate multiple domains with a space.

5.  Confirm that **Active** is set to true.

6.  Select **Submit**.


## Result

\[Omitted image "configureiframe.png"\] Alt text: Proper domain indication on iFrame configuration for Epic.

## What to do next

For additional configuration steps within Epic, see the [How to configure EMR Help to launch within an iFrame in Epic's Hyperdrive \[KB1207128\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1207128) article in the Now Support knowledge base.

