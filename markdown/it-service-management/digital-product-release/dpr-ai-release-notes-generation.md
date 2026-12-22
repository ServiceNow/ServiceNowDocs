---
title: AI-powered release notes generation
description: Digital Product Release provides an AI-driven summarization feature that automatically generates release notes for your product and service releases. This capability streamlines the release note creation process, reducing manual effort and improving consistency.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/digital-product-release/dpr-ai-release-notes-generation.html
release: australia
product: Digital Product Release
classification: digital-product-release
topic_type: concept
last_updated: "2026-04-06"
reading_time_minutes: 2
keywords: [AI release notes generation in Digital Product Release, Now Assist, AI-powered release notes, Now Assist skill]
breadcrumb: [Explore, Digital Product Release, IT Service Management]
---

# AI-powered release notes generation

Digital Product Release provides an AI-driven summarization feature that automatically generates release notes for your product and service releases. This capability streamlines the release note creation process, reducing manual effort and improving consistency.

## Key capabilities

Using AI to generate release notes gives you clear, well-structured release notes that are easy to share and update. It also reduces potential issues like delays, errors, and inconsistent messaging when you do it manually. Other key capabilities include:

-   **Automated generation using release scope**

    AI generates release notes based on release scope artifacts such as stories, defects, change records, incidents, and problems.

-   **Customizable output**

    The AI-generated release notes draft is ready for review and modification as needed.

-   **Flexible sharing**

    Share your published release notes via a link or download the PDF for offline use.

-   **Rich formatting**

    The release notes draft is displayed in rich text format, which enables multilingual output and the redaction of sensitive data.


## How it works

The release notes are generated using a Now Assist summarization skill called Generate Release Notes. This skill is available when the [ServiceNow Otto for IT Service Management \(ITSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm.md) plugin is installed.If a ServiceNow Otto for Platform plugin is also installed, the ITSM - Prime plugin \(sn\_ai\_itsm\_prm\) must also be installed. The skill is inactive by default, and you must activate it to use this feature.

1.  When your release is in the readiness phase, select the option to generate release notes.
2.  The system creates a draft using AI summarization.
3.  Review and modify the draft as needed.
4.  Publish and share the release notes with your audience.

## What's included

The AI summarization feature pulls together details from your enhancements, features, incidents, change records, then drafts a set of release notes, which includes the following sections:

-   **Executive summary**

    This section provides a high-level overview of the release, highlighting major enhancements and defect fixes.

-   **Scope of work**

    This section provides details about new features, enhancements, and defect fixes included in the release, listed in subsections.


\[Omitted image "dpr-release-notes-preview.png"\] Alt text: AI-generated release notes preview in Digital Product Release Workspace.

**Parent Topic:**[Exploring Digital Product Release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/digital-product-release/dpr-exploring-digital-product-release.md)

**Related topics**  


[Generate AI-powered release notes for a release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/digital-product-release/dpr-generate-release-notes.md)

[ServiceNow Otto for IT Service Management \(ITSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/now-assist-for-it-service-management-itsm/now-assist-itsm.md)

