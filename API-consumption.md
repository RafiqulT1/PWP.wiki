# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client application is a command-line interface (CLI) designed to interact with a RESTful API for hotel management. It allows users to perform various operations related to customers and bookings, such as creating, editing, deleting, and retrieving customer information, as well as managing hotel bookings.

The goals of the API can be listed as follows. 

1. **Simplify Hotel Management:** The primary goal of the application is to simplify the management of hotel-related tasks by providing a convenient command-line interface. Users can perform CRUD (Create, Read, Update, Delete) operations on customer and booking data without needing to access the API directly.

2. **Efficiency:** By automating tasks through a CLI, the application aims to improve efficiency for hotel administrators or staff members. They can quickly perform tasks such as creating new bookings, updating customer information, or deleting outdated records.

3. **Integration:** The application is designed to integrate seamlessly with the RESTful API provided by the hotel management system. It utilizes API endpoints and follows API conventions to ensure compatibility and consistency in data management.

The RESTful API used by the client application provides endpoints for managing customers and bookings in a hotel system. The management is threefold; customer management, booking management, and data retrieval. 

1. **Customer Management:**
   - **Create Customer:** Allows the creation of new customer records with details such as name, email, phone number, and address.
   - **Edit Customer:** Enables updating existing customer information, including name, email, phone number, and address.
   - **Delete Customer:** Permits the deletion of customer records from the system.

2. **Booking Management:**
   - **Create Booking:** Facilitates the creation of new bookings for hotel rooms, specifying details such as customer ID, hotel name, room type, payment method, check-in date, and check-out date.
   - **Edit Booking:** Allows modifications to existing booking details, including customer ID, hotel name, room type, payment method, check-in date, and check-out date.
   - **Delete Booking:** Enables the deletion of booking records from the system.

3. **Data Retrieval:**
   - **Get Customer:** Retrieves detailed information about a specific customer based on their ID.
   - **Get Booking:** Retrieves detailed information about a specific booking based on its reference ID.
   - **Get Rooms:** Retrieves detailed information about all the available rooms in all the hotels. 

Overall, the RESTful API provides comprehensive functionality for managing customer and booking data within a hotel system. The client application leverages this API to offer a user-friendly interface for performing these operations efficiently.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

A simple use case diagram is shown in below figure. 

![use case](https://github.com/RafiqulT1/PWP/blob/main/images/usecase-1.png)

1. **Create Customer**: This use case represents the functionality for creating a new customer in the system. The client application interacts with the API endpoint `/api/bookie:add-customer` to send the necessary data for creating a customer.

2. **Edit Customer**: Users can edit existing customer details using this functionality. The client application communicates with the API endpoint `/api/bookie:add-customer/{customer_id}` to update the information associated with a specific customer.

3. **Delete Customer**: This use case allows users to delete a customer from the system. The client application sends a request to the API endpoint `/api/bookie:add-customer/{customer_id}` to remove the customer record.

4. **Create Booking**: Users can create new bookings for customers using this functionality. The client application interacts with the API endpoint `/api/bookie:add-booking` to add a new booking.

5. **Edit Booking**: Users can edit existing booking details such as customer, hotel, room type, etc. The client application communicates with the API endpoint `/api/bookie:add-booking/{booking_ref}` to update the booking information.

6. **Delete Booking**: This use case allows users to delete a booking from the system. The client application sends a request to the API endpoint `/api/bookie:add-booking/{booking_ref}` to remove the booking record.

7. **Get Customer**: Users can retrieve details of a specific customer using this functionality. The client application interacts with the API endpoint `/api/bookie:add-customer/{customer_id}` to fetch customer information.

8. **Get Booking**: Users can retrieve details of a specific booking using this functionality. The client application communicates with the API endpoint `/api/bookie:add-booking/{booking_ref}` to fetch booking information.

9. **Get Rooms**: This use case represents the functionality to retrieve information about available rooms. The client application interacts with the API endpoint `/api/bookie:rooms-av-all` to fetch the list of available rooms in the system.

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

The client works in the command line in this phase. Below image shows the functionality of the client. 

![client](https://github.com/RafiqulT1/PWP/blob/main/images/client1.JPG)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

The source code of the client is shown [here](https://github.com/RafiqulT1/PWP/blob/main/api/client.py).

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

*NOT IMPLEMENTED*

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

*NOT IMPLEMENTED*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

*NOT IMPLEMENTED*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Client | Piyumi Weebadu Arachchige | 15 h |
| Client | Julius Norrena | 15 h |
| Testing client | Rafiqul Talukder | 15 h |


