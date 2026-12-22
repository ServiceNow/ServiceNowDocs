---
title: Legal Counsel Center notifications
description: Legal Counsel Center notifications enable users to subscribe to items that interest them and unsubscribe from messages that do not interest them and are not mandatory.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-service-delivery/legal-counsel-center-config-notification.html
release: australia
product: Legal Service Delivery
classification: legal-service-delivery
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Legal Counsel Center reference, Legal Counsel Center, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Legal Counsel Center notifications

Legal Counsel Center notifications enable users to subscribe to items that interest them and unsubscribe from messages that do not interest them and are not mandatory.

Legal Counsel Center provides notifications for legal matters and for legal requests.

For information about how to enable or disable notifications, see [Enable or disable notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/enable-disable-notification.md).

## Legal Requests notifications

Except for New Comments in Legal Request, the default state of all notifications in Legal Requests is Enabled.

|Name|Recipient|Title|
|----|---------|-----|
|New Legal Request Created|Practice Area Leads, Assignment group manager and event creator if in the above roles|$\{Request\} is created|
|Legal Request Assigned|Assigned to|$\{Request\} is assigned to you|
|Legal Request Updated|Requested for, Opened by|$\{Request\} is updated|
|New Comments in Legal Request|Assigned to, Practice Area Lead, Watchlist users with fulfiller role, Additional assignee list|$\{Request\}: Comment added|
|Legal Request Resubmit|Requested for, Opened by|$\{Request\} is resubmitted|
|Legal Request Reopen|Assigned to, Opened by|$\{Request\} is reopened|
|Additional Interviewer Added|Current interviewer added|$\{Matter\}: Interviewer added|
|Send for Wet Signature|Signer|$\{contract\_request.short\_description\}|
|Send Wet Signed Contract|Created by|$\{contract\_request.short\_description\}|
|Signer Declined to Sign|Contract request.Requested for|$\{contract\_request.number\}: Signature declined|
|Update Inactive COI Record|User\(created by\)|$\{legal\_request\} is deactivated|
|COI Approval|User\(created by\)|$\{legal\_request\} is approved|
|Stock Preclearance Request Approved|Requested for|$\{legal\_request.number\} is approved|
|Reminder to COI Requestor|User\(created by\)|$\{number\} is expiring soon|
|Stock Preclearance Request Rejected|Requested for|$\{number\} is rejected|
|Document Ready|Requested for|$\{number\}: Document is ready|

## Legal Matters notifications

The default state of all Legal Matters notifications is Enabled.

|Name|Recipient|Title|
|----|---------|-----|
|New Legal Matter Created|Practice Area Lead and event creator if in the practice area lead role|$\{Matter\} is created|
|Legal Matter Assigned|Assigned to|$\{Request\} is assigned to you|
|Legal Matter Updated|Created by, Requested for, Matter owner|$\{Matter\} is updated|
|Legal Matter Reopen|Assigned to, Practice Area Lead, Watchlist users with fulfiller role and event creator if in the above roles|$\(short description\)|
|New Comments in Legal Matter|Assigned to, Practice Area Lead, Watchlist users with fulfiller role, additional assignee list|$\{Matter\}: Comment added|
|Legal Matter Closed or Cancelled|Practice Area Lead, Watchlist users with fulfiller role and event creator if in the above roles|$\{Matter\} is closed or cancelled|
|Legal Matter Task Assigned|Assigned to|$\{Request\} is assigned to you|
|Legal Matter Task Rejected by Approver|Assigned to|$\{task\} is rejected|
|Adhoc Approval Approve|Assigned to and event creator if assigned to|$\{Request\} is approved|
|Adhoc Approval Reject|Assigned to and event creator if assigned to|$\{Request\} is rejected|

**Parent Topic:**[Legal Counsel Center reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/legal-counsel-center-ws-reference.md)

