---
title: Reverse Tunnel and MID Server comparison
description: A private relay and a MID Server both run in your network and connect outbound to ServiceNow, but they serve different purposes and authenticate differently.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/reverse-tunnel-mid-server-comparison.html
release: brazil
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [Reverse Tunnel, MID Server, private relay, comparison]
breadcrumb: [Explore, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Reverse Tunnel and MID Server comparison

A private relay and a MID Server both run in your network and connect outbound to ServiceNow, but they serve different purposes and authenticate differently.

You can run a private relay and a MID Server side by side on the same host.

|Aspect|Reverse Tunnel private relay|MID Server|
|------|----------------------------|----------|
|Purpose|Gives Zero Copy Connectors in Workflow Data Fabric access to private cloud or on-premises data sources.|Lets the instance work with resources in your network, such as for Discovery, Orchestration, and integrations.|
|Where it runs|In your network, on a Linux x86-64 or Windows x86-64 host.|In your network, on a Windows or Linux host.|
|Connection direction|Outbound only.|Outbound only.|
|What it connects to|Your instance on port 443, and each gateway host on a data port and an admin port.|Your instance over HTTPS on port 443.|
|How traffic flows|A gateway hosted by ServiceNow routes encrypted traffic to the relay, which forwards it to the data source. The traffic isn't decrypted in transit.|The MID Server retrieves work from the instance and returns the results.|
|Authentication|Mutual TLS, using certificates that are issued and renewed automatically.|A MID Server user account with credentials that you manage.|
|Service account|A relay user with the sn\_zc\_tunnel.relay\_user role.|A MID Server user with the mid\_server role.|
|Admin role|sn\_zc\_tunnel.relay\_manager|admin|
|Setup|Install the app, create a service account, download the relay from the ServiceNow Store, register the relay, and add service endpoints.|Download the MID Server installer, configure the instance URL and credentials, and then start and validate the MID Server.|
|Data sources it reaches|Only the data sources registered as service endpoints on the relay record.|Any resource the MID Server can reach, based on its capabilities and configuration.|
|Monitoring|The **Status** \(Up or Down\) and **Last Seen** fields on the relay record.|The MID Servers list, which shows status, version, and related logs.|

