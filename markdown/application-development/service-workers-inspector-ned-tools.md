---
title: Service Workers view in the Next Experience Inspector
description: The Service Workers view shows the cache buster details, caches, and managed service workers for an instance, along with the marks that service workers emit.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/service-workers-inspector-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 4
breadcrumb: [Inspector tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Service Workers view in the Next Experience Inspector

The **Service Workers** view shows the cache buster details, caches, and managed service workers for an instance, along with the marks that service workers emit.

The **Service Workers** tab shows marks emitted by service workers.

The tab has two views:

-   Service Worker Overview: Shows a high-level summary of cache buster details, caches, and managed service workers.
-   Service Worker Details: Shows the marks emitted by service workers.

To show the Service Workers tab, turn on the **Show Service Workers tab** option in the settings.

## Overview page header

The header on the Overview page includes the following buttons:

-   **Details**: Opens the Service Worker Details page.
-   **Refresh**: Refreshes the service worker data.
-   **Clear data**: Clears the service worker data.

## Cache buster details

The cache buster details section shows two values:

-   Instance Cache Buster ID: The cache buster ID from the instance, shown as a readable timestamp. This value is the source of truth for the cache buster ID.
-   Service Worker Cache Buster ID: The cache buster ID stored in the browser cache and used by the service worker. If this value is highlighted in red, an issue needs to be addressed.

## Service Worker caches

The Service Worker caches table lists each cache with the following columns:

-   Cache buster ID
-   Cache buster ID date: The cache buster ID as a readable timestamp.
-   Number of objects: The number of assets associated with the cache buster ID.
-   Last updated: The most recent time an asset was cached under that ID.

The table values come from the Cache Storage in the Application tab of the developer tools. The table is sorted by timestamp in descending order. The top row matches the Instance Cache Buster ID and is highlighted in green. Each row below it is a previous cache buster ID and is highlighted in red.

## Managed service workers

The managed service workers table lists each service worker with the following columns: service worker, scope, cache buster ID, cache buster ID date, and active status. The scope is the registered scope.

The table data comes from the `sys_ux_managed_service_worker` table. Each cache buster ID matches the Instance Cache Buster ID and is highlighted in green. If any cache buster ID is highlighted in red, an issue likely needs to be addressed.

## Service Worker Details page

To open the Service Worker Details page, select **Details** on the Overview page. To return to the Overview page, select **Overview** on the Details page.

## Recording marks

Mark recording is on by default. A small red flashing dot next to the last event timestamp indicates that recording is active. To turn recording on or off, select the **Data** button in the top right corner to open the Data Recording Mixer.

## Marks actions

You can use the following options to work with marks:

-   Recording marks: Start a recording from the Data Recording Mixer. When recording starts, marks from all tabs on the same instance are captured.
-   Filters: Search for generated marks.
-   **Clear** \(trash icon\): Removes the currently recorded marks.
-   **Upload** \(upload icon\): Loads a valid marks JSON file so you can review it again.
-   **Export** \(export icon\): Downloads the currently recorded marks in JSON format.

The badge shows the number of marks after filters are applied.

## Marks header

The header shows the following information:

-   Last refreshed: The last time the list received marks from the service worker. The list updates only when the service worker generates new marks.
-   Page cache buster: The page-level cache buster.
-   Opted out cache buster: The cache buster for resources that handle their own cache buster.

## Marks filters

The filters are on by default. You can turn them off.

-   **Service Worker**: Filters the Service Worker column.
-   **Cache**: Filters the Cache Hit column.
-   **Show Expert Details**: Shows marks labeled Init.
-   **Search**: Filters marks across all columns by text.

## Marks list

When Service Worker recording is on, each mark includes the following information:

-   Service Worker: The service worker that generated the mark. The value is one of Core, UXF Rest Cache, IFrame Prefetch, GQL Prefetch, or Fallback.
-   Cache Hit: Whether the requested resource URL was handled from the cache or the network. This column might not apply in some cases.
-   Time Stamp: The time the mark was generated.
-   Duration \(ms\): The time taken to handle the resource URL.
-   Resource URL: The requested URL.
-   Count: The number of times the resource URL was requested.
-   Type: The mark type. See the mark types section.
-   Cache Name: The name of the cache used to handle the request.

## Mark types

Each mark has one of the following types:

-   Init
-   Responded from cache
-   Fetch from network
-   Init and fetch from network
-   Fetch from network and respond
-   Fetch from network, cache, and respond
-   Fetch from network, respond, and cache
-   Exception
-   Cache buster updated
-   Failed response
-   Delete cache
-   Delete cache key
-   Put cache key
-   Put IndexedDB
-   Put IndexedDB failed
-   Delete IndexedDB
-   Delete IndexedDB failed
-   Clear IndexedDB
-   Clear IndexedDB failed

## Service Workers not observable

If this alert appears, the instance's service workers can't be observed.

## Service Workers not enabled

If this alert appears, service workers are disabled.

