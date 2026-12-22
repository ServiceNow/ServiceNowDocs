---
title: AI Data Kit release notes
description: The ServiceNow AI Data Kit application helps you prepare, curate, and generate data for evaluating AI skills and agents. AI Data Kit was enhanced and updated in the Brazil release.With the December release, you can replace sensitive data with AI recast when you create a dataset, and push recast datasets to another instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/now-assist-data-kit-rn.html
release: brazil
topic_type: topic
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [AI Data Kit, release notes, AI recast, push to instance, sensitive data, AI Data Kit]
breadcrumb: [AI Experiences release notes, Product release notes]
---

# AI Data Kit release notes

The ServiceNow® AI Data Kit application helps you prepare, curate, and generate data for evaluating AI skills and agents. AI Data Kit was enhanced and updated in the Brazil release.

## About AI Data Kit

December 2026

-   Replace sensitive data with AI recast when you create a dataset.
-   Push recast datasets to another instance, and add their records to instance tables with their original sys\_ids.
-   Activate the skills that AI Data Kit features use. Skills are inactive in new installations.

For more information, see the [AI Data Kit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-data-kit-landing.md) documentation.

## Activation and other requirements

**Important:** AI Data Kit is available in the ServiceNow Store. For details, see the "Activation information" section of these release notes.

-   **Activation information**

     from the ServiceNow Store. The installation also installs its dependent applications, including AI Data Recast. After you install AI Data Kit, .

-   **Browser requirements**

    Now Assist supports various browsers, including Google Chrome and Microsoft Edge. Now Assist isn’t supported in Microsoft Internet Explorer.


## Accessibility and localization

-   **Localization information**

    Now Assist supports Dynamic Translation for Brazil.


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/intelligent-experiences-rn-landing.md)

## December 2026

With the December release, you can replace sensitive data with AI recast when you create a dataset, and push recast datasets to another instance.

### What's new

-   **AI recast**

    Replace personal details with realistic substitutes when you create a dataset from an instance table. A large language model finds names, email addresses, phone numbers, and other personal data, including details inside free-text fields. Each recast record gets a recast accuracy score, and banners on the dataset show how many records failed recasting or need review.

-   **Push to instance**

    Copy a dataset that you created with AI recast to another instance, such as a sub-production instance. Each push creates a new dataset on the target instance, and keeps the original sys\_ids. To set up a target instance, add a connection to the DataKit remote connections alias.

-   **Insert records with their original sys\_ids**

    When you add the records from a pushed dataset to an instance table, you can keep the sys\_ids of their source records. Add referenced records first, such as users, so that the references to them still work.


### What's changed

-   **Skills are inactive after installation**

    The AI Data Kit skills that AI recast, synthetic data generation, and labeling projects use are inactive when you install AI Data Kit. When you upgrade, skills that you already use keep their activation state. A banner on the home page shows how many skills need to be activated, and links to AI Admin Hub.

-   **Sensitive data options in dataset creation**

    The Data governance section now offers two ways to replace sensitive data: AI recast and the Vault service. When you choose the Vault service, the scan and the cleanse now run as a single step. Previously, the option ran the scan only.


