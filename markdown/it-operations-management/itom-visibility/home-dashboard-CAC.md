---
title: Cryptographic Asset Compliance Home page
description: The Cryptographic Asset Compliance Home page provides centralized visibility into cryptographic asset health, risk indicators, key metrics, and actionable insights for proactive compliance management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/home-dashboard-CAC.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: concept
last_updated: "2026-11-19"
reading_time_minutes: 2
keywords: [home dashboard, metrics, overview, risk indicators]
breadcrumb: [Monitor, Cryptographic Asset Compliance, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Cryptographic Asset Compliance Home page

The Cryptographic Asset Compliance Home page provides centralized visibility into cryptographic asset health, risk indicators, key metrics, and actionable insights for proactive compliance management.

The Home page presents information to help you assess your post-quantum cryptography \(PQC\) readiness and plan migration strategies.

## Key metrics

The Home page provides the following key metrics about your cryptographic asset inventory:

-   Cryptographic assets: The total number of inventoried assets.
-   PQC compliant: Assets that use post-quantum-safe algorithms.
-   At critical risk: Assets that need immediate attention.
-   Asset Type: A breakdown of assets by type \(Certificate, AWS KMS Key, and Azure Key Vault Key\), with colors indicating the risk level: Protected, Medium, High, or Critical.

## Recent risk indicators

Recent risk indicator cards summarize current risk conditions such as assets using weak or outdated algorithms or assets with no assigned owners. Each indicator provides an actionable recommendation.

## Compliance status

The compliance status section assesses assets against standards from the National Institute of Standards and Technology \(NIST\), the International Organization for Standardization \(ISO\), and the International Electrotechnical Commission \(IEC\):

-   NIST Federal Information Processing Standard \(FIPS\) 204/Module-Lattice-Based Digital Signature Algorithm \(ML-DSA\)
-   NIST FIPS 203/ML-KEM \(Module-Lattice-Based Key-Encapsulation Mechanism\)
-   ISO/IEC 27001 Annex A 8.24

The available compliance statuses are: Not compliant, Partially compliant, and Compliant.

## Quantum-vulnerable algorithms

Quantum-vulnerable algorithms are ranked by the number of affected assets, with guidance to plan replacement by 2035 per NIST IR 8547. You can select the number of assets to view a filtered list of the assets on the **Inventory** page. For more information, see [View and manage cryptographic assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/manage-inventory.md).

## Cryptographic asset breakdown

Per-asset-type counts with key risk indicators.

-   Certificates: The total, at critical risk, weak algorithm, and trusted certificate authorities \(CA\) risk assets.
-   AWS KMS Keys: The total, weak algorithm, and pending deletion assets.
-   Azure Key Vault Keys: The total, at critical risk, weak algorithm, and expired assets.

## AI insights unavailable banner

When the Cryptographic Asset Details Summarizer skill is turned off, the Home page displays a banner at the top of the page that AI insights are unavailable. To turn on the skill, see [Configure AI insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/turn-on-ai-insights.md).

