---
title: Scheduled offline caching
description: Schedule automatic cache downloads at defined intervals, to keep offline data current and consistent. This approach prepares users for working offline at specific times without requiring them to manually download the cache.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/mobile/offline-caching-scheduled.html
release: australia
topic_type: concept
last_updated: "2026-06-01"
reading_time_minutes: 1
breadcrumb: [Configure offline cache to devices, Offline mode setup options, Offline mode, Before implementation, Configuration detail, Configuring the Mobile Platform, Mobile Platform]
---

# Scheduled offline caching

Schedule automatic cache downloads at defined intervals, to keep offline data current and consistent. This approach prepares users for working offline at specific times without requiring them to manually download the cache.

## Benefits of using scheduled offline caching

-   Downloads data automatically at defined intervals, such as once a day at midnight.
-   Verifies that devices have current data without requiring user action.

-   **[Configure scheduled offline caching process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/mobile/scheduled-offline-caching.md)**  
Scheduled offline cache downloads automatically prepare and deliver updated offline data to users based on their work schedules. Before a scheduled shift, the platform generates an offline cache payload on the server and sends it to the user's mobile device. This helps users have the data they need without manually downloading their cache before going offline.
-   **[Configure offline cache downloads](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/mobile/configure-offline-cache-downloads.md)**  
Configure the work-schedule source, server-side processing, and mobile app settings so that eligible users can receive offline cache updates before scheduled shifts.
-   **[General guidelines for scheduling offline caching](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/mobile/general-guidelines-schedule-caching.md)**  
When scheduling offline caches keep these general guidelines in mind for usability and a good user experience.

**Parent Topic:**[Configure offline cache downloads to user devices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/mobile/offline-cache.md)

