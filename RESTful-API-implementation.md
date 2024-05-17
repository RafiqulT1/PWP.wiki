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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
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

|  Resource name       | Resource URL | Resource description | Supported methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
| CustomerCollection  | `/api/customers/`  |  This resource gives the collection of customers who have reserved any room.  | POST | Yes            |
| CustomerItem       | `/api/customers/<customer:customer>/`             |                     This resource represents a specific customer who has made a reservation. |            GET, PUT, DELETE          |       Yes      |
| RoomCollection       | `/api/rooms/`             |   This resource provides information about available rooms in a specific country and city.                   |             GET         | Yes            |
| BookingCollection       | `/api/bookings/`            |  This resource allows the creation of new bookings.                    |    POST                  |         Yes    |
| BookingItem       | `/api/bookings/<booking:booking>/`             | This resource represents a specific booking made by a customer.                     | GET, PUT, DELETE                     |  Yes           |
| ApiKeyCollection |  `/api/keys/`          |  This resource handles the creation of API keys for admins.                    |   POST, DELETE                   |      Yes       |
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
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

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

The API adheres to the REST principles such as the client-server architecture, statelessness, addressability, and uniform interface.

* The addressability is achieved by uniquely identifying each resource in the API by a URI (Uniform Resource Identifier), which allows clients to access, manipulate, and interact with the resources. The examples are: 
   - The **CustomerCollection** resource is accessible via the URI `/api/customers/`, allowing clients to perform operations related to customers, such as creating new customers.
   - The **BookingItem** resource can be accessed at `/api/bookings/<booking:booking>/`, where `<booking:booking>` represents a specific booking identified by its booking reference. This allows clients to retrieve, modify, or delete a specific booking.

* In the case of a uniform interface, this API provides a consistent and predictable interface for interacting with resources, regardless of the type of resource or its state. This uniformity simplifies client-server interactions and it improves the scalability of the system. The requests identify database resources, for example *GET*: `/api/customers/3/` where 3 represents the unique resource identifier of the customer. The hypermedia provided in the response of the above-mentioned GET request describes how to modify or delete the entry. Moreover, other related actions are also described by the API in in the response body for this request if successful. The information extracted from the response body may be utilized for example to create a new booking for the customer in question by sending a POST request to `/api/bookings/` with the required information that is also provided in the response to the preceding GET request.

* The API does not maintain a client state between requests, which means each request from a client must contain all the necessary information for the server to fulfill it. The API needs to be provided with the details each time it gets a request. This promotes reliability, and simplicity in the server implementation. Examples of the statelessness are: 

   - Authentication is performed on each request using API keys provided in the request headers, ensuring that the server does not rely on previous interactions to determine the client's identity or permissions.
   - Each request to modify or retrieve a resource includes all the required parameters or identifiers in the request itself, rather than relying on server-side sessions or stored states.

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
</bloquote>
</details>

---

In this API, two URL converters are defined as `CustomerConverter` and `BookingConverter`. These converters are used to handle URL parameters related to customers and bookings, respectively. 

1. The **CustomerConverter** is used for URL parameters related to customers. It converts the customer ID from the URL string to a `Customer` object by querying the database for the corresponding customer record. This converter is utilized in the route for accessing a specific customer (`CustomerItem`) via their ID in the URL. The endpoint defined for this URL is as `/api/customers/<customer:customer>/`.

2. The **BookingConverter** is used for URL parameters related to bookings. It converts the booking reference from the URL string to a `Booking` object by querying the database for the corresponding booking record. This converter is utilized in the route for accessing a specific booking (`BookingItem`) via its booking reference in the URL. The endpoint is, `/api/bookings/<booking:booking>/`.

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

The project has used JSON schemas to define the structure and constraints of JSON data exchanged between the API endpoints and clients. These schemas validate request payloads, ensuring that the incoming data adheres to specific rules and requirements. 

1. **Booking JSON Schema**: This schema is used in `Booking` model. 
   - The schema defines the structure for creating a new booking, requiring fields such as `customer_id`, `hotel`, `room_type`, `payment`, `check_in`, and `check_out`.
   - Data types are chosen appropriately for each field (e.g., integer, string) based on the nature of the data it represents.
   - Enum validation is applied to fields like `room_type` and `payment`, restricting their values to specific options (`["single", "double", "suite"]` for room types, `["debit", "credit", "cash"]` for payment methods).
   - Format validation is used for `check_in` and `check_out` fields, ensuring they adhere to the `date` format.

2. **Customer JSON Schema**: This schema is used in `Customer` model. 
   - The schema defines the structure for creating a new customer, requiring fields such as `name`, `phone`, `mail`, and `address`.
   - Data types are appropriately chosen for each field, such as `string` for `name` and `address`, and `integer` for `phone`.
   - Format validation is applied to the `mail` field, enforcing the `email` format.

3. **ApiKey JSON Schema**: This schema is used in `ApiKey` model. 
   - The schema defines the structure for creating an API key, requiring fields such as `username` and `password`.
   - Data types are chosen as `string` for both fields.
   - No additional format or enum validation is applied, as the `username` and `password` fields are expected to be arbitrary strings.

The JSON schema, ensures that each field is assigned the appropriate data type based on its expected content (e.g., string, integer, date), identifies which fields are mandatory for creating a valid payload and mark them as required in the schema, uses enums to restrict the allowed values for fields with a finite set of options, enhancing data integrity, and applies format constraints to fields like dates and email addresses to ensure consistency and correctness in data representation. 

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

No caching is implemented in this stage of the API. 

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

The authentication scheme relies on API keys and username/password credentials for authenticating users and administrators accessing the API endpoints. There are three categories of authentication used in the API.

* All API endpoints require the inclusion of an API key (`Hotels-Api-Key`) in the request headers for authentication. In addition, the user name of the admin corresponding to the given API key needs to be provided as a request header (`Admin-User-Name`).

| Resource | Method | Authentication type |
|--------|-------|----------|
|CustomerCollection|POST|any_admin|
| CustomerItem | GET, DELETE, PUT | any_admin |
| RoomCollection | GET | any_admin |
| BookingCollection | POST | new_booking_admin |
| BookingItem | PUT | new_booking_admin |
|BookingItem | GET, DELETE  | booking_specific_admin |

- API keys provide a secure means of authenticating and authorizing API access for clients.
- Requiring API keys ensures that only authorized users and administrators can interact with the API endpoints.
- API keys add an additional layer of security by allowing administrators to monitor and control access to the API.
- In this case, only the admin of the hotel is allowed to make changes to the bookings of that hotel.

Distribution Strategy:
API keys will be distributed to authorized administrators upon registration or approval. In the future, the users can request API keys through a registration process where they provide necessary information and agree to terms of service. By implementing a combination of API key authentication and username/password authentication, the API ensures secure access to its resources while enabling fine-grained control over user and administrator permissions. 

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Testing|Rafiqul Talukder|20h| 
|Implementation|Julius Norrena|20h| 
|Implementation|Piyumi Weebadu Arachchige|20h| 


