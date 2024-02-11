# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---
The inventory manager Web API offers functionalities for warehouse managers / staff mainly focused on tracking currently available items and ordering new items from a catalogue.  
Warehouse managers (identified by providing credentials) can both add, modify, and delete both suppliers and items from the catalogue as well as everything which a normal staff member can do. Staff members can add, delete, and modify items in the warehouse. 
Additionally, items in both the warehouse and the catalogue can be searched by name, quantity, price, and category. 

This API will be part of the larger software that franchise (eg. K-Market) uses to run its stores. The software would provide a UI with an overview of all the currently available items in the warehouse / catalogue that could be sorted by price, category, etc. 
All the functionality the API provides would be provided through a user interface.
Additionally dashboards based on the warehouse inventory would show information regarding what is running low, sales, how full the warehouse is divided into categories,…
When items are bought by customers they would automatically be subtracted from the warehouse. When they are resupplied by a warehouse manager they would automatically be added. Apart from inventory management this software could be extended for example, to also contain staff information, shift-plans, vacation-plans, current and upcoming sales, revenue statistics. However, those are not part of the scope of this Web API and we will exclusively be focusing on the inventory management aspect of a larger system. 

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API allows the warehouse staff to register and update information about items and goods available in the warehouse and their suppliers. The system stores all available items. Each item has mandatory attributes that are: a name, price, a category that helps classify items, quantitty , location of the warehouse if multiple warehouses. All the suppliers that could sell items are stored in a database that acts as a catalogue of items with mandatory attributes that are: supplier name, category of goods to classify items, available items, quantity available per item, price and location of suppliers. Items can be obtained/bought from any supplier that has them available. Remaining items quantity in the warehouse can be checked by the warehouse staff. For example, a staff member could check how many items are remaining in the warehouse and check how many items can be ordered from the suppliers and then make a decision to order more items or not.

![alt text](https://github.com/khacha329/PWP_CrustyCrabs/wiki/uploads/PWP_DL1.png?raw=true)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

Clients that could effectively utilize this inventory management API are retail franchise web applications with multiple warehouses and diverse suppliers. For example, a supermarket warehouse web application would provide employees with access to stored inventory data. This application would allow users to view, modify, and insert new data related to product availability and their supply chain. For instance, by selecting a specific product, users could view details such as current stock levels, pricing, and supplier information. Connecting the products to the supplier would allow for seamless restocking of products. Another client for this API could be warehouse robots that find items in their storage location and bring them to employees who pack them into shipping boxes for order fulfillment. In an e-commerce website, this API could also be utilized by customer service chatbots to check if the item a customer wants is in stock in different warehouse locations.

Examples of services that this API could provide are real-time alerts when products are out of stock as well as automated reordering from suppliers. By integrating supplier systems, the application could automatically trigger reorder requests based on predefined stock levels. These services could be combined to allow the user to choose to approve an automatic reorder or not based on the stock alert. The API could also communicate with order fulfillment systems and payment gateways in order to ensure prices and stock quantities are correct at the time of customer transactions.

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



The Inventory Management Web API would be implemented as a CRUD RESTful API. A CRUD REST API (Create, Read, Update, Delete Representational State Transfer Application Programming Interface) is a widely adopted design pattern for building web services. This API provides a means to create, read, update, and delete items in the inventory management system using HTTP methods (POST, GET, PUT, and DELETE). The API facilitates efficient storage, retrieval, modification, and deletion of inventory data for management purposes. This type of API is crucial for managing the warehouse and catalogue items, tracking available items, and ordering new items. It also allows warehouse managers and staff to perform their tasks efficiently.

An example of an API offering similar functionality to ours is the [Viagogo API](https://developer.viagogo.net/api-reference/inventory/#operation/SellerListings_Patch) and [AWS Cloud Control API](https://docs.aws.amazon.com/cloudcontrolapi/latest/APIReference/API_Operations.html). 


The [Viagogo Inventory API](https://developer.viagogo.net/api-reference/inventory/#operation/SellerListings_Patch) is an interface that allows sellers to list tickets, update listings, and search inventory on the viagogo marketplace. The main endpoint for the API is SellerListings, which provides operations for creating, updating, deleting, and retrieving listings for events or requested events. An example client that uses viagogo is [GogoKit](https://github.com/viagogo/gogokit.net). It is a client library that provides async methods for all viagogo API operations. Based on the above functionalities, the API can be described as a CRUD REST API. It supports Create, Read, Update, and Delete operations, uses HTTP methods (GET, POST, PUT, DELETE). It also does not involve remote procedure calls, so it’s not an RPC API.


[AWS Cloud Control API](https://docs.aws.amazon.com/cloudcontrolapi/latest/APIReference/API_Operations.html) is a service provided Amazon to help developers and partner companies manage the lifecycle of AWS and third party services. It provides a standardized set of CRUDL (Create, Read, Update, Delete, and List) APIs that work with AWS and third-party cloud resources listed in the AWS CloudFormation Public Registry. HashiCorp (makers of Terraform) is an example client that integrated AWS Cloud Control API into Terraform to allows its developers and users to better manage and use AWS features and services with the base software. 



---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meeting|All| 1.5h| 
|repo and wiki setup|Khalil Chakal| 0.5h| 
|writing main concepts and relations |Khalil Chakal|1h| 
|writing overview |Connor |1h| 
|API Uses |Alexis Chambers|1h | 
|Related Work| Talha Zeeshan | 1h | 

