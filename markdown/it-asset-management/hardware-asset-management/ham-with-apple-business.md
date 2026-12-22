---
title: Apple Business integration for Hardware Asset Management
description: The integration between Hardware Asset Management and Apple Business synchronizes warranty and model data for enrolled Apple assets. Each asset gets a warranty record with coverage and expiration dates, and missing model numbers are populated automatically.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/hardware-asset-management/ham-with-apple-business.html
release: australia
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 6
keywords: [Apple Business for HAM, Warranty details of Apple assets in HAM, Model numbers for Apple assets in HAM]
breadcrumb: [HAM integrations, Hardware Asset Management, IT Asset Management, Asset Management]
---

# Apple Business integration for Hardware Asset Management

The integration between Hardware Asset Management and Apple Business synchronizes warranty and model data for enrolled Apple assets. Each asset gets a warranty record with coverage and expiration dates, and missing model numbers are populated automatically.

## Data the integration downloads

The integration pulls data from the Apple Business API into the Hardware Asset Management \(HAM\) application. The integration supports the following data types:

-   Warranty data: The integration creates warranty records for assets that are enrolled or licensed in your Apple Business account.
-   Model numbers: If an Apple model record has no model number, the integration fills it in.

## Requirements

-   Zurich Patch 13 or Australia Patch 7, or later versions
-   Any of the following applications must be installed:

    -   Hardware Asset Management - Advanced v1.2.0 or later
    -   Hardware Asset Management - Prime v1.2.0 or later
    -   ServiceNow Otto for HAM v5.3.0 or later
    The Apple Business Spoke \(sn\_apple\_biz\_spoke\) application is installed automatically with these applications. For details, see [Apple Business Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/integrate-applications/apple-business-spoke.md).

-   An Apple Business account with the administrator role, and an API account that provides a private key \(`.pem` file\), a Client ID, and a Key ID.

## How the integration works

The integration has the following parts:

-   Apple Business Spoke: This application contains the connection setup for Apple Business and two spoke actions that call the Apple Business API:
    -   **Look up device** returns device details for a serial number if the device is enrolled in your Apple Business account.
    -   **Look up AppleCare coverage** returns current and past warranties for a serial number.
-   HAM: This application adds two scheduled jobs and two flows. The flows call the spoke actions and write the results to asset, warranty, and model records.

You create an API account in Apple Business and enter the credentials on your instance. The connection uses the private key you import to get an OAuth token from Apple Business. The ServiceNow instance renews the token automatically about every hour.

## Scheduled jobs

Both jobs are activated when the Apple Business Spoke application is installed with HAM. The jobs run on a weekly schedule. If needed, you can also run a job manually between scheduled runs.

-   **Download Asset Warranty Information - Apple** triggers Apple Asset Warranty Flow, which creates warranty records for enrolled Apple assets.
-   **Download Model Information - Apple** triggers Apple Model Number Flow, which fills in missing model numbers on Apple models.

When a job finishes, it writes the number of successes and failures to the Asset Job Log \[asset\_job\_log\] table. To check the status or results of a run, or to find out why a run failed, see [Troubleshooting Apple Business scheduled jobs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/apple-business-job-log-reference.md).

## Warranty download

When the **Download Asset Warranty Information - Apple** job runs, it performs the following actions:

1.  The job triggers Apple Asset Warranty Flow, which gets Apple assets in batches of 100.
2.  For each asset, the flow calls the **Look up AppleCare coverage** spoke action with the serial number.
3.  When a call succeeds, the flow processes the coverage and saves the warranty records.
4.  The job writes the counts of successes and failures to the Asset Job Log \[asset\_job\_log\] table.

-   **Warranty records**

    For each coverage entry that Apple returns, the flow performs one of the following actions:

    -   Creates a warranty record when no record exists yet for that asset and coverage.
    -   Updates the record when a value changes, for example a new end date or a status change.
    -   Writes nothing when every value already matches.
    **Note:**

    -   The flow skips a coverage entry that has no ID, so no record is created for it.
    -   The flow never deletes a warranty record. If a coverage no longer appears in the Apple response, the old record stays unchanged.
-   **Warranty expiration field on the asset**

    The flow sets the **Warranty expiration** field to the latest end date across all coverages that Apple returns. Expired coverages count, so an out-of-warranty asset keeps its last end date. Coverages without an end date are ignored.

    The flow updates the **Warranty expiration** field in these cases:

    -   The field is empty.
    -   The field holds the date that the integration set last time. This is how a renewal moves the date forward.
    The flow doesn't update the **Warranty expiration** field in these cases:

    -   The value is already correct.
    -   The field holds a value that the integration didn't set, such as a manual entry, an import, or a contract date. The flow never overwrites it, even if Apple has a later date.
    -   No coverage has an end date. The flow checks the asset again on the next weekly run.
-   **Work notes**

    When the flow changes a warranty record or the **Warranty expiration** field, it adds a work note to the asset. If nothing changes, the flow adds no work note.


To view the warranty details of an asset record, follow these steps:

1.  Navigate to **Workspaces** &gt; **Hardware Asset Workspace** &gt; **Asset estate**.
2.  Select the **Hardware assets** tab.
3.  Select an asset record whose model is Apple, and select the **Asset Warranties** tab.

## Model number download

When the **Download Model Information - Apple** job runs, it performs the following actions:

1.  The job triggers Apple Model Number Flow, which selects Apple models that have no model number. A model qualifies when the manufacturer name contains `apple` and the **Model number** field is empty.
2.  For each model, the flow gets the assets in batches of 100.
3.  For each asset, the flow calls the **Look up device** spoke action with the serial number. The action checks whether the device is enrolled in Apple Business and returns the part number.
4.  When Apple returns a part number, the flow saves it in the **Model number** field and stops checking assets for that model. Otherwise, the flow checks the next asset.
5.  The job writes the counts of models processed successfully and failed to the Asset Job Log \[asset\_job\_log\] table.

**Note:** The flow checks the same assets as the warranty job. It updates existing model records only. It doesn't create model records, and it doesn't change any other field.

The flow doesn't update a model in these cases:

-   Apple returns no part number for any asset, or a lookup fails. The flow checks the model again on the next weekly run.
-   The model record no longer exists.
-   The model already has a model number. The flow never overwrites it, even if the Apple value differs.

**Note:** This integration fills in missing model numbers on existing model records. When Discovery runs and doesn't find that model number, it creates a duplicate model record.

## Set up the integration

Complete these tasks in order:

1.  [Create an Apple Business API account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/create-apple-business-api-acct.md).
2.  [Package the Apple Business private key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/package-apple-business-key.md).
3.  [Import the Apple Business key into Key Management Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/import-apple-business-key.md).
4.  [Create the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/create-apple-business-connection.md).

After you create the connection, the setup is complete. The scheduled jobs use the connection to download data automatically every week.

**Parent Topic:**[Hardware Asset Management integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/ham-integrations.md)

**Related topics**  


[Hardware Asset Management integration with Contract Management Pro]()

[Hardware Asset Management integration with Zero Touch Mobility]()

