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

### Table 1: Hotel

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Unique, Not nullable|Unique identifier for each hotel.|Primary Key, Auto Increment| |
|name|String(64)|Not nullable, Unique|The name of the hotel.|Maximum length: 64 characters| |
|country|String(64)|Not nullable|Country where the hotel is located.|Maximum length: 64 characters| |
|city|String(64)|Not nullable|City where the hotel is located.|Maximum length: 64 characters| |
|street|String(64)|Not nullable|Street address of the hotel.|Maximum length: 64 characters| |

### Table 2: Room

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Unique, Not nullable|Unique identifier for each room.| Primary Key, Auto Increment| |
|hotel_id|Integer| |ID of the hotel to which the room belongs.| | Foreign Key link with Hotel. |
|number|Integer| |Room number.| |
|type|String(64)|Not nullable|Type of the room (e.g., Single, Double, Suite).|Maximum length: 64 characters| |
|available|Boolean|Not nullable|Availability status of the room.| |
|price|Float|Not nullable|Price of the room.| |

### Table 3: Booking

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|booking_id|Integer|Unique, Not nullable|Reference number for the booking.|Primary Key, Auto Increment| |
|room_id|Integer| |ID of the room booked.| | Foreign Key link with Room. |
|customer_id|Integer| |ID of the customer who made the booking.| | Foreign Key link with Customer. |
|check_in| DateTime | Not nullable |Check-in date and time for the booking.| |
|check_out| DateTime | Not nullable |Check-out date and time for the booking.| |
|payment| String(64)|Not nullable| Payment method. |Maximum length: 64 characters| |

### Table 4: Customer

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Unique, Not nullable|Unique identifier for each customer.|Primary Key, Auto Increment| |
|name|String(64)|Not nullable|Name of the customer.|Maximum length: 64 characters| |
|phone|String(64)|Not nullable|Phone number of the customer.|Maximum length: 64 characters| |
|mail|String(64)|Not nullable|Email address of the customer.|Maximum length: 64 characters| |
|address|String(64)|Not nullable|Address of the customer.|Maximum length: 64 characters| |

### Table 5: Admin

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Unique, Not nullable|Unique identifier for each management employee.|Primary Key, Auto Increment| |
|hotel_id|Integer| |ID of the hotel managed by the employee.| | Foreign Key link with Hotel. |
|username|String(64)|Not nullable, Unique|Username for accessing management functionalities.|Maximum length: 64 characters| |
|password|String(64)|Not nullable|Password for accessing management functionalities.|Maximum length: 64 characters| |

### Table 6: ApiKey

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| key  | String(64) | Primary Key, Not Nullable  | Unique identifier for the API key | Identifier, Maximum length: 64 characters  |  |
| admin_username| String(64)| | Username of the associated administrator| Reference to Admin, Maximum length: 64 characters | Foreign key link with Admin.|

![ER Diagram](https://github.com/RafiqulT1/PWP/blob/main/images/ERdiagram14.jpeg)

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

The code repository is added [here.](https://github.com/RafiqulT1/PWP/tree/main/db)

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design|Piyumi Weebadu Arachchige|3h| 
|Database implementation|Julius Norrena |6h| 
|Database design & implementation| Rafiqul Talukder |4h| 
|||| 
|||| 