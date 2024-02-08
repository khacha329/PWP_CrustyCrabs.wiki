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

An example of an API offering similar functionality to ours is the [Inventory Visibility](https://learn.microsoft.com/en-us/dynamics365/supply-chain/inventory/inventory-visibility-api) API from Microsoft. 

[Inventory Visibility](https://learn.microsoft.com/en-us/dynamics365/supply-chain/inventory/inventory-visibility-api) API is a feature of Dynamic 365 offered by Microsoft. It provides real-time inventory visibility across various channels and locations and offers several functionalities. It allows users to set and/or update the quantity of inventory on hand incase of discrepancies, shortage or other reasons. It enables users to create and/or reverse reservations for specific orders depending on what is required. It provides the users the ability to query the quantity of inventory on hand or the quantity that can be promised to customers based on current inventory levels and incoming supply. Also, it allows users to clean up old reservation data that is no longer needed, helping to keep the system efficient and the data accurate. [C.H Robinson](https://www.supplychaindive.com/news/ch-robinson-microsoft-inventory-visibility-IoT/581521/) is one of the more high profile clients using the API provided by Microsoft for their inventory management system. The company has partnered with Microsoft to provide increased inventory visibility for shippers using its Navisphere platform.

Based on the above functionalities, the API can be described as a CRUD REST API. It supports Create, Read, Update, and Delete operations, uses HTTP methods (GET, POST, PUT, DELETE), and does not follow HATEOAS (Hypermedia as the Engine of Application State), making it not a pure REST or hypermedia-driven API. It also does not involve remote procedure calls, so it’s not an RPC API.

Besides publicly accessible APIs and management systems provided by companies such as Microsoft, we can also find entire frameworks as open-source projects that highlight functionality similar to this Web API as one of their features. Two such examples are [GreaterWMS](https://github.com/GreaterWMS/GreaterWMS) and [Part-DB](https://github.com/Part-DB/Part-DB-server)
.

[GreaterWMS](https://github.com/GreaterWMS/GreaterWMS) is a large open-source inventory management system that was at one point used by Ford for its Asia-Pacific after-sales logistics warehouse supply chain process. It offers a range of functionalities to streamline warehouse operations and improve efficiency. One of the key features of GreaterWMS is its ability to load data from the server, which allows for real-time tracking and management of inventory. GreaterWMS provides dedicated API functionality for warehouse and supplier managament.

[Part-DB](https://github.com/Part-DB/Part-DB-server) is an open-source inventory management system designed specifically for electronic parts. It offers a comprehensive set of features to manage and track inventory effectively. The project provides API functionality to manage electronic parts such as: Each part can be assigned to a category, footprint, manufacturer, and multiple store locations. Price information can be added, and parts can be grouped using tags. Various files like datasheets or pictures can be associated with the parts for easy reference. The project is smaller compared to GreaterWMS and caters to hobbyists who want to keep track of their private electronic parts inventory instead of a company. 

Similar to the offering provided by Microsoft, both of the aforementioned projects can be classified as being CRUD REST APIs. They cant be described as pure RESTful APIs due to their usage of users and providing a "login" state. They also dont follow HATEOAS principles and dont involve RPCs. 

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

