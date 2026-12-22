---
title: Work with TRM lifecycle with wildcard
description: Use Technology Reference Model \(TRM\) lifecycles with wildcards to update multiple software product lifecycles simultaneously without specifying exact minor version details.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-portfolio-management/eaw-trm-wildcard-to-create-technical-debts.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Technology Reference Model in Enterprise Architecture Workspace, Exploring Technology Portfolio view, Explore, Enterprise Architecture Workspace, Enterprise Architecture]
solution_area: IT
solution_area_id: SOLU055
---

# Work with TRM lifecycle with wildcard

Use Technology Reference Model \(TRM\) lifecycles with wildcards to update multiple software product lifecycles simultaneously without specifying exact minor version details.

A TRM lifecycle with a wildcard is a TRM software product that has lifecycle version that ends with a '\*'. The '\*' means that exact specific version details aren’t provided.

**Note:** To define a version for a specific TRM product, see [Create TRM product lifecycles in Enterprise Architecture Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-create-trm-prod-lifecycle-req.md).

## Use of TRM lifecycle with wildcard

The TRM lifecycle with wildcard helps you to automatically identify, categorize, and update TRM software products.

You can also create technical debts in bulk for multiple unapproved TRM software product versions, simultaneously.

Suppose you use Microsoft PowerPoint and have multiple versions like 1.1, 1.2, 1.3 installed for your organization. You create a TRM wildcard with the version ending 1.\*. Now, you update some details of the TRM lifecycle with wildcard. When the **Populate TRM technical debts in the EA Workspace** job runs for the TRM wildcard, the updated data from the TRM lifecycle with wildcard is passed on to versions 1.1, 1.2, 1.3.

## Create a TRM lifecycle with wildcard

A TRM lifecycle with wildcard is created in a similar process as to how you would request a TRM product lifecycle. For information on how to add a TRM product lifecycle, see [Create TRM product lifecycles in Enterprise Architecture Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-create-trm-prod-lifecycle-req.md).

The only difference is, the TRM wildcard version ends with a ‘\*’.

You must be a part of the enterprise architects group to be able to create a TRM wildcard.

## Limitations of TRM lifecycle with wildcard

If a TRM product lifecycle exists for the exact version of a software product, the wildcard lifecycle doesn’t apply to that version. The exact-version lifecycle governs it, and any technical debt for that version is based on the exact-version lifecycle’s phase.

**Parent Topic:**[Technology Reference Model in Enterprise Architecture Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-managing-the-technology-portfolio.md)

**Related topics**  


[TRM technical debt](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-manage-trm-technical-debt.md)

[View Technology Reference Model technical debts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/view-trm-tech-debt.md)

[Technical debt calculation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-trm-technical-debt-calc.md)

[Update TRM technical debt data using scheduled job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-run-job-trm-tech-debts.md)

[Create TRM product lifecycles in Enterprise Architecture Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-create-trm-prod-lifecycle-req.md)

