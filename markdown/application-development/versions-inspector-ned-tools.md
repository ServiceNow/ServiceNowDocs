---
title: Versions view in the Next Experience Inspector
description: The Versions view compares the database and disk versions of Next Experience assets loaded on a page, so you can find version mismatches.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/versions-inspector-ned-tools.html
release: brazil
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Inspector tab, Explore, Next Experience Developer Tools, Building pro-code applications, Developing your application, Classic app development, Building applications]
---

# Versions view in the Next Experience Inspector

The **Versions** view compares the database and disk versions of Next Experience assets loaded on a page, so you can find version mismatches.

The **Versions** view shows the Next Experience assets loaded on the page. It compares the database version of each asset with its disk version. Use this view to find version mismatches and troubleshoot issues related to asset versioning.

## Initial refresh

When you first open the **Versions** view, an alert asks you to refresh to load all assets. Select **Refresh** in the top right corner of the panel to load the most current versions of all available assets.

## Header

The header shows the following information and controls:

-   Total assets count: The number of assets detected on the page.
-   Last refreshed time: The time the asset information was last updated.
-   **Refresh** button: Updates the asset information manually.
-   Filter controls: Filter assets by match status and disk status.
-   Search bar: Filter assets by text.
-   Version summary: The number of upgraded and downgraded assets.

## Match status filters

Use the match status filters to show or hide assets based on how their database and disk versions compare:

-   **Match**: The database and disk versions are the same.
-   **Upgraded**: The database version is newer than the disk version.
-   **Downgraded**: The database version is older than the disk version.

## Disk status filters

Use the disk status filters to show or hide assets based on whether they're found on disk:

-   **Active**: The asset is found on disk.
-   **Inactive**: The asset isn't found on disk.

## Asset list

The asset list is a paginated table with the following columns:

-   **Asset**: The name of the asset. Select the name to view the asset in the database.
-   **Database Version**: The version of the asset in the database. This version is typically the one served on the page. The value comes from `/v_plugin_list.do`.
-   **Disk Version**: The version of the asset on disk, if available. The value comes from `/versions.do`.
-   **Match**: The result of the version comparison: Match, Upgraded, Downgraded, or None.

Assets from megabundles are marked with a bundle icon.

## No assets

If no assets match the current filter criteria, the Versions view displays a message that no versions are available. Refine the filters or refresh the page to see more assets.

