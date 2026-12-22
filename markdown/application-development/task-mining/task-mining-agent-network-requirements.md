---
title: Task Mining agent network requirements
description: Configure your network so the Task Mining agent can reach your instance and the Task Mining gateway. Set up these connections before you install the agent, or the agent can't connect.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/task-mining/task-mining-agent-network-requirements.html
release: brazil
product: Task Mining
classification: task-mining
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 1
keywords: [network requirements, firewall, proxy, TLS inspection, mutual TLS]
breadcrumb: [Reference, Task Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Task Mining agent network requirements

Configure your network so the Task Mining agent can reach your instance and the Task Mining gateway. Set up these connections before you install the agent, or the agent can't connect.

## Connections

The agent makes outbound HTTPS connections over TCP port 443 to two hosts. It doesn't open any inbound ports.

The connections that the agent makes are listed in the following table.

<table id="tm-agent-network-connections-table"><thead><tr><th>

Host

</th><th>

Agent call

</th><th>

Route

</th></tr></thead><tbody><tr><td rowspan="3">

Your instance`https://<instance-name>.service-now.com`

</td><td>

Agent registration

</td><td>

Direct

</td></tr><tr><td>

Sign-in \(OAuth\)

</td><td>

Windows system proxy

</td></tr><tr><td>

Screen-capture upload

</td><td>

Direct

</td></tr><tr><td rowspan="2">

Task Mining gateway`https://itomcnc-prod-gateway-amer.sncapps.service-now.com`

</td><td>

Configuration download

</td><td>

Direct

</td></tr><tr><td>

Activity data upload

</td><td>

Direct

</td></tr></tbody>
</table>## Proxy behavior

The agent has no proxy setting. Only sign-in calls use the Windows system proxy. All other calls connect directly, so networks that permit outbound traffic only through a proxy block them.

Allow direct outbound HTTPS from workstations to both hosts.

## Certificates and TLS inspection

The gateway uses mutual TLS. The agent receives a client certificate when it registers with your instance.

Exempt the gateway host from TLS inspection. Inspection breaks the client certificate.

Install the private certificate authority \(CA\) in the user's Trusted Root certificate store.

**Parent Topic:**[Task Mining Reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/task-mining/reference-task-mining.md)

