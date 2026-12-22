---
title: Instantiating your network inventory by using design and assign
description: By instantiating your network inventory in the Telecommunications Network Inventory application, you can generate and validate your inventory records at the site level. You can also generate your individual network instances from your defined inventory templates and models and then verify that they’re properly configured.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-asset-using-template-relationship-model.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 8
breadcrumb: [Use, Telecommunications Network Inventory]
---

# Instantiating your network inventory by using design and assign

By instantiating your network inventory in the Telecommunications Network Inventory application, you can generate and validate your inventory records at the site level. You can also generate your individual network instances from your defined inventory templates and models and then verify that they’re properly configured.

## Design and assign overview

You can instantiate a network inventory by using the design and assign function by doing the following tasks:

1.  Create a change request by using the change model.

    A change request records the details about the change, such as the reason of the change in any network, priority, risk, type of change, and change category. By using a change request, you can change any existing network workflow. You can also expand the application capabilities, request new services, modify network structures, and much more. To learn more, see [Create a change request from Network Inventory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_in_tni.md).

2.  Execute a change task.

    The list of tasks are created from a change-triggered workflow or you can create a change task manually. The change tasks help you to track and manage the various tasks required to implement the requested changes. By using a list of change tasks, you can assign a task to an inventory agent who can then execute the actions and create a configuration item. At the same time, other agents can work on their assigned change tasks. After all tasks are completed and closed by the agents, the change request can also be closed with comments. To learn more, see [Create and execute a change task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-change-task-in-tni.md).


## Using a record producer in the design and assign function

If a record producer form is assigned to the selected change model, based on the provided input, a change request is automatically generated. If a record producer form isn’t assigned, you can assign a record producer. To learn more, see [Assign a record producer form to a change model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_record_producer_form_for_a_change_request.md).

The record producers capture the data that you must enter to perform the inventory allocation task. By mapping a record producer form, you can do the following tasks:

-   Pass third-party application parameters to the Telecommunications Network Inventory application. The Order Management for Telecommunications and Media \(OMT\) integration is an example. After you assign a record producer form to the change model, the assigned form appears when you select that change model. When you complete the form, the details are filled in the change request form, and the change tasks are created automatically. To learn more, see [Assign a record producer form to a change model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_record_producer_form_for_a_change_request.md).
-   Change the type of change request. The change task form includes a **Request type** field that describes the type of change request. Based on your selection, a form appears on the **Task Attributes** tab. By assigning a record producer form to the request type field of the change task, you can determine which form appears when you select a type. Based on the selected **Request type** field, a form appears under the **Task Attributes** tab. After filling out the fields in the form, the change request form updates. To learn more, see [Assign a record producer form to a change task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/assign_record_producer_form_for_a_change_task_of_a_change_request.md).

-   **[Create a change request from Network Inventory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_in_tni.md)**  
Create, review, update, or close a change request for a change model from the network inventory workspace of the Telecommunications Network Inventory application. You can also analyze the instantiation details of the network instance.
-   **[Create and execute a change task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-change-task-in-tni.md)**  
Create a change task after you create a change request in the Telecommunications Network Inventory application. By creating a change task, you can complete the requested change.
-   **[Create a Link Aggregation Group](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_by_using_the_design_assign_link_aggregation_group.md)**  
Design and assign a Link Aggregation Group \(LAG\) with the creation of Ethernet connections in the Telecommunications Network Inventory application. By creating a LAG connection, you can fulfill an order request from the customer.
-   **[Add or remove a member to Link Aggregation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-a-change-request-to-add-or-remove-member-to-link-aggregation.md)**  
Create a change request to add or remove a member to the design assign link aggregation change request by using the Telecommunications Network Inventory application.
-   **[Design your GPON Broadband Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/gpon-broadband-change-model.md)**  
The GPON broadband service change model creates and orchestrates multiple change tasks required to fulfill a GPON broadband service order.
-   **[Modify logical connection endpoints model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-a-change-request-by-using-modify-logical-connection-endpoints-model.md)**  
Modify logical connection endpoints and its details using design and assign function in the Telecommunications Network Inventory application. By making changes in the logical connection endpoints, you can fulfill an order request from the customer.
-   **[Modify physical connection endpoints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-a-change-request-by-using-modify-physical-connection.md)**  
Modify physical connection endpoints and it's details using design and assign function in the Telecommunications Network Inventory application. By making changes in the physical connection endpoints, you can fulfill an order request from the customer.
-   **[Create a network topology record by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-network-topology-design-assign.md)**  
Create a network topology record using the design and assign function in the Telecommunications Network Inventory application. By creating the network topology, you can visualize how the network elements are organized and connected to one another.
-   **[Add or remove a member to network topology record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/modify-network-topology-record-design-assign.md)**  
Modify a network topology record using the design and assign function in the Telecommunications Network Inventory application. You can add or delete the elements in an existing network topology record and visualize how the network elements are organized and connected to one another.
-   **[Create a cable record by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-cable-record-using-design-assign.md)**  
Create a cable record using the design and assign function in the Telecommunications Network Inventory application. By creating the cable and related strand records, you can fulfill an order request for a fiber optical cable record.
-   **[Create an equipment record by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-equipment-record-design-and-assign.md)**  
Create an equipment record using the design and assign function in the Telecommunications Network Inventory application. By creating the equipment and its related inventory records, you can fulfill an order request for an equipment record.
-   **[Add a card to equipment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-card-equipment-design-assign-function.md)**  
Add a card to equipment record using design and assign function in the Telecommunications Network Inventory application. By adding a card, you can fulfill an order request for a customer requirement.
-   **[Add an equipment or rack to logical composite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-rack-logical-composite.md)**  
Add equipment or rack to a logical composite using design and assign.
-   **[Remove an equipment or rack from logical composite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/remove-equipment-rack-logical-composite.md)**  
Remove a rack or equipment from a logical composite using design and assign.
-   **[Add an equipment to rack or cabinet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-rack.md)**  
Add equipment to a rack or cabinet using design and assign function in the Telecommunications Network Inventory application. By adding the equipment to rack, you can fulfill a customer order request.
-   **[Add or modify multiple equipment in a rack space](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-shelf-rack-slot.md)**  
Add a shelf \(a horizontal platform or tray mounted inside a server or network rack to hold equipment\) to a rack and place multiple equipment on it in one change task, or change the equipment on a shelf that is already in the rack.
-   **[Remove an equipment or shelf from a rack or cabinet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/remove-equipment-shelf-rack-cabinet.md)**  
Remove an equipment or shelf from a rack or cabinet using design and assign function in the Telecommunications Network Inventory application. By removing the equipment from rack, you can fulfill a customer order request.
-   **[Create an IP Address Block by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-address-block-by-using-a-change-request.md)**  
Create a top-level IPv4 or IPv6 IP Address Block from a change request.
-   **[Create an IP Network Subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-an-ip-subnetwork-by-using-a-change-request.md)**  
Create an IPv4 or IPv6 IP Network Subnet under a parent IP Address Block or IP Network Subnet by using a change request.
-   **[Create Allocated IPs for a subnet by using a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/convert-a-subnetwork-cidr-to-allocated-ips-by-using-a-change-request.md)**  
Create an Allocated IP record for every address in the CIDR of an existing IP Network Subnet, for IPv4 or IPv6, from an IP Address Allocation change request.
-   **[Data center infrastructure rack allocation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/data-center-infra-rack-allocation.md)**  
Data center infrastructure allocation reserves rack unit space in a data center based on the requirements specified in a change request and the placement policies that you have configured.
-   **[Create logical connection record using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-logical-connection-record-using-design-assign.md)**  
Create a logical connection record using the design and assign function in the Telecommunications Network Inventory application. By creating the logical connection and its related inventory records, you can fulfill an order request for an equipment record.
-   **[Create physical connection using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-physical-connection-design-assign.md)**  
Create an physical connection record using the design and assign function in the Telecommunications Network Inventory application. By creating the physical connection and its related inventory records, you can fulfill an order request for an equipment record.
-   **[Revise a configuration item using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/revise-a-configuration-item.md)**  
Revise a CI \(Configuration Item\) of the connection to update a CI in the Telecommunications Network Inventory application.
-   **[Operationalize a configuration item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/operationalize-a-configuration-item.md)**  
Operationalize a Configuration Item so that you can finalize the changes and apply them on the original CI.
-   **[Allocate phone number](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/allocate-phone-number.md)**  
The phone number allocation change model enables you to design and assign the required telephone number from a pool or standalone telephone number format.

**Parent Topic:**[Using Telecommunications Network Inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/using-telecom-network-inventory.md)

