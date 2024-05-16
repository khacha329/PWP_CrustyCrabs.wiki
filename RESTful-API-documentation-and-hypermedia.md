# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 18 points)</strong>
</summary>

<bloquote>
You can get a maximum of 18 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Hypermedia

## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>

---
![](https://github.com/khacha329/PWP_CrustyCrabs/blob/main/images/Inventory_hypermedia.drawio.png)

The API entrypoint offers 4 links to CatalogueCollections, ItemCollection, StockCollections, and WarehouseCollection. 

All standard resources Catalogue, Location, Item, Warehouse, and Stock have the standard relations: "edit", "delete" and "collection".
The corresponding collections have an "item" relation and an "add-X" custom relation to add a new X.

Collections/items have relations to other collections/items such as "warehouse-all"/"warehouse" if they are related.

There are 4 filtered collections, introducing 4 further custom relations such as "catalogue-supplier-all". 

---
## Hypermedia implementation 

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code of the RESTful API incorporating hypermedia. The source coude should be documented using the same quality criteria in Deliverable 3. Please, remember to include original source if you have not written the code (even if you have used an AI).</li>
	<li>Necessary scripts to run your server</li>
	<li>The README.md file with all the information described in the Deliverable 3. </li>
</ol></bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing using hypermedia
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on  the main errors you have solved thanks to the functional tests.*

---


:pencil2: <em>Put the link to your API documentation here</em>

The Swagger documentation can be found at:
http://localhost:5000/apidocs/#/
while the API is running locally as instructed in the [readme](https://github.com/khacha329/PWP_CrustyCrabs/blob/main/README.md)

The documentation folder is located here: [inventorymanager/doc/](https://github.com/khacha329/PWP_CrustyCrabs/tree/main/inventorymanager/doc)


## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: 
We used the Mason mediatype as it was presented in course materials as a dynamic way for clients to be able to discover how to use the api while using it making it more easily navigable. Using hypermedia controls significantly reduces the amount of code that needs to be repeated.

The custom link relations we used are needed because the IANA standard link relations do not cover the specific use cases of this API.

- items and item: These relations point to the Items Collection resource and a specific Item resource. They were needed because we didn't find a standard relation that describes a collection of items in a warehouse management context. . 
- warehouses and warehouse: These relations are designated for the Warehouse Collection resource and a specific Warehouse resource. They're needed because there's no standard relation that describes a collection of warehouses. 
- catalogue and catalogue_item: These relations connect to the Catalogue Collection resource and a specific Catalogue Item resource. They're needed because there's no standard relation that describes a collection of catalogue items. 
- stock, stock_item, stock_item_collection: These relations points to the Stock Collection resource, stock items, and the collection of stock items. They're needed because there's no standard relation that works for managing inventory levels across different items and warehouses.
- stock_warehouse_collection: This relation allows a client to look up stock item collections by warehouse. Since it has such a specific use in our API, it is not a standard in IANA.
- locations and location: These relations points to the Location Collection resource and Location Items. It was used because IANA link relations lack a specific relation for geographical locations within the context of warehousing and item storage.


Connectedness is achieved through the use of these link relations for our resources. Each resource returned by the API includes a self link that points to the resource itself, and items in collections include a link to the related resource. This allows clients to navigate from one resource to another without needing to construct URLs themselves, making the API easier to use.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meeting|All|1h| 
|Hypermedia Diagram + Fixing old code|Connor Reed| 7h| 
|Hypermedia + Test for 6 resources|Connor Reed|9h|
|Hypermedia + Test for 8 resources + Minor error fixes |Talha Zeeshan|13h|
|swagger + doc directory setup + location resource documentation |Talha Zeeshan|4h|   
|Swagger documentation + routing + Link relations + wiki + fixes |Alexis Chambers|14h|
|Swagger documentation |Khalil Chakal|4h|