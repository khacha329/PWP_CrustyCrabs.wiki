# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
The SQLite database has been chosen for this project's development. It has been designed with the entity-relationship model in mind and it consists of 5 main tables:

Warehouse Table: Represents an owned warehouse in the supermarket chain. It contains the following columns, warehouse_id, manager and locations_id. id represents the primary key of the table and therefore it won't accept any null or duplicate values. the warehouse_id also works as a foreign key in the Stock table explained below. the manager column is used to keep track of the responsible person to contact in the specific warehouse. location_id is a foreign key obtained from the location table described below to show the location of a specific warehouse.


Location Table: Represents a location template that is used to know the location of a warehouse. it contains the following columns location_id, latitude,longitude, country, postal_code, city, street. location_id is both a primary key in this table and a foreign key to be used in the warehouse table described above. location_id cannot be null and has to be unique. latitude and longitude columns are used to locate the warehouse in GPS. The country column which is defaulted to final and cannot be null. Postal_code, city and street are all columns that detail the location of the warehouse and can't be null.

Stock table: in a way, this is the most important table in the project as it links an item from the item table described below with a warehouse giving it a price and a quantity that the warehouse owns. The table has 4 columns as follows: item_id, warehouse_id, quantity and shelf_price. item_id is a  primary and a foreign key at the same time that can't be null it is used to reference an item from the item table. Similarly, warehouse_id is both a primary and foreign key that can't be null and is used to reference a warehouse from the warehouse table. finally, quantity and shelf_item are attributes that are specific to a specific item in a specific warehouse. quantity cannot be null while shelf_price can be unavailable or null.

Catalogue table: this table represents what is available for the warehouse to purchase and restock. this table has 4 columns which are item_id, supplier_name, min_order and order_price. item_id here serves a similar purpose to the one described in the stock table a primary key used for this table. supplier_name is another primary key that can't be null and describes who are the items being supplied from. min_order and order_price are two attributes to describe the order made from the catalogue in quantity and price. min_order is required as the min allowed number of items to order per shipment and is restricted to more than one.

Item table: this table is essentielly the building block of our project is describes what an item is and what characteristics it can have. It has 4 columns namely: item_id, name, category and weight. item_id being both a primary key and a foreign key to the catalogue and stock table. This value cannot be null or duplicate. name cannot be null. category and weight are extra attributes that could help describe the number and filter this table to specific requests\orders.

The database stores a collection of items, a collection of stocks, a collection of catalogues and a collection of warehouses. each stock represents an item being stored in a warehouse and each catalogue entry represents an item available in the catalogue to order. 

:pencil2: *The table can have the following structure*


Warehouse Table:
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer| >= 0 ||not null, unique|primary key| 
|manager|string(64)|2 strings seperated by whitespace|first and lastname of warehouse manager||| 
|location_id|integer|>= 0|||forgeign key (Location.id)|

The warehouse table contain warehouses identified by their id and can additionaly specify the manager and location.

Location Table:
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer| >= 0 ||not null, unique|primary key| 
|latitude|float|[-90.0, 90.0]||||
|longitude|float|[-180.0, 180.0]||||
|country|string(64)|||not null, default = "Finland"||
|postal_code|string(8)|||not null||
|city|string(64)|||not null||
|street|string(64)||Street name optionally followed by street number|not null||


The location table stores locations identified by their id. A location must atleast contain the country, postal_code, city and street (with number) and , latitude and longitude if needed.

Stock Table:
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|item_id|integer| >=0 ||not null|primary key, foreign key (Item.id)| 
|warehouse_id|integer| >=0 ||not null|primary key, foreign key (Warehouse.id)| 
|quantity|integer| >=0||not null||
|shelf_price|float|>=0||||

The stock table tracks what items are in which warehouse by using item_id and warehouse_id as a primary key. The available quantity of an item must be specified while the shelf price is optional.

Catalogue Table:
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|item_id|integer|>=0||not null|primary key, foreign key (Item.id)|
|supplier_name|string(64)|||not null|primary key|
|min_order|integer|>=1||||
|order_price|float|||||

The catalogue table stores which items can be bought from which suppliers (this combination is the primary key). Additionaly minimum order amounts and order prices can be speficied.

Item Table:
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|integer| >=0||not null, unique|primary key|
|name|string(64)|||not null||
|category|string(64)|||||
|weight|float|>=0.0||||

The item table stores all availabe items identified by their id. An item must have a name and can have a category and weight. 

![alt text](https://github.com/khacha329/PWP_CrustyCrabs/wiki/uploads/WarehouseUML.drawio%20(1).png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Weekly|All|1h| 
|Database structure: Tables + Desc.|Connor| 1.5h| 
|Database Implementation|Talha|2.5h| 
|Database Structure: Diagram|Alexis|1h| 
|||| 