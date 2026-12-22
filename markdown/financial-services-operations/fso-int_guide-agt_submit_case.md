---
title: Agent submitting a case
description: This use case illustrates how to enable an agent to submit a case for a known customer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/fso-int\_guide-agt\_submit\_case.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Integration use cases, Developer resources, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Agent submitting a case

This use case illustrates how to enable an agent to submit a case for a known customer.

In this scenario, from within an FSO complaint form, an agent looks up a customer's account information, which is located on a remote bank application. Once located, it appears within the complaint form and the agent then manually fills in the case details related to the customer's mortgage account and save the complaint case. In the background, the form script saves the customer details and financial account information locally on the ServiceNow instance.

**Note:** This scenario assumes the bank application exposes two REST endpoints GET /api/getConsumerDetails and GET /api/getFinancialAccounts that return the requested consumer details and their associated financial account information.

\[Omitted image "fso-agent\_submit-flow\_diagram.png"\] Alt text: Flow diagram shows a case, where an agent references the customer's record, which has Consumer and Financial Accounts integrated.

The ServiceNow tables that are accessed in this scenario are the following:

-   Consumer \[csm\_consumer\]: Contains customer record.
-   Loan Account \[sn\_bom\_loan\_account\]: Contains loan account information for each customer.

    **Note:** Loan Account is a type of Financial Account.


The following is an example of a ServiceNow complaint form \(case form\) that walks an agent through filing a complaint on behalf of a customer. In this form, the agent clicks the Account Search button on the form to locate the customer's account information.

\[Omitted image "fso-account\_lookup\_form.png"\] Alt text: Account lookup form shows step one of completing complaint form fields such as product, and customer and dissatisfaction type.

When the agent clicks the **Account Search** a pop-up similar to the following appears. The pop-up allows the agent to lookup the customer's account using any of the displayed search parameters. You can create your own search criteria based on your specific web service. These web services generally come from Customer Master and Account Master systems, CRMs, core banking mainframes, and APIs from core banking software providers such as Fiserv, FIS, Jack Henry, Finastra and others.

\[Omitted image "fso-account\_search\_form.png"\] Alt text: Account search form shows fields name, customer number, and account fields to fill in for search.

The search returns the following accounts for this customer.

\[Omitted image "fso-account\_search\_results.png"\] Alt text: Account search results shows active accounts returned in a search for the specified customer.

The agent selects the appropriate account and the necessary account information is automatically populated in the case form. The agent then adds any additional information needed to submit the customer case and clicks the **Submit** button to save the complaint in the ServiceNow instance.

The following diagram shows the flow of the REST API calls for this use case and provides brief remarks on any required processing.

<table id="table_rmq_ywq_bpb"><tbody><tr><td>

\[Omitted image "fso-agent\_submit-swim\_diagram.png"\] Alt text: Swim diagram showing six steps in the bank application agent submittal process, getting customer records from Consumer and Loan Account tables, subsequent data responses, and storing updated information in tables.

</td><td>

1.  The agent enters the customer lookup information on the complaint form. Using this information, formulate the REST call /api/getConsumerDetails using the [RESTMessageV2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_RESTMessageV2API.md) API and send it to the remote bank application to obtain the customer's account details.
2.  The /getConsumerDetails endpoint returns the consumer details or an error if the customer is not located.
3.  Using the [GlideRecord](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_GlideRecordScopedAPI.md) API, create/update the associated customer record in the ServiceNow Consumers \[csm\_consumer\] table with the consumer information.
4.  Using the account information returned by the /api/getConsumerDetails REST call, lookup the customer mortgage record on the remote bank application. Again, use the RESTMessageV2 API to formulate and send the call to the /getFinancialAccounts endpoint on the bank application to obtain the customer's mortgage record.
5.  The /getFinancialAccounts endpoint returns the financial accounts associated with the specified customer.
6.  Using the [GlideRecord](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/c_GlideRecordScopedAPI.md) API, create/update the associated consumer's financial account information in the ServiceNow financial\_account table.

</td></tr></tbody>
</table>## Example code

The follow is a JavaScript example that performs the steps outlined above:

```
// Fetch consumers for the given first name and last name and associated
// financial accounts from the remote bank application
function fetchConsumers(consumer_fname, consumer_lname) {

  var request = new sn_ws.RESTMessageV2();
  request.setHttpMethod('get');
  request.setEndpoint('api/getConsumerDetails?fname=consumer_fname&lname=consumer_lname');

  var response = request.execute();
  var responseBody = response.getBody();
  var responseObj = JSON.parse(responseBody);
  var consumers = responseObj.consumers;

  // Create a record in the ServiceNow Consumer [csm_consumer] table for the specified consumer
  var consumerDetails = [];
  consumers.foreach(function(consumer){
    var consumerGR = new GlideRecord('csm_consumer');
    consumerGR.initialize();
    consumerGR.setValue('uid', consumer.uid);
    consumerGR.setValue('name', consumer.name);
    consumerGR.setValue('email', consumer.email);
    consumerGR.setValue('mobile', consumer.mobile);
    consumerGR.setValue('address', consumer.address);
    if(consumerGR.update()){
      consumer.sysId = consumerGR.getValue('sys_id');
      consumer.financialAccount = fetchFinancialAccountsForConsumer(consumer);
    }
  });
}
// Fetch financial accounts for the specified consumer
function fetchFinancialAccountsForConsumer(consumer) {

  var financialAccounts = [];
  var request = new sn_ws.RESTMessageV2();
  request.setHttpMethod('get');
  request.setEndpoint('api/getFinancialAccounts/' + consumer);
  var response = request.execute();
  var responseBody = response.getBody();
  var responseObj = JSON.parse(responseBody);
  var financialAccounts = responseObj.financialAccounts;

// Create a record in the ServiceNow financial_account table for each of the customer's financial accounts
  financialAccounts.foreach(function(finAccount){
    var finAccountGR = new GlideRecord('financial_account');
    finAccountGR.initialize();
    finAccountGR.setValue('uid', finAccount.uid);
    finAccountGR.setValue('type', finAccount.type);
    finAccountGR.setValue('number', finAccount.ac_number);
    finAccountGR.setValue('balance', finAccount.balance);

    if(finAccountGR.update()){
      finAccount.sysId = finAccountGR.getValue('balance');
      financialAccounts.push(finAccount);
    }
  });

  return financialAccounts;
}


// The following retrieves an object to display in UI page

fnmae = ‘john’;
lname = ‘brown’;

var consumerObj = fetchConsumers(fname, lname);

consumerObj.foreach(function(consumer){
  // Display the details on the page and populate it in the form as necessary
  console.log(consumer);
});
```

