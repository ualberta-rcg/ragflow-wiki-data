---
title: "Nextcloud Colibri"
slug: "nextcloud_colibri"
lang: "base"

source_wiki_title: "Nextcloud Colibri"
source_hash: "3d76257e7975fd0c15d4d502858c3b02"
last_synced: "2026-12-13T09:55:38.276954+00:00"
last_processed: "2026-12-13T10:18:54.123756+00:00"

tags:
  []

keywords:
  - "external collaboration"
  - "University of Victoria"
  - "500 GB per user"
  - "Nextcloud Colibri"
  - "Digital Research Alliance of Canada"

questions:
  - "What security measures does Nextcloud Colibri employ to protect stored data and user access?"
  - "How does Nextcloud Colibri guarantee that researcher data remains within Canadian jurisdiction and complies with data residency requirements?"
  - "What are the primary features, access methods, and usage limits (such as storage quota) offered by the Nextcloud Colibri service?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

## What is Nextcloud Colibri?

Nextcloud is a cloud platform that lets you store, sync, and share files on your own server or private infrastructure. It serves as a privacy-focused alternative to commercial cloud services like Google Drive, Microsoft OneDrive, Apple iCloud, or Dropbox. Nextcloud Colibri is a deployment of [Nextcloud](nextcloud.md) hosted on the Digital Research Alliance of Canada's [Arbutus](../clusters/arbutus.md) Cloud, located at the University of Victoria in British Columbia, in Canada. 

All researcher data stored within Nextcloud Colibri and the metadata associated with that data are strictly stored on Canada-based and non-commercial servers. In contrast, most commercial cloud services (including those listed above) either operate their infrastructure outside Canada or are headquartered outside Canada, or both, and therefore may not meet data residency requirements for certain research projects. Data stored in any of these services may be subject to laws of the country where the owning corporation is headquartered whether or not the infrastructure is physically located in Canada.

Nextcloud Colibri is configured with security best practices, including encrypted data transfer via HTTPS and authentication through institutional accounts. Where multi-factor authentication (MFA) is enforced by the institution, this provides an additional layer of security. Additional security is provided using technologies like SELinux which puts strict limits on access to data held on the server and Fail2ban which blocks IP addresses that attempt to compromise the server using brute-force attacks.

## Registration

Nextcloud Colibri is currently closed to new registrations. If registrations reopen in the future, instructions will be provided here. Other Nextcloud services are available for Alliance users. Visit the [Nextcloud](nextcloud.md) wiki page for information about available options. 

## Logging in

Log into https://colibri.alliancecan.ca can be done by selecting an identity provider, usually associated with the institutional email you provided when creating your Nextcloud Colibri account. Nextcloud Colibri uses CILogon to enable logins from different ID providers and can require you to use your MFA based on the provider you selected. 

## Colibri Nextcloud service description

* **Server URL:** `https://colibri.alliancecan.ca`
* **Server location:** University of Victoria, Victoria, BC
* **Fixed quota:** 500 GB per user
* **Access methods:** Web interface, Nextcloud Desktop Sync Client, Nextcloud mobile apps, and any WebDAV client
* **Documentation:** [Nextcloud User Manual site](https://docs.nextcloud.com/server/stable/user_manual/en/) and [Nextcloud User Manual PDF](https://docs.nextcloud.com/server/stable/Nextcloud_User_Manual.pdf)

## Key Features

* **External Collaboration:** Enables researchers to collaborate with users outside their institution without requiring those collaborators to have a sponsored CCDB account. 
* **External Storage:** App which enables connecting to external NextCloud instances and/or S3-based object storage.
* **Collabora:** Colibri uses the [Collabora](https://www.collaboraonline.com/) suite for documentation creation, management, and collaboration. 
* **Support for end-to-end encryption** 

## Contacts

Technical Support: [support@tech.alliancecan.ca](mailto:Support@tech.alliancecan.ca)