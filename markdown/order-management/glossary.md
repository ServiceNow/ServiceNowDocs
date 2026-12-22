---
title: Glossary
description: A list of terms used in ServiceNow CPQ
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/glossary.html
release: brazil
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 6
breadcrumb: [ServiceNow CPQ, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Glossary

A list of terms used in ServiceNow CPQ

-   **Associated Picklist \(AP\)**

    ServiceNow CPQ functionality that allows a set to be generated with predetermined rows based on the selection of a picklist field.

-   **API \(Application Programming Interface\)**

    An API \(Application Programming Interface\) is a way for software programs to talk to each other. In ServiceNow CPQ, there are two kinds. Runtime APIs work with configurations: they create, update, and save them. Admin APIs work with the setup that configurations are built from, such as blueprints, fields, rules, configurable products, managed tables, and automation tasks.

-   **Bill of materials \(BOM\)**

    A list of parts and components needed to manufacture a product.

-   **Blueprint**

    A collection of associated ServiceNow CPQ rules and fields utilizing a layout that defines a configuration experience. Identifying a product as a configurable product for a blueprint means it will launch the related configuration experience when selected.

-   **BOM type**

    A category in which products in the BOM will be organized under \(such as sales or manufacturing\).

-   **Buyside**

    Refers to the ServiceNow CPQ experience that the end user sees.

-   **Configurable product**

    A product that is associated with a blueprint that kicks off the ServiceNow CPQ configuration experience. The relationship to the blueprint differs whether ServiceNow CPQ is being used as a headless application or in Salesforce.

-   **Configuration Line Item \(CLI\)**

    Records that are generated from a configuration and associated with the Configuration Line Item object. A configuration ID lets related configuration line items be grouped together.

-   **CPQ \(Configure, Price, Quote\)**

    A category of sales software that lets users configure products and services, apply pricing, and generate price quotes.

-   **CRM \(Customer Relationship Management\)**

    Software that manages all your companyʼs relationships and interactions with customers and prospects. Some examples are Salesforce and Microsoft Dynamics, but there are many more.

-   **Enrichments**

    Scripts that run outside of the rules engine that affects configurations in ServiceNow CPQ. Enrichments can run on configure, on reconfigure, on BOM response, or via picklist extension pricing.

-   **Expert Services \(ES\)**

    Consulting hours purchased from the ServiceNow CPQ Expert Services team to receive design or implementation guidance, request build work to be done, etc.

-   **External Connections**

    Allows for data for a ServiceNow CPQ configuration to be retrieved from outside of ServiceNow CPQ. Called from in an enrichment.

-   **Field**

    Allows input to be gathered from the end user and stores data. There are several types of Fields that can be used to meet various needs, including: text, date, Boolean, number, and picklist.

-   **[Field grid](https://logikio.atlassian.net/wiki/spaces/CS/pages/1615134762)**

    A series of fields displayed as a matrixed layout.

-   **Flightpath**

    ServiceNow CPQ feature that allows administrators to record a configuration session tracks end-user inputs and how the ServiceNow CPQ rules engine responds.

-   **Go-Live**

    When your ServiceNow CPQ implementation is moved to a production environment and begins to be used by end users in some capacity.

-   **Headless application**

    An application where the backend \(data, logic, and functionality\) is decoupled from the frontend \(user interface\). ServiceNow CPQ is headless in the sense that customers can leverage its powerful functionality via APIs in their desired techstack.

-   **Layout**

    The visual experience that an end user sees when configuring a product in ServiceNow CPQ. Every blueprint in ServiceNow CPQ has a layout that can be customized by the Admin. Beginning at the lowest level, layouts contain fields, which are housed in columnsets. Finally, columnsets are situated in containers called tiers, which can be nested if desired.

-   **Matrix Loader**

    A feature in ServiceNow CPQ that enables the bulk upload of multiple types of data into ServiceNow CPQ, such as data in CSV files or entire ServiceNow CPQ blueprints.

-   **Migration**

    The act of moving your ServiceNow CPQ work from one environment to another. This could be from one test environment to another, or from a test environment to a production environment.

-   **Picklist extension \(PLE\)**

    ServiceNow CPQ feature for picklist field options that allows product info or additional info to be displayed, as well as filtering options.

-   **[Price Book Entry \(PBE\)](https://help.salesforce.com/s/articleView?id=sf.pricebooks_landing_page.htm&type=5)**

    Price books associate products with their prices in Salesforce.

-   **Product**

    A product can refer to many things, such as the companyʼs product itself, a configurable product \(e.g “Computer”\) or product part \(e.g. “Motherboard”\) in ServiceNow CPQ, and even an entry of the company product in a CRM like Salesforce.

-   **Product action**

    ServiceNow CPQ functionality used in tandem with a rule. The rule would specify the conditions that need to be met, and a product action can be defined to add a product to the BOM accordingly.

-   **Product ID**

    A unique identifier for a product, commonly used to refer to the unique IDs for products in Salesforce. An example of a Product ID is `01tHn00000VB38mIAD`.

-   **Product picker \(PP\)**

    This functionality allows you to display a number of options that represent products. When options are selected, the product will be added to the BOM. Additional columns of new or existing fields can also be appended to surface more metadata along with the ability to aggregate.

-   **Production environment**

    The ServiceNow CPQ Production environment is your live environment, the one that's in active use. Because it's live, it needs the most care. Best practice is to do any implementation work in your test \(sandbox\) environment first. Test the work there, then move it to Production and run a final round of testing.

-   **Quote Calculator Plugin \(QCP\)**

    A plugin for Salesforce CPQ that provides extra functionality in the quote line editor by means of custom JavaScript code.

-   **Quote Line Editor \(QLE\)**

    When using Salesforce CPQ, this interface allows you to add/remove products, apply discounts and markups, and calculate prices for the quote.

-   **Rule**

    A rule is an "if this, then that" instruction attached to a blueprint, which is the template for a configurable product. Each rule has two parts. The conditions are what the rule checks, like "the customer selected Premium support." The actions are what happens when those conditions are met, such as hiding or showing content, displaying a recommendation or message, or adding a product to the BOM \(the bill of materials, or list of items in the configuration\).

-   **Rule action**

    Defined in a rule, rule actions are what will fire when a ruleʼs conditions are met. Action types consist of hiding/showing, excluding/including, Messages, adding products, Determination \(populating fields with metadata\), and more.

-   **Sandbox environment**

    A type of environment that should be used to build-out new implementations or features of ServiceNow CPQ according to best practices. Once built and tested, the work can be moved into a Production environment and tested again before use in an active workflow. Also known as a test environment.

-   **Service level agreement \(SLA\)**

    The level of service expected from a vendor. An example of a ServiceNow CPQ SLA could be how quickly customers can expect a support case to be acknowledged after being created.

-   **Set**

    A feature that groups fields so they can be multiply replicated in the end-userʼs UI in a matrix format. Sets reduce the number of fields and rules that need to be defined in scenarios where the same fields are being repeated. Analogous to Configuration Arrays in Oracle.

-   **Set repeater**

    Functionality that allows you to easily create new indices in a set.

-   **System Integration Testing \(SIT\)**

    A QA process to ensure the compatibility of two or more systems.

-   **Table**

    ServiceNow CPQ has tables \(relational databases\) that allow data to be stored, which can then be retrieved using able lookups.

-   **Table lookup**

    Utilizing a programming language called SQL \(Structured Query Language\), tables in ServiceNow CPQ can be queried using scripts to retrieve specific information.

-   **Test environment**

    See Sandbox environment.

-   **Twinning**

    Twinning automatically brings a value from a Salesforce quote field into a matching field in ServiceNow CPQ, so you don't have to enter it twice. To set it up, create two fields with the same name. The only difference is that the Salesforce name ends in LGK. For example, for a field called Region, you would create a custom quote field named RegionLGK in Salesforce and a field named Region in ServiceNow CPQ.

-   **User acceptance testing \(UAT\)**

    Also known as end-user testing, this is a phase near the end of implementation and before going live. A small group of the end-users will run through various scenarios to validate the desired end-user experience and address any issues or bugs before the full launch.


**Parent Topic:**[ServiceNow CPQ reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)

