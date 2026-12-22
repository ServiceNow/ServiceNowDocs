---
title: IP authentication error
description: Troubleshoot a IP authentication error that occurs while registering a target instance
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/register-target-instance-3.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Troubleshooting for registering target instance, Reference, Instance Clone, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# IP authentication error

Troubleshoot a IP authentication error that occurs while registering a target instance

## Condition

A failure to authenticate an IP address prevents the target instance from being registered.

## Cause

The IP address for the target instance is outside of the IP range.

## Remedy

If the target instance uses IP range based authentication, it must enable the IP range `10.0.0.0/10.255.255.255` to communicate on a local network. See [IP range based authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/c_IPRangeBasedAuthentication.md).

**Parent Topic:**[Troubleshooting for registering target instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/register-target-instance-troubleshooting.md)

