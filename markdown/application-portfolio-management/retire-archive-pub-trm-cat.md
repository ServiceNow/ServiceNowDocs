---
title: Retire or delete a published TRM catalog
description: Use the Knowledge Management controls to retire or delete the content generated from a published Technology Reference Model \(TRM\) catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/application-portfolio-management/retire-archive-pub-trm-cat.html
release: zurich
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 1
breadcrumb: [Working with the publishing center, Manage, Enterprise Architecture Workspace, Enterprise Architecture \(formerly Application Portfolio Management\)]
---

# Retire or delete a published TRM catalog

Use the Knowledge Management controls to retire or delete the content generated from a published Technology Reference Model \(TRM\) catalog.

## Before you begin

The Publishing Center controls how TRM data is published to the knowledge portal. It doesn’t manage the life cycle state of published content in the knowledge portal.

When a TRM catalog is published, it is generated as knowledge articles in a knowledge base. The life cycle of those articles \(active or retired\) is managed through Knowledge Management, not through the Publishing Center.

Retiring or deleting Knowledge Base content doesn’t remove or disable the publishing configuration.

Role required:

-   To retire a published catalog: sn\_apm.apm\_admin and knowledge\_admin
-   To delete a catalog: sn\_apm.apm\_user

## Procedure

1.  Navigate to **All** &gt; **Knowledge** &gt; **Articles** &gt; **All**.

2.  Locate the knowledge articles generated from the published TRM catalog.

3.  Select the article or category to retire or delete.

4.  Select the More actions icon \[Omitted image "more-actions-menu.png"\] Alt text:, and then select **Retire** or **Delete**, as required.

5.  Confirm the retirement or deletion in the dialog box.


## Result

The selected knowledge articles are retired or deleted and are no longer visible to users.

The publishing configuration remains available in the Publishing Center for future reuse or republishing.

**Related topics**  


[Publish a TRM catalog to the knowledge portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/publish-trm-cat-to-kb.md)

[View publishing status and run log](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/view-run-log.md)

[Access the published TRM catalog knowledge base](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/application-portfolio-management/access-the-published-kb.md)

