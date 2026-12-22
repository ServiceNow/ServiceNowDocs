---
title: Create a JKS file
description: Generate a Java KeyStore \(JKS\) file for OAuth authentication setup. This process involves extracting the private key from a credentials JSON file and converting it through PEM format to create the required JKS file.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/create-a-jks-file.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [create jks file, java keystore, jks file generation, generate jks, convert pem to jks, private key extraction, oauth authentication setup, pem file, credentials json]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a JKS file

Generate a Java KeyStore \(JKS\) file for OAuth authentication setup. This process involves extracting the private key from a credentials JSON file and converting it through PEM format to create the required JKS file.

## Before you begin

Role required: admin

This task requires a credentials or signing JSON file from the Card Data Security tokenizer service. See [Initial setup for Vault schema, Connections and Service Account for Card data security \(KB2830577\)](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2830577) for more information.

## Procedure

1.  Use a JSON to JKS conversion script to convert your credentials or signing JSON file to JKS format.

    For more information on using a conversion script, contact your ServiceNow representative.

2.  When prompted for a password, enter a password for that particular file and make a note of it.

3.  Save the output based on the type of connection you're setting up.

    -   Service Token: server.jks
    -   Client Token: client.jks
    -   Data Token Signer: signer.jks

## Result

A JKS file is generated for the connection type you're setting up. You have defined a unique password for the file and it is saved in a safe place.

