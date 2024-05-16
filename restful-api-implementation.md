# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|LocationCollection    |/api/locations/|All addresses of warehouses|GET, POST|Yes|
|LocationItem          |/api/locations/<location:location>/|A single location address of a warehouse|GET, PUT, DELETE|Yes|
|ItemCollection        |/api/items/|All items in stock|GET, POST|Yes|
|ItemItem              |/items/<item:item>/|A single item in stock|GET, PUT, DELETE|Yes|
|WarehouseCollection   |/warehouses/|All warehouses|GET, POST|Yes|
|WarehouseManagement   |/warehouses/<warehouse:warehouse>/|As single warehouse|GET, PUT, DELETE|Yes|
|CatalogueCollection   |/catalogue/|All catalogue listings|GET, POST|Yes |
|CatalogueItem         |/catalogue/supplier/<string:supplier>/item/<item:item>/|Modify or delete a catologue entry|GET, PUT, DELETE|Yes|
|CatalogueItemCollection|/catalogue/item/<item:item>/|item name to filter catalogue entry with|GET|Yes|
|CatalogueSupplierCollection|/catalogue/supplier/<string:supplier>/|Suplier name to filter catalogue entry with|GET|Yes|
|StockCollection       |/stocks/|All items in stock|GET, POST|Yes|
|StockItem             |/stocks/<warehouse:warehouse>/item/<item:item>/|Modify or delete items from stock|GET, PUT, DELETE|Yes|
|StockItemCollection   |/stocks/item/<item:item>/|Stocks filtered by item name|GET|Yes|
|StockWarehouseCollection|/stocks/warehouse/<warehouse:warehouse>/|Stocks filtered by warehouse name|GET|Yes|

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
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
:pencil2: 

During testng, we encountered type errors while checking the put methods of resource classes.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: 

**Addressability:** Resources have a URL that points to their location in the database. For example, /api/items/<item:item>/ shows information stored about an item resource. URL converters are used for all resource classes to ensure addressability. In our design stocks and catalogues can be accessed via different URLs. for example /api/Stocks/ would get you all stocks available in the database whereas /api/stocks/<warehouse:warehouse>/item/<item:item>/ would return to you a single stock item. The api also offers the ability to "filter" stocks and catalogue by using for example /api/stocks/item/<item:item>/ would return selected stocks that contain the inputted item from all existing stocks.

**Uniform interface:** The application uses standard HTTP methods. For example, we use GET in resource collections to return all resources, POST to add new items, PUT to modify existing resources such as the stock information for items in a warehouse. DELETE is used to remove existing resources.  For instance, we use the GET method in /api/items/ to return the collection of existing items with their assigned atributes. To demonstrate this JSON would be the output of the pre-describe GET:

[
  {
    "category": "electronics",
    "item_id": 1,
    "name": "Laptop",
    "uri": "http://example.com/api/items/1",
    "weight": 1
  },
  {
    "category": "electronics",
    "item_id": 2,
    "name": "Smartphone",
    "uri": "http://example.com/api/items/2",
    "weight": 1
  }
]

While similarly, using the POSt method on the same URL with a JSON body providing information about the added item will result in the addition of the item to the database (accounting for proper schema usage). Proper scehma examples are as follow:

{
  "category": "Electronics",
  "item_id": 1,
  "name": "Laptop",
  "weight": 1.5
}



**Statelessness:** The API does not store any information on the server between requests. Each request must contain all requirred information needed for the application to perform the intended action and no session information is used.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
We implemented URL converters for the Location, Warehouse, and Item resources. 
</bloquote>
</details>

---

:pencil2: URL converters connect path parameters and the app’s logic for smoother interaction and more readable code. The converters also reduce errors later on by ensuring the URL parameters are in the correct format initially. We also don’t need to repeat the same code in multiple files. 
A possible tradeoff might be from adding this additional step to processing which could reduce performance with high-traffic.

We implemented converters for the Location, Warehouse, Item, Stock, and Catalogue resources.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: 
We use jsonschema validate for each resource class.

**Location Schema:**
*latitude:* "number"
*longitude:* "number"
*country:* "string", required
*postal_code:* "string", required
*city:* "string", required
*street:* "string", required

**Item Schema:**
*name:* "string", required
*category:* "string"
*weight:* "number"

**Stock Schema:**
*quantity:* "integer", required
*shelf_price:* "number"

**Catalogue Schema:**
*supplier_name:* "string", required
*min_order:* "integer", required
*order_price:* "number"



---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: Our application relies on multiple resource classes with relevant collection classes. Caching has been implemented to improve performance by importing the cache module from the inventorymanager package and applied the @cache.cached() decorator to the get() methods of the resource classes.

The current implementation of cache does not have an expiration time for ease of implementation. However to ensure the integrity of values stored in cache, we update the cache on every post,put and delete of a resource. To maintain cache consistency, we use the _clear_cache() method in the collection classes. This method is triggered whenever changes are made to the existing data using the relevant api calls. Specifically, the method relies on the delete() or delete_many() function of the cache module to remove the cached results for the current resource. 

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

EDIT: AUTHENTICATION MECHANISM HAS BEEN REMOVED FROM USAGE. EVEN THOUGH THE MECHANISM IS CODED, ITS FUNCTIONALITY IS NOT UTILIZED DUE TO BREAKAGE IN RANDOM RUNS. 

:pencil2: For our API we opted for two types of authentication keys: catalogue and warehouse. The role of the catalogue key is to have complete control over the catalogue resource but also function as sort of an admin key (has some admin privileges) since it can add/delete warehouses, while the warehouse key would be limited to acting on a single warehouse resource (meaning each warehouse has its own unique api-key). This choice follows naturally from the different levels of importance and rigidity of the different resources. Each warehouse manager would would have access to their unique warehouse api-key that would allow them to manage the warehouse operations and hence manage it as a separate/independent entity in a wider system. The catalogue key manages entries to the catalogue resources as-well as creation/deletion of warehouses. Deleting a warehouse would have big repercussions on the resources related to that warehouse stored in the database, and should be done only used by qualified and responsible personnel.

In both cases, the restrictions only apply to POST, PUT and DELETE methods on the related resources, GET methods are always available without any key.

Distribution of both keys could be done through an external system and/or entity that is not part of this inventory management system. Requirements for granting the keys could be defined by a third entity (e.g. K-Market IT Department), who could handle the distribution completely.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meetings|All|3h| 
|Location Resource + location converter + wiki|Alexis Chambers |6h| 
|Schema Validators / Serializer / Deserializer / Converter |Connor Reed|3h| 
|ItemItem / ItemCollection + Tests | Connor Reed |9.5h|
|DB constraints / Clean Code / Comments|Connor Reed|3h|
|Stock + Catalogue + Warehouse methods | Khalil Chakal |12h|
|Tests + Pylint cleaning | Khalil Chakal |10h|
|Auth + Cache + Re-factor Tests for auth + db-relationship refactor | Talha Zeeshan |10h|



