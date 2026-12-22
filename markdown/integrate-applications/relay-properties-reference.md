---
title: Relay properties
description: Relay properties control connection, polling, certificate, and logging behavior for a private relay. Set these properties in the Relay Property \[sn\_zc\_tunnel\_relay\_prop\] table on your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/relay-properties-reference.html
release: brazil
topic_type: reference
last_updated: "2026-10-06"
reading_time_minutes: 1
keywords: [relay properties, Reverse Tunnel, private relay]
breadcrumb: [Reference, Reverse Tunnel, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Relay properties

Relay properties control connection, polling, certificate, and logging behavior for a private relay. Set these properties in the Relay Property \[sn\_zc\_tunnel\_relay\_prop\] table on your instance.

|Property|Default|Description|
|--------|-------|-----------|
|**reconnect-multiplier**|2|Multiplier applied to the reconnect interval when the relay retries a connection to the gateway.|
|**reconnect-jitter**|0.3|Random variation applied to the reconnect interval to prevent multiple relays from attempting to reconnect at the same time.|
|**config-poll-interval**|30000 ms \(30 seconds\)|Interval in milliseconds at which the relay polls the instance for configuration updates.|
|**debug**|false|When set to true, enables debug logging on the relay. Debug logging adds connection details, such as when each connection opens and closes. It doesn't add request contents or credentials. Hostnames appear in the relay logs at every log level. The relay writes its logs to `logs/wrapper.log` in the relay folder.|
|**reregistration-max-attempts**|5|Number of retry attempts made when registering service endpoints with the gateway. If all attempts are exhausted, the gateway connection is closed.For what to do next, see [Troubleshooting Reverse Tunnel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/reverse-tunnel-troubleshooting.md).|
|**max-streams**|10000|Maximum number of concurrent streams supported. When the cap is reached, new streams are rejected and traffic is distributed to another relay.|
|**stream-window-kb**|256 KB|Flow control window size in kilobytes for each stream. Controls the amount of data in flight per stream.|
|**cert-reissue-window**|30 days|Number of days before certificate expiry at which the relay initiates certificate renewal. The relay generates a new certificate signing request and re-establishes the connection using the renewed certificate.|
|**http-request-timeout**|30000 ms \(30 seconds\)|Timeout in milliseconds for HTTP requests made by the relay to the instance.|
|**reconnect-initial-delay**|1000 ms \(1 second\)|Delay in milliseconds before the relay attempts to reconnect to the gateway.|
|**reconnect-max-delay**|60000 ms \(1 minute\)|Maximum delay in milliseconds between reconnection attempts.|
|**cert-monitor-interval**|86400000 ms \(24 hours\)|Interval in milliseconds between certificate expiration checks.|

