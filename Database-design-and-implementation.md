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
:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
||||||| 

:pencil2: *Do not forget to include a diagram presenting the relations*

1. **Table 1: Hotel** - This represents a hotel entered into the system. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|hotedId|Integer|Not nullable|The ID is unique for each hotel.|64 characters limit, Primary key| None|
|name|String|Not nullable|The corporate name is added.|64 characters limit, Primary attribute of this model.| None|
|location |String|Not nullable|The GPS location of the hotel. This can be changed even if the name is the same.|64 character limit|None| 
|country|String|Not nullable|Part of the address.|64 character limit|None| 
|city|String|Not nullable|Part of the address.|64 character limit|None|
|street|String|Not nullable|Part of the address.|64 character limit|None|


2. **Table 2: Room** - This represents a room in hotels entered into the system. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|roomId|Integer|Not nullable|The room number is unique for each hotel. |Not auto incremental|None|
|hotel |String|Not nullable|The hotel attribute from the table hotel.|Foreign key|Foreign key to the table 'Hotel'| 
|type|String(64)|Not nullable|Type of the room. (e.g.: Deluxe Room, Suite, Presidential Suite, Single room, Connecting rooms, Penthouse Suite, Villa, Apartment style, Minimalist Hotel rooms, Quad room, Cabana) |64 character limit|None| 
|price|Float|Not nullable|The price of the room changes accordingly.|64 character limit|Foreign key to the table 'Hotel'| 
|availablility|Boolean|Not nullable|This shows the availability of the requested date.|yes or no response|None|


3. **Table 3: Booking** - This represents the booking reservations in the hotels. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|bookingId|Integer|Not nullable|The room number is unique for each booking. |Primary key|None|
|hotel |String|Not nullable|The hotel attribute from the table hotel.|Foreign key|Foreign key to the table 'Hotel'| 
|customerId|Integer|None|This is a foreign attribute from 'Customer'. The attribute is set to NULL when there are no customers. |Foreign key|None| 
|room|String|None|This is a foreign attribute from the 'Room' class. The attribute is set to NULL when there are no customers.|64 character limit|None|
|checkinDate|Date|None|Date when the customer checks into the room.|64 character limit|None|
|checkoutDate|Date|None|Date when the customer checks out of the room.|64 character limit|None|


4. **Table 4: Customer** - These are the customers of hotels. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| customerId    | Integer | Not nullable | Unique ID for each customer| Primary key| None  |
| name     | String | Not nullable | Name of the customer| 64 character limit  | None  |
| phone    | String | Not nullable | Phone number of the customer| 64 character limit  | None  |
| mail     | String | Not nullable | Email address of the customer| 64 character limit  | None  |
| address  | String | Not nullable | Address of the customer | 64 character limit  | None  |
| payment  | String | Not nullable | Payment method used by the customer| 64 character limit  | None  |


5. **Table 5: Admin** - This is the admin table. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| employeeId | Integer | Not nullable  | Unique identifier for the management employee| Primary key | None|
| hotelId| Integer | Not nullable | Name of the hotel managed by the employee | 64 character limit  | Foreign key to the 'Hotel' table |
| password| String | Not nullable | Password for accessing management functionalities| 64 character limit | None|

The Entity-Relation diagram of the system is as follows. 

![ER Diagram](https://github.com/RafiqulT1/PWP/blob/main/images/ER-diagram3.jpeg)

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
|||| 
|||| 
|||| 
|||| 
|||| 